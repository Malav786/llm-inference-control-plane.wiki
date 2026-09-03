# 📦 Chapter 2: Memory Virtualization & KV-Cache Dynamics

[⬅️ Previous: Hardware Roofline](01-Hardware-Roofline-Mechanics.md) · [🏠 Wiki Home](Home.md) · [➡️ Next: Scheduling Taxonomy](03-Scheduling-Taxonomy.md)

---

## 1. The Anatomy of Key-Value Cache

In standard multi-head self-attention, generation step $t$ must attend to all previous tokens $1 \dots t-1$. Rather than recomputing previous key and value projections at every step ($O(t^2)$ redundant compute), the engine caches them in VRAM:

```
Step 1: [Token 1] ──> Compute K1, V1 ──> Save to KV Cache
Step 2: [Token 2] ──> Compute K2, V2 ──> Fetch K1, V1 ──> Attend [K1, K2], [V1, V2]
Step t: [Token t] ──> Compute Kt, Vt ──> Fetch K1..K(t-1) ──> Attend [K1..Kt], [V1..Vt]
```

### Exact Memory Footprint Equation
For a request with context length $L$, the physical VRAM consumed is:

$$\text{KV Bytes}(L) = 2 \times N_{\text{layers}} \times N_{\text{heads}} \times D_{\text{head}} \times P_{\text{bytes}} \times L$$

Where:
* Factor $2$ represents the distinct Key ($K$) and Value ($V$) tensors.
* $N_{\text{layers}}$: Depth of the model (e.g., 32 layers for 7B, 80 layers for 70B).
* $N_{\text{heads}}$: Number of Key-Value attention heads (`num_kv_heads`).
* $D_{\text{head}}$: Hidden dimension per head (`head_dim`, typically 128).
* $P_{\text{bytes}}$: Precision size in bytes (`dtype_bytes`: 2 bytes for FP16/BF16, 1 byte for FP8).
* $L$: Context sequence length in tokens.

In code:
```python
kv_bytes = 2 * num_layers * num_kv_heads * head_dim * dtype_bytes * context_len
```

#### Concrete Example: 7B-Class Model (FP16)
$$\text{Bytes per Token} = 2 \times 32 \times 32 \times 128 \times 2 = 524,288 \text{ Bytes} = 0.5 \text{ MB / token}$$
* A 2,048-token context holds **1.0 GB** of VRAM.
* A batch of 32 concurrent requests at 2,048 tokens occupies **32 GB** of VRAM — more than double the size of the model weights!

---

## 2. The Fragmentation Trap: Contiguous Allocation

Prior to PagedAttention (Kwon et al., 2023), inference systems allocated a single contiguous memory buffer for each request sized to `max_tokens`:

```
Traditional Contiguous Pre-allocation:
Request A (prompt=64, max_tokens=2048):
[████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░]
 Active (3%)               Reserved / Wasted (97%)
```

This creates two massive memory leaks:
1. **Internal Fragmentation (Over-allocation)**: Because actual sequence length is unknown until an `<eos>` token is generated, memory must be reserved for the worst case (`max_tokens`). In practice, models stop early, wasting **60% – 80% of VRAM on empty slots**.
2. **External Fragmentation**: Varying request lifespans leave memory riddled with small, non-contiguous holes that cannot satisfy new large allocations, triggering spurious Out-Of-Memory (OOM) errors even when total free memory is high.

---

## 3. PagedAttention Virtual Memory Architecture

PagedAttention resolves fragmentation by adapting virtual memory paging from operating systems to GPU tensors.

```
Logical KV Cache:
  [Token 0 ... 15]   [Token 16 ... 31]   [Token 32 ... 47]   [Token 48 ... 63]
     (Block 0)           (Block 1)           (Block 2)           (Block 3)
         │                   │                   │                   │
         ▼                   ▼                   ▼                   ▼
Block Table Mapping:
  Logical Block 0 ──► Physical Block #7  (VRAM offset 0x7000)
  Logical Block 1 ──► Physical Block #2  (VRAM offset 0x2000)
  Logical Block 2 ──► Physical Block #19 (VRAM offset 0x1900)
  Logical Block 3 ──► Physical Block #4  (VRAM offset 0x0400)

Physical VRAM Memory Pool:
  [Block 0] [Block 1] [Block 2 (B1)] [Block 3] [Block 4 (B3)] ... [Block 7 (B0)] ... [Block 19 (B2)]
```

### Key Architectural Invariants
* **Fixed Block Size**: Memory is divided into small, non-contiguous blocks holding a fixed number of tokens (typically $B = 16$ or $B = 32$).
* **On-Demand Allocation**: Physical blocks are allocated only when a request generates a token that crosses a block boundary.
* **Bounded Internal Fragmentation**: Wasted memory is strictly confined to the final uncompleted block of a sequence:
  $$\text{Max Wasted Tokens per Request} < B$$
  With $B=16$, waste is at most 15 tokens ($\approx 7.5 \text{ MB}$) per request regardless of context length, recovering **>96% of wasted VRAM**.
* **Zero-Copy Forking / Sharing**: Prefix caching (e.g., common system prompts or few-shot examples) simply increments a reference counter on the physical block table rather than duplicating memory.

---

## 4. Block Size Trade-Offs

Selecting block size $B$ balances hardware memory alignment against utilization:

| Block Size ($B$) | Kernel Memory Alignment | Waste per Request | Memory Overhead |
| :--- | :--- | :--- | :--- |
| **8 Tokens** | Poor memory coalescing | $\le 7$ tokens ($\approx 3.5$ MB) | High block table pointer overhead |
| **16 Tokens** *(Our Default)* | **Optimal balance** | $\le 15$ tokens ($\approx 7.5$ MB) | Low pointer overhead, clean tile alignment |
| **32 Tokens** | Maximum warp coalescing | $\le 31$ tokens ($\approx 15.5$ MB) | Moderate waste for short requests |

---

[⬅️ Previous: Hardware Roofline](01-Hardware-Roofline-Mechanics.md) · [🏠 Wiki Home](Home.md) · [➡️ Next: Scheduling Taxonomy](03-Scheduling-Taxonomy.md)
