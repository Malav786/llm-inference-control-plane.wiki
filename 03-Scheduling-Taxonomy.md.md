# 🗂️ Chapter 3: Scheduling Taxonomy & Request Arbitration

[⬅️ Previous: Memory Virtualization](02-Memory-Virtualization.md) · [🏠 Wiki Home](Home.md) · [➡️ Next: Engine Internals](04-Simulation-Engine-Internals.md)

---

## 1. Queuing Theory in Continuous Batching

In classical web architectures, request processing times are relatively uniform and can be modeled under standard $M/M/c$ queueing models. LLM serving, however, exhibits severe **multi-modal service distributions**:

```
Request Arrival Distribution:
  [Chat Query: 32 tokens]   ───────────────────────► Fast (15 ms)
  [Code Gen: 512 tokens]     ───────────────────────► Moderate (180 ms)
  [RAG Summary: 4096 tokens] ───────────────────────► Long / Compute Intensive (1400 ms)
```

When arrivals are queued into static batches, the batch latency is gated by the **slowest, longest-generating request** in the set. Continuous batching (Orca, 2022) mitigates this by operating at the granularity of individual generation iterations (ticks).

---

## 2. Head-of-Line (HoL) Prefill Blocking

In a basic First-Come, First-Served (FCFS) continuous batching scheduler, new requests entering the system are given full priority to compute their prefill phase.

```
Without Chunked Prefill (Head-of-Line Blocking):
Step 1: [Decode A] [Decode B] [Decode C]  <-- Low compute, 8 ms
Step 2: [====== 2048-Token Prompt D ======] <-- Massive GEMM, 240 ms!
        (Decodes A, B, C are completely starved during Step 2)
Step 3: [Decode A] [Decode B] [Decode C] [Decode D] <-- Normal decode resumes
```

### The Problem
During Step 2, active streams experience a sudden **30× latency jitter spike** in inter-token generation time (TPOT). For streaming chat or real-time voice applications, this produces noticeable stutter.

---

## 3. Chunked Prefill (The Sarathi Principle)

Chunked prefill (Agrawal et al., 2023) eliminates HoL blocking by setting an upper bound on the maximum number of tokens processed in a single forward pass: $\text{Work Budget} \le W_{\max}$ (where $W_{\max}$ is the configured `max_work` limit).

```
With Chunked Prefill (Budget = 512 tokens):
Prompt D (2048 tokens) is sliced into 4 chunks of 512 tokens:

Step 1: [Chunk D1: 508 tokens] + [Decode A, B, C: 4 tokens]   = 512 tokens (smooth)
Step 2: [Chunk D2: 508 tokens] + [Decode A, B, C: 4 tokens]   = 512 tokens (smooth)
Step 3: [Chunk D3: 508 tokens] + [Decode A, B, C: 4 tokens]   = 512 tokens (smooth)
Step 4: [Chunk D4: 508 tokens] + [Decode A, B, C: 4 tokens]   = 512 tokens (D completes)
Step 5: [Decode A] [Decode B] [Decode C] [Decode D]            = Normal decodes
```

### Invariants Maintained by `chunked_prefill_scheduler.py`
1. **Decode Conservation**: All active decodes are scheduled first to preserve stable token emission rates.
2. **Remaining Budget Allocation**: The remaining token capacity ($W_{\max} - |\text{decodes}|$) is allocated to waiting prefill chunks.
3. **Prompt Slice Invariant**: Partial prefill chunks update the request's `prefill_remaining` counter and consume KV slots without admitting the request into the decode phase until `prefill_remaining == 0`.

---

## 4. Preemption & Eviction Mechanics

When concurrent requests generate tokens that collectively exhaust the physical KV-cache memory pool, the scheduler must evict one or more active sequences to maintain system forward progress:

```
Physical Block Pool: 100% Utilized (0 Free Blocks)
Active Decode Step requires +1 block per request...
                     │
                     ▼
          Victim Selection Policy
                     │
        ┌────────────┴────────────┐
        ▼                         ▼
   Recomputation             Host Swapping
  (Discard KV Cache)       (Offload to CPU RAM)
        │                         │
• Zero PCIe transfer      • High PCIe bus overhead
• Requires re-prefill     • High memory latency
• Ideal for short prompts • Ideal for long contexts
```

### The Victim Selection Invariant in `preemption_scheduler.py`
To prevent cascading preemption storms:
1. **Admitted Only**: Only fully prefilled, active decoding jobs may be preempted (mid-prefill requests cannot be preempted).
2. **Immediate Slot Freeing**: Evicted victims release their KV-cache blocks immediately within the current scheduling tick, enabling remaining active jobs to decode without failing memory capacity validation.
3. **Arrival Order Tiebreaking**: Evicted requests rejoin the waiting queue at their original arrival sequence order, preventing starvation.

---

## 5. Priority-Aware Preemption (Fast-Lane Scheduling)

In production multi-tenant inference clusters, requests carry Service Level Objectives (SLOs) categorized by priority tiers:

$$\text{Priority Key} = (\text{Priority}_{\text{desc}}, \text{Arrival}_{\text{asc}})$$

In code:
```python
priority_sort_key = lambda req: (-req.priority, arrival_step)
```

The `priority_preemption_scheduler.py` enforces strict priority dominance:
* **Preemptive Displacement**: A higher-priority request arriving at step $t$ will proactively evict lower-priority admitted jobs if insufficient KV capacity exists.
* **Non-Inversion Guarantee**: A lower-priority job is never allowed to acquire KV slots if an admitted or waiting higher-priority job is blocked.

---

[⬅️ Previous: Memory Virtualization](02-Memory-Virtualization.md) · [🏠 Wiki Home](Home.md) · [➡️ Next: Engine Internals](04-Simulation-Engine-Internals.md)
