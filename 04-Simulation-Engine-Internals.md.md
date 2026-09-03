# ⚙️ Chapter 4: Simulation Engine Internals & Async Runtime

[⬅️ Previous: Scheduling Taxonomy](03-Scheduling-Taxonomy.md) · [🏠 Wiki Home](Home.md) · [➡️ Next: Telemetry & APIs](05-Telemetry-Contract-and-APIs.md)

---

## 1. Discrete-Event Architecture

The simulation engine (`python_core/engine.py`) operates as a deterministic, discrete-event simulation harness. Time advances in discrete, monotonic integer steps ($t = 0, 1, 2, \dots$):

```
       Step t-1                     Step t                     Step t+1
┌────────────────────┐      ┌────────────────────┐      ┌────────────────────┐
│ • Collect Arrivals │      │ • Collect Arrivals │      │ • Collect Arrivals │
│ • Take Snapshot    │ ───► │ • Take Snapshot    │ ───► │ • Take Snapshot    │
│ • Run plan_step()  │      │ • Run plan_step()  │      │ • Run plan_step()  │
│ • Validate & Apply │      │ • Validate & Apply │      │ • Validate & Apply │
│ • Advance State    │      │ • Advance State    │      │ • Advance State    │
└────────────────────┘      └────────────────────┘      └────────────────────┘
```

---

## 2. The Immutability Contract (`EngineView`)

A critical design requirement is that scheduler algorithms (`plan_step(view)`) must have zero direct mutation access to engine state.

### The Immutable Snapshot
At the start of step $t$, the engine constructs an immutable snapshot (`EngineView` or `KvEngineView`):
```python
@dataclass(frozen=True)
class EngineView:
    step: int
    max_work: int
    waiting: tuple[Request, ...]    # Immutable tuple of frozen Request instances
    admitted: tuple[Request, ...]   # Immutable tuple of frozen Request instances
```
* Schedulers cannot alter `request.kv`, modify arrival sequences, or mutate queue arrays.
* Schedulers propose intent through an instance of `StepPlan`:
  ```python
  @dataclass
  class StepPlan:
      preempt: list[str] = field(default_factory=list)
      decode: list[str] = field(default_factory=list)
      prefill: list[PrefillOp] = field(default_factory=list)
  ```

---

## 3. Strict Validation Invariants (`_validate`)

Before the engine executes the actions inside a `StepPlan`, it subjects the plan to strict formal verification. If any invariant is violated, a `SchedulingError` is raised immediately:

```
StepPlan Submission
         │
         ├── 1. Liveness Check: Does the plan perform work if jobs are pending?
         ├── 2. Preemption Invariant: Are victims admitted and fully prefilled?
         ├── 3. Duplicate Invariant: Is any request scheduled in >1 action?
         ├── 4. Token Work Bound: sum(prefills) + len(decodes) <= max_work
         └── 5. Memory Capacity Bound: current_kv + allocated <= kv_capacity
```

### Invariant Equations
1. **Work Conservation**:
   $$\sum_{p \in \text{prefill}} \text{tokens}(p) + |\text{decode}| \le W_{\max}$$
   *(where $W_{\max}$ represents the configured `max_work` parameter)*

2. **KV-Cache Upper Bound**:
   $$\sum_{r \in \text{admitted} \setminus \text{preempt}} \text{kv}(r) + |\text{decode}| + \sum_{p \in \text{prefill}} \text{tokens}(p) \le C_{\text{KV}}$$
   *(where $C_{\text{KV}}$ represents the pool's `kv_capacity`)*

---

## 4. The Additive Generator Protocol (`run_stepwise`)

The original simulation harness provided a batch execution method (`Engine.run()`) that executed all steps to completion before returning a `SimResult`. To enable interactive, real-time stepping without altering the fixed harness contract, an additive generator was introduced:

```python
def run_stepwise(self, extra_requests_source=None) -> Iterator[Tuple[int, dict]]:
    ...
    while unfinished > 0:
        # Drain external live injections at step start
        if extra_requests_source is not None:
            new_reqs = extra_requests_source(step)
            for offset, req in new_reqs:
                ...
        
        # Advance single discrete step
        plan = self.plan_step(view)
        self._validate(plan, ...)
        
        # Yield single step result
        yield step, entry
        step += 1
```

---

## 5. Async Runtime Coordination & Executor Offloading

The simulation backend runs on FastAPI using standard Python `asyncio`. However, calculating matrix memory offsets and stepping scheduler loops is CPU-bound work. If executed directly inside an `async def` loop, the Python Global Interpreter Lock (GIL) and synchronous execution would starve the asyncio event loop, causing:
* WebSocket frame transmission lag.
* Dropped TCP packets on incoming REST API calls.
* Delayed ping/pong heartbeats.

### Thread Pool Offloading
In `backend/core/simulation_manager.py`, every step execution is dispatched to Python's default thread pool executor:

```python
# Runs in worker thread off the main event loop
step_idx, step_entry = await loop.run_in_executor(None, next, gen)
```

```
Async Event Loop Thread:
  [Receive WS Ping] ──► [Broadcast Telemetry] ──► [Listen REST Injection]
           │
           └── await loop.run_in_executor() ──┐
                                              ▼
ThreadPool Worker:                      [Execute Engine Tick] (CPU Bound)
                                              │
  [Resume Async Loop] ◄───────────────────────┘
```

This guarantees that WebSocket clients receive uninterrupted 60Hz telemetry frames even when heavy multi-request scheduling calculations occur.

---

[⬅️ Previous: Scheduling Taxonomy](03-Scheduling-Taxonomy.md) · [🏠 Wiki Home](Home.md) · [➡️ Next: Telemetry & APIs](05-Telemetry-Contract-and-APIs.md)
