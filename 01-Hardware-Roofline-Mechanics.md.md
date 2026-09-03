# ⚡ Chapter 1: Hardware Roofline Mechanics & Silicon Constraints

[🏠 Back to Wiki Home](Home.md) · [➡️ Next: Memory Virtualization](02-Memory-Virtualization.md)

---

## 1. The Roofline Model for Neural Accelerators

Modern deep learning workloads on GPUs are fundamentally bound by either **compute throughput** (Tensor Core FLOP/s) or **memory bandwidth** (HBM access rate in TB/s). The Roofline model visualizes this boundary:

```
Attainable Performance [TFLOP/s]
     ▲
Peak │                 ┌──────────────────────────────── (Compute Bound Ceiling)
FLOP │                /
Rate │               /
     │              /  <-- Knee Point (Machine Balance)
     │             /
     │            /
     │           / (Memory Bandwidth Bound Slope)
     │          /
     └─────────┴──────────────────────────────────────────►
               0      I_machine         Operational Intensity [FLOPs/Byte]
```

### The Machine Balance Knee Point
The machine balance point ($I_{\text{machine}}$) defines the exact threshold of operational intensity required to achieve 100% peak arithmetic throughput:

$$I_{\text{machine}} = \frac{\text{Peak Arithmetic Throughput (FLOP/s)}}{\text{Peak Memory Bandwidth (Bytes/s)}}$$

* For an **NVIDIA H100 SXM5**:
  $$I_{\text{machine}} = \frac{989 \times 10^{12} \text{ FLOP/s}}{3.35 \times 10^{12} \text{ Bytes/s}} \approx 295.2 \text{ FLOPs / Byte}$$
* Any kernel with an operational intensity below $\approx 295 \text{ FLOPs/byte}$ will leave GPU Tensor Cores partially idle, strictly throttled by the rate at which bits can travel across the HBM3 bus.

---

## 2. Prefill vs. Decode Phase Asymmetry

LLM inference operates under two polar-opposite regimes on the roofline curve:

### A. The Prefill Phase (Compute-Bound)
During prompt processing, the model evaluates $T_{\text{prompt}}$ tokens simultaneously. The dominant matrix multiplication is a large General Matrix Multiply (**GEMM**):

$$\text{Projection Dimensions} = [B \cdot T_{\text{prompt}}, D_{\text{model}}] \times [D_{\text{model}}, D_{\text{out}}]$$

Because the weight matrix is loaded once and reused across all $T_{\text{prompt}}$ tokens:
$$\text{Prefill Operational Intensity} \approx \frac{2 \cdot P \cdot T_{\text{prompt}}}{2 \cdot P} = T_{\text{prompt}} \text{ FLOPs/byte}$$
For a prompt of 1,024 tokens, Operational Intensity is $\approx 1,024 \text{ FLOPs/byte} > I_{\text{machine}}$. Therefore, **prefill operates on the horizontal compute ceiling**.

$$\text{Prefill Latency (seconds)} = \frac{2 \cdot P \cdot T_{\text{prompt}}}{\text{Peak TFLOP/s} \cdot 10^{12} \cdot \text{MFU}}$$

### B. The Decode Phase (Memory-Bandwidth-Bound)
During autoregressive generation, tokens are emitted sequentially ($T=1$). Every forward pass must stream the entirety of the model parameters from HBM into on-chip SRAM to compute activations for just **one token**:

$$\text{Decode Operational Intensity} \approx \frac{2 \cdot P \cdot 1}{2 \cdot P} \approx 1.0 \text{ FLOP/byte} \ll I_{\text{machine}}$$

Because $1.0 \ll 295$, **decode performance sits at the bottom of the memory-bandwidth slope**. Tensor Core utilization drops to negligible fractions ($< 5\%$), and speed is governed entirely by the byte-streaming rate of HBM.

$$\text{Decode Latency (seconds)} = \frac{\text{Model Weight Bytes} + \text{KV-Cache Bytes Read}}{\text{HBM Bandwidth (Bytes/s)}}$$

---

## 3. Model Flops Utilization (MFU)

Theoretical peak TFLOPS numbers quoted on hardware spec sheets assume 100% duty cycle of matrix cores with zero memory overhead, perfect pipeline alignment, and zero thermal throttling. In production, real kernels achieve a fraction of this known as **Model Flops Utilization (MFU)**:

$$\text{MFU} = \frac{\text{Observed FLOP/s}}{\text{Theoretical Peak FLOP/s}}$$

* **Vanilla Kernels**: 25% – 35% MFU due to kernel launch overhead, non-fused layer norms, and softmax overhead.
* **Optimized Fused Kernels (FlashAttention-2 / FlashInfer)**: 40% – 55% MFU.
* **Our Simulation Baseline**: Configured at a conservative, realistic **$\text{MFU} = 0.40$ (40%)**.

---

## 4. Hardware Comparison Matrix

The control plane models three distinct silicon configurations reflecting cloud and on-premise serving tiers:

| Specification | NVIDIA H100 SXM5 | NVIDIA A100 SXM4 | NVIDIA L40S PCIe |
| :--- | :--- | :--- | :--- |
| **Architecture** | Hopper (GH100) | Ampere (GA100) | Ada Lovelace (AD102) |
| **VRAM Capacity** | 80 GB HBM3 | 80 GB HBM2e | 48 GB GDDR6 |
| **Memory Bandwidth** | **3.35 TB/s** | **2.03 TB/s** | **0.86 TB/s** |
| **FP16 Tensor TFLOPS** | **989 TFLOPS** | **312 TFLOPS** | **366 TFLOPS** |
| **Machine Balance** | 295 FLOPs/Byte | 153 FLOPs/Byte | 425 FLOPs/Byte |
| **Target Workload** | Massive batched serving | Standard high-perf inference | Cost-sensitive low-concurrency |

---

[🏠 Back to Wiki Home](Home.md) · [➡️ Next: Memory Virtualization](02-Memory-Virtualization.md)
