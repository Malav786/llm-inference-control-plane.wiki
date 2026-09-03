# 📡 Chapter 5: Telemetry Contracts, WebSocket Streams, & APIs

[⬅️ Previous: Engine Internals](04-Simulation-Engine-Internals.md) · [🏠 Wiki Home](Home.md) · [➡️ Next: Verification & Testing](06-Verification-and-Testing.md)

---

## 1. WebSocket Protocol & Frame Architecture

Live telemetry is streamed over full-duplex WebSockets at endpoint:
```
ws://localhost:8000/ws/telemetry
```

### Handshake & Lifecycle
1. **Connection Initiation**: Client opens WebSocket connection.
2. **Initial State Handshake**: Server immediately emits an initial `connected` frame carrying current engine configuration.
3. **Tick Streaming**: At every engine step, the server broadcasts an updated `TelemetrySnapshot` JSON payload.
4. **Graceful Degradation**: If the backend disconnects, the frontend client switches to a deterministic local fallback simulator, preserving UI responsiveness while attempting reconnection every 3,000 ms.

---

## 2. Telemetry Payload Schema Specification

Every broadcast frame conforms to the `TelemetrySnapshot` interface:

```typescript
interface TelemetrySnapshot {
  step: number;                          // Monotonic discrete simulation step counter
  timestamp: number;                     // Unix epoch timestamp (seconds)
  strategy: string;                      // Identifier (e.g. 'priority', 'chunked')
  strategy_label: string;                // Human-readable algorithm description
  hardware: string;                      // Display name (e.g. 'NVIDIA H100 SXM')
  telemetry_kind: 'modeled_estimate';    // Explicit telemetry provenance flag
  metrics: Metrics;
  step_actions: StepActions;
  kv_blocks: KVBlock[];
}
```

### Metrics Field Breakdown

```typescript
interface Metrics {
  ttft_p99_ms: number | null;            // 99th percentile Time-to-First-Token
  tpot_avg_ms: number | null;            // Average Time-per-Output-Token
  throughput_tokens_sec: number;         // Total tokens processed per unit time
  sm_compute_util_pct: number;           // Implied GPU Streaming Multiprocessor %
  hbm_bandwidth_util_pct: number;        // Implied HBM memory bus utilization %
  kv_capacity_blocks: number;            // Total physical 16-token memory blocks
  allocated_blocks: number;              // Currently claimed physical blocks
  kv_utilization_pct: number;            // (allocated_blocks / total_blocks) * 100
  cost_per_hour_usd: number;             // Real-time infrastructure operating cost
  ttft_p50_ms?: number | null;           // Median TTFT
  ttft_p95_ms?: number | null;           // 95th percentile TTFT
}
```

---

## 3. Percentile Computation Mathematics

Unlike naive systems that simulate percentiles using random noise, this control plane maintains an exact rolling FIFO sample window ($W = 200$ samples) inside `backend/core/perf_model.py`.

```
Sample Stream: [14.2ms, 18.1ms, 22.4ms, 15.0ms, ...] ──► FIFO Window (maxlen=200)
                                                                 │
                                                                 ▼
                                                         Sorted Array Data
                                                                 │
                                                   Linear Rank Interpolation:
                                                   idx = (p / 100.0) * (n - 1)
```

### Linear Rank Interpolation Formula
For percentile $p \in [0, 100]$ over $n$ sorted samples $x_0 \le x_1 \le \dots \le x_{n-1}$:

$$i = \frac{p}{100} \cdot (n - 1)$$
$$\text{Rank}(p) = x_{\lfloor i \rfloor} + (i - \lfloor i \rfloor) \cdot (x_{\lceil i \rceil} - x_{\lfloor i \rfloor})$$

### Null Invariant
If $n = 0$ (no requests have finished or arrived), the function returns `None` (`null` in JSON). Under no circumstances is a synthetic default generated.

---

## 4. REST Control Plane API Reference

All REST operations reside under `/api/v1/simulation`.

```
POST /api/v1/simulation/start
  Payload: {
    "strategy": "priority",
    "hardware": "h100_sxm",
    "scenario": "rush_hour_spike",
    "max_work": 4096,
    "kv_capacity": 8192
  }

POST /api/v1/simulation/speed?interval_ms=250
  Adjusts engine tick rate between 50 ms (fast) and 3000 ms (slow motion).

POST /api/v1/simulation/pause
  Halts simulation loop; freezes conveyor belt and metrics.

POST /api/v1/simulation/inject
  Payload: {
    "request_id": "VIP-999",
    "prompt_len": 256,
    "max_tokens": 128,
    "priority": 10
  }
  Injects request directly into the live engine's active arrival queue.
```

---

## 5. Webhook Events & HMAC SHA-256 Signatures

The control plane dispatches automated HTTP webhooks to external endpoints when significant cluster events occur:
* `request.preempted`: Dispatched when a job is evicted from VRAM.
* `request.completed`: Dispatched when an admitted job finishes output generation.
* `kv.capacity_warning`: Dispatched when memory utilization exceeds 85%.

### Security Signature Verification
Every webhook request includes an `X-Signature-256` header calculated as:

$$\text{Signature} = \text{HMAC-SHA256}(\text{payload}, \text{secret})$$

In Python:
```python
signature = hmac.new(secret_bytes, payload_bytes, hashlib.sha256).hexdigest()
```

Receiving services verify authenticity by comparing the hex digest against their shared secret.

---

[⬅️ Previous: Engine Internals](04-Simulation-Engine-Internals.md) · [🏠 Wiki Home](Home.md) · [➡️ Next: Verification & Testing](06-Verification-and-Testing.md)
