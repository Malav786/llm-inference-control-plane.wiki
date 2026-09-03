# 🧪 Chapter 6: Systems Verification, Invariant Proofs, & CI

[⬅️ Previous: Telemetry & APIs](05-Telemetry-Contract-and-APIs.md) · [🏠 Wiki Home](Home.md)

---

## 1. Testing Philosophy for ML Systems Infrastructure

Testing ML systems infrastructure requires validating mathematical correctness, physical plausibility, and runtime determinism:

```
                  ┌─────────────────────────────────────┐
                  │      SYSTEMS TEST PYRAMID           │
                  ├─────────────────────────────────────┤
                  │ 1. Frontend Integration Smoke Tests │  --> React 19 / Vitest
                  ├─────────────────────────────────────┤
                  │ 2. Runtime Parity & Injection Tests │  --> Discrete Engine Steps
                  ├─────────────────────────────────────┤
                  │ 3. Physical Model Invariant Tests   │  --> Roofline Monotonicity
                  ├─────────────────────────────────────┤
                  │ 4. Algorithmic Unit Test Suite      │  --> Schedulers 1 to 6
                  └─────────────────────────────────────┘
```

---

## 2. Property-Based Latency Verification

The performance model (`backend/core/perf_model.py`) is verified using property-based testing in `backend/tests/test_perf_model.py`.

### A. Monotonicity Invariants
1. **Prefill Monotonicity**: Latency must strictly increase as input prompt size scales:
   $$T_{\text{prompt}}^{(1)} < T_{\text{prompt}}^{(2)} \implies \text{Latency}_{\text{prefill}}\left(T_{\text{prompt}}^{(1)}\right) < \text{Latency}_{\text{prefill}}\left(T_{\text{prompt}}^{(2)}\right)$$

2. **Decode Context Scaling**: As context length grows, memory traffic from the KV cache increases per forward pass:
   $$C^{(1)} < C^{(2)} \implies \text{Latency}_{\text{decode}}\left(C^{(1)}\right) \le \text{Latency}_{\text{decode}}\left(C^{(2)}\right)$$

### B. Physical Order-of-Magnitude Bounds
Tests enforce that analytical latency estimates fall within physically plausible silicon limits on an NVIDIA H100:
* A 128-token prefill must resolve between **$0.01 \text{ ms}$ and $50.0 \text{ ms}$** ($\approx 4.5 \text{ ms}$ theoretical).
* A single-token decode step must resolve between **$0.01 \text{ ms}$ and $20.0 \text{ ms}$** ($\approx 4.2 \text{ ms}$ theoretical).

---

## 3. Stepwise Engine Parity Verification

To prove that the additive `Engine.run_stepwise()` generator introduces zero behavioral deviations from the original fixed harness `Engine.run()`, `backend/tests/test_stepwise_engine.py` executes identical workloads across both interfaces:

```python
def test_same_log_as_run():
    # 1. Execute via batch run()
    ref_result = Engine(requests, fcfs_scheduler.plan_step, max_work=10).run()
    
    # 2. Execute via generator run_stepwise()
    sw_log = list(Engine(requests, fcfs_scheduler.plan_step, max_work=10).run_stepwise())
    
    # 3. Assert exact sequence and dictionary equality
    assert len(sw_log) == ref_result.steps
    for (sw_step, sw_entry), ref_entry in zip(sw_log, ref_result.log):
        assert sw_entry == ref_entry
```

### Live Injection Proof
A dedicated test guarantees that injected requests survive and are scheduled without corrupting preexisting workloads:
1. Long-running base workload initiated at $t=0$.
2. Secondary request injected dynamically at $t=2$ via `extra_requests_source`.
3. Test asserts that the injected request ID appears in the active `prefill` or `decode` action sets for $t \ge 2$, and that the base workload still completes successfully.

---

## 4. Frontend Isolated Smoke Testing (Vitest + jsdom)

Testing React 19 visualizers in headless CI environments often fails due to missing browser APIs (e.g. `ResizeObserver`, CSS canvas transforms, and `framer-motion` layout animations).

### The Lightweight Stub Pattern
In `frontend/src/test/App.smoke.test.tsx`, heavy canvas and animation components are replaced with deterministic test doubles:

```typescript
vi.mock('../components/factory/ConveyorBelt', () => ({
  ConveyorBelt: () => <div data-testid="conveyor-belt" />
}));
```

This isolates the test to verifying core state logic:
* Component mounts without runtime exceptions.
* Initial loading state renders before the first WebSocket packet.
* Amber `"Modeled Estimate"` badge is surfaced when `telemetry_kind == "modeled_estimate"`.
* Connection state toggles correctly between `Offline` and `Live Connected`.

---

## 5. Continuous Integration (CI) Architecture

The GitHub Actions pipeline (`.github/workflows/ci.yml`) executes three parallel jobs on every push and pull request:

```
CI - Build & Test Suite
├── 1. python-scheduler-tests (ubuntu-latest)
│      └── uv run python python_core/test_runner.py all
├── 2. python-backend-tests (ubuntu-latest)
│      └── uv run pytest backend/tests/ -v
└── 3. frontend-build-and-test (ubuntu-latest)
       ├── npm ci
       ├── npm test  (Vitest headless suite)
       └── npm run build  (Production bundle compilation)
```

---

[🏠 Back to Wiki Home](Home.md)
