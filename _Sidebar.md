### 🧭 Knowledge Base

* **[🏠 Wiki Home](https://github.com/Malav786/llm-inference-control-plane/wiki)**

---

### 📚 Architecture Chapters

1. **[01. Hardware Roofline](01-Hardware-Roofline-Mechanics.md)**
   * *Compute vs. Memory Wall*
   * *Operational Intensity & MFU*
   * *H100 / A100 / L40S Silicon*

2. **[02. Memory Virtualization](02-Memory-Virtualization.md)**
   * *KV-Cache Byte Calculations*
   * *PagedAttention Virtual Blocks*
   * *Fragmentation Analysis*

3. **[03. Scheduling Taxonomy](03-Scheduling-Taxonomy.md)**
   * *Head-of-Line Blocking*
   * *Chunked Prefill (Sarathi)*
   * *Dynamic Preemption & Fast-Lane*

4. **[04. Engine Internals](04-Simulation-Engine-Internals.md)**
   * *Discrete-Event Stepping*
   * *EngineView Immutability*
   * *Async Thread Offloading*

5. **[05. Telemetry & APIs](05-Telemetry-Contract-and-APIs.md)**
   * *WebSocket Stream Specs*
   * *Rolling-Window Percentiles*
   * *HMAC-SHA256 Webhooks*

6. **[06. Verification & CI](06-Verification-and-Testing.md)**
   * *Monotonicity Proofs*
   * *Order-of-Magnitude Bounds*
   * *Multi-Job CI Pipeline*

---

### 🌐 Project Links

* [🐙 GitHub Repository](https://github.com/Malav786/llm-inference-control-plane)
* [⚡ Live Global Demo](https://llm-inference-control-plane.mchamp-2509.workers.dev)
* [💼 Author Portfolio](https://malavchampaneria.com/)

---

### ⚡ Quick Reference

```
Prefill: Compute-Bound
  FLOPs ≈ 2 * P * tokens
Decode:  Bandwidth-Bound
  bytes ≈ weights + KV_cache
Block:   16 tokens/block
Default: NVIDIA H100 (3.35 TB/s)
```
