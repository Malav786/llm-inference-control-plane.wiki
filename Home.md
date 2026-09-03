# 🏛️ LLM Inference Architecture & Systems Engineering Wiki

Welcome to the internal engineering wiki for the **LLM Inference Control Plane**. This wiki serves as a deep technical compendium on the systems engineering, memory virtualization, and hardware physical constraints that dictate the performance of modern Large Language Model serving clusters.

Unlike high-level overviews or change logs, each chapter in this wiki covers a specialized domain of AI infrastructure, providing mathematical derivations, memory layout diagrams, and architectural rationale.

---

## 🧭 Table of Contents

```
wiki/
├── Home.md                               # Systems Overview & Knowledge Map (This page)
├── 01-Hardware-Roofline-Mechanics.md     # Compute vs. Memory Wall, MFU, & HBM3 Bandwidth
├── 02-Memory-Virtualization.md           # PagedAttention, KV-Cache Tensors, & Block Management
├── 03-Scheduling-Taxonomy.md             # Queuing Theory, Head-of-Line Blocking, & Preemption
├── 04-Simulation-Engine-Internals.md     # Discrete-Event Loop, State Invariants, & Stepping
├── 05-Telemetry-Contract-and-APIs.md     # WebSocket Protocol, Rolling Percentiles, & Webhooks
└── 06-Verification-and-Testing.md        # Monotonicity Proofs, Order-of-Magnitude Bounds, & CI
```

---

## 📚 Chapter Directory

### [1. Hardware Roofline Mechanics](01-Hardware-Roofline-Mechanics.md)
Explore the physical limits of accelerator hardware. Understand why autoregressive token generation hits a memory-bandwidth wall, how Operational Intensity determines whether kernels are memory-bound or compute-bound, and how Model Flops Utilization (MFU) is factored across NVIDIA H100, A100, and L40S architectures.

### [2. Memory Virtualization & KV-Cache Dynamics](02-Memory-Virtualization.md)
Deep-dive into the memory footprint of transformer attention layers. Compares naive contiguous VRAM allocation against PagedAttention virtual block tables, demonstrates why static pre-allocation causes 60–80% memory fragmentation, and breaks down the exact byte-level layout of key and value vectors per sequence token.

### [3. Scheduling Taxonomy & Queueing Theory](03-Scheduling-Taxonomy.md)
Analyze the request arbitration policies that prevent latency collapses. Examines M/M/c queuing dynamics in batch inference, Head-of-Line (HoL) prefill blocking, prompt chunking budget calculations (Sarathi algorithm), and victim selection heuristics under critical VRAM starvation.

### [4. Simulation Engine Internals](04-Simulation-Engine-Internals.md)
Inspect the discrete-event architectural harness (`python_core/engine.py`). Explains the immutable snapshot contract (`EngineView`), request lifecycle state machine invariants, the additive generator stepping protocol (`run_stepwise`), and why CPU engine ticks are decoupled from async event loops via executor threads.

### [5. Telemetry Contracts & API Protocols](05-Telemetry-Contract-and-APIs.md)
Reference the production communication protocols. Details the full-duplex WebSocket JSON schema, empirical rolling-window percentile mathematics (why reservoir sampling or linear interpolation beats RNG), HMAC-SHA256 signed webhook dispatching, and REST control plane endpoints.

### [6. Systems Verification & Testing Playbook](06-Verification-and-Testing.md)
Review the automated verification harness. Outlines property-based tests proving monotonicity of prefill and decode execution times, order-of-magnitude physical sanity boundaries, isolated frontend jsdom component mocking, and multi-job GitHub Actions pipeline design.

---

## 🎯 Architectural Philosophy

1. **Zero Metric Fabrication**: Every latency, throughput, and utilization value must be derived from verifiable hardware equations or empirical windows.
2. **Algorithmic Isolation**: Scheduling algorithms must remain pure, deterministic mathematical functions independent of networking, rendering, or transport layers.
3. **Hardware Grounding**: Abstract request counts are always tied back to the reality of physical silicon: HBM channel limits, SRAM register file capacity, and PCIe transfer penalties.

---

[➡️ Proceed to Chapter 1: Hardware Roofline Mechanics](01-Hardware-Roofline-Mechanics.md)
