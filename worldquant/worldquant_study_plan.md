---
layout: simple
title: "WorldQuant Senior/Lead SWE — Integrated Study Plan"
permalink: /worldquant/worldquant_study_plan
---

# WorldQuant Senior/Lead SWE — Integrated Study Plan

**Scope:** Python/backend/data-platform preparation for quantitative-research engineering. Confirm the current role and interview format with the recruiter. This is not evidence of WorldQuant's internal architecture, scale, interview rounds, or scoring weights.

## In 60 seconds

- **One curriculum, two repositories.** [python-books integrated guide](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/README.md) owns engineering explanations and runnable references. CSES owns its fourteen problem analyses, pattern/design resources, historical research, question bank, and tracker.
- **Choose one route:** six-week platform sprint for strong foundations, or eight-week backend foundation route. They are alternatives, not fourteen mandatory weeks.
- **Baseline:** 10 hours/week, including 2–3 full coding problems total. Daily recall is useful; daily full problems require a larger budget.
- [Senior SWE Prep](worldquant_senior_swe_prep) preserves the checklists and historical research. Keep one mistake/evidence log across both repositories.

## Six-week platform sprint

| Week | Engineering knowledge (python-books) | Selected CSES practice | Design/deliverable |
|---|---|---|---|
| 1 | [Storage/lakehouse](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-01-storage-lakehouse.md): Parquet, Iceberg/Delta, layouts, SQL plans | [Counting Pairs](counting_pairs), [Degree](degree_of_an_array) | [Object storage](../system_design/design-s3-object-storage); layout benchmark + memo |
| 2 | [Python performance](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-02-python-performance.md): buffers, bounded queues, profiling, request/session ownership | [Sliding Minimum](sliding_window_minimum), [Maximum of Minimums](maximum_of_sliding_window_minimums), [Rolling Rank](rolling_rank_in_a_sliding_window) | Bounded pipeline + measured memory; ownership tests |
| 3 | [Ingestion/correctness](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-03-ingestion-correctness.md): availability, revisions, manifests, idempotency, quality; outbox/Airflow | [Consecutive-Increasing Path](longest_consecutive_increasing_path_in_a_grid), [Biological Hazards](biological_hazards), [Binary Partition](three_way_equal_value_partition) | [Data pipeline](../system_design/design-data-pipeline), [message queue](../system_design/design-message-queue); cutoff/crash tests |
| 4 | [Distributed/global](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-04-distributed-global.md): fairness, isolation, reproducibility, replication/fencing | [Top-K Portfolio](top_k_portfolio_selection_with_stability_constraint), [Minimum Swaps](minimum_swaps_to_sort_by_popularity) | Scheduler/recovery memo; [observability](../system_design/design-observability-platform) |
| 5 | [Coding references](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-05-coding.md) + [quant contracts](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/quant-research-coding.md) | Choose 2–3 from [Rank Transform](cross_sectional_rank_transform), [EWMA](online_ewma_mean_and_variance), [Correlation](rolling_correlation_with_missing_values), [IC](rolling_information_coefficient_at_scale) | Tested invariants, numerical oracles, timed explanation |
| 6 | [Leadership](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/week-06-leadership.md): incidents, mentoring, RFCs, mocks | Re-solve failed problems; mixed mocks count toward the weekly total | Two architecture narratives, five STAR+L stories, final mock loop |

All fourteen analyses are mapped above; the table is a menu, not a requirement to solve every listed problem each week. The [quant-coding companion](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/quant-research-coding.md) adds contracts and numerical reasoning without copying implementations. Choose the smallest falsifiable lab rather than implementing every proposed experiment.

## Unified 8-week schedule

This retains the existing anchor and matches the [python-books eight-week route](https://github.com/phuongdinh1411/python-books#eight-week-route). The [integrated guide's checkpoint table](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/README.md#integrated-foundation-route-checkpoints) maps these weeks to platform depth. Advanced checkpoints replace optional work; they are not extra labs added without a budget.

| Week | Main track (python-books) | CSES practice menu (2–3/week) | System design (this repo) |
|---|---|---|---|
| 1 | Python internals + asyncio | Arrays, hashing, two pointers; [Counting Pairs](counting_pairs), [Degree of an Array](degree_of_an_array) | — |
| 2 | FastAPI + async SQLAlchemy + pytest | Sliding window + monotonic deque; [Sliding Window Minimum](sliding_window_minimum), [Rolling Rank](rolling_rank_in_a_sliding_window) | — |
| 3 | SQL + PostgreSQL | Binary search on answer, heaps; [Top-K Portfolio](top_k_portfolio_selection_with_stability_constraint) | [Key-value store](../system_design/design-key-value-store) |
| 4 | Kafka + idempotent ingestion | Graphs (BFS/DFS, union-find, topological sort); [Consecutive-Increasing Path](longest_consecutive_increasing_path_in_a_grid) | [Message queue](../system_design/design-message-queue) |
| 5 | ETL/Airflow + quality gates/backfills | DP (knapsack, intervals); **separate sweep:** [Biological Hazards](biological_hazards); [Binary Partition](three_way_equal_value_partition) | [Data pipeline](../system_design/design-data-pipeline) |
| 6 | Financial data/platform design | Quant streaming stats; [Rank Transform](cross_sectional_rank_transform); [Online EWMA](online_ewma_mean_and_variance), [Rolling Correlation](rolling_correlation_with_missing_values), [Rolling IC](rolling_information_coefficient_at_scale) | [Payment system](../system_design/design-payment-system), [Observability](../system_design/design-observability-platform) |
| 7 | Network/security + low-level design | Segment/Fenwick tree follow-ups; [Min Swaps](minimum_swaps_to_sort_by_popularity) | Low-level design pages below |
| 8 | Mocks + behavioral | Timed mixed sets: 2 mediums in 45 min | Timed 45-min mocks (topics below) |

---

## Budget and priorities

| Activity | Hours/week | Output |
|---|---:|---|
| Engineering lab + reading | 3.0 | Small measured experiment or foundation-service increment |
| System design + review | 3.0 | Design, failure analysis, or recovery memo |
| Coding + mistake review | 2.5 | 2–3 full problems including mixed sets; short recall |
| Leadership + mock feedback | 1.5 | Evidence-backed story/narrative iteration |
| **Total** | **10.0** | Shared across both repositories |

At eight hours, reduce experiment size and optional reading, not correctness tests. The former daily 60–90-minute main track plus 1–2 full problems is a higher-time-budget option, not this baseline.

- **Must:** Python ownership/concurrency, SQL, availability-aware correctness, idempotency, bounded state, algorithm invariants, recovery, truthful leadership evidence.
- **Should:** role-relevant API framework, orchestration, observability, schema contracts, storage mechanics, caching, admission control.
- **Later/conditional:** several distributed frameworks, advanced trees, full multi-region deployment, C++/kdb+, extensive AI tooling unless the current role requires them.

These are study priorities, not employer weights. Historical framework nice-to-haves should not automatically outrank language/system fundamentals. Lakehouse/catalog depth matters more for platform work than API-focused backend work.

The merged [backend/SQL/orchestration/security chapter](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/backend-data-foundations.md) supplies deeper knowledge for this older route: MVCC/index qualifications, API ownership/tests, outbox, Airflow intervals, Linux/observability, and conditional AI/finance preparation.

---

## DSA Track (both routes)

**Goal:** explain the invariant, implement correctly, test counterexamples, and defend actual complexity. Learn new patterns untimed; use 20–25-minute implementation drills for familiar ones, not a promise to solve any medium that fast.

The targets below are a longer-term problem menu, not additions to the 2–3-per-week budget. Section week numbers below refer to the eight-week foundation route.

| Topic | Resource | Target |
|-------|----------|--------|
| Graphs (BFS/DFS/Dijkstra/Union-Find) | [`pattern/Graph.md`](../pattern/graph) | 5 medium problems |
| DP (knapsack, intervals, bitmask) | [`pattern/DP.md`](../pattern/dp), [`KnapsackDP`](../pattern/knapsack-dp-youknowwho) | 5 medium problems |
| Binary search on answer | [`pattern/BinarySearch.md`](../pattern/binary-search) | 3 problems |
| Heaps / Priority queues | [`pattern/Heap.md`](../pattern/heap) | 3 problems |
| Segment tree / Fenwick tree | [`pattern/SegmentTree.md`](../pattern/segment-tree), [`FenwickTree.md`](../pattern/fenwick-tree) | 2 problems each |

### Recommended LeetCode Problems

```
Graphs:    207 (Course Schedule), 743 (Network Delay), 684 (Redundant Connection)
DP:        322 (Coin Change), 1143 (LCS), 416 (Partition Equal Subset)
Binary Search: 1011 (Ship Packages), 875 (Koko Bananas)
Heap:      215 (Kth Largest), 295 (Median from Stream)
```

---

## System Design (HLD)

**Goal:** Fluently walk through a distributed system design with trade-offs, failure modes, and scaling strategies.

### Existing resources to review

| Topic | Resource | Gap to fill |
|-------|----------|-------------|
| Message queues / event streaming | [`design-message-queue.md`](../system_design/design-message-queue) | Add Kafka internals: partitions, consumer groups, offset management |
| Key-value store / caching | [`design-key-value-store.md`](../system_design/design-key-value-store) | Add Redis pub/sub, eviction policies (LRU vs LFU) |
| Distributed object storage | [`design-s3-object-storage.md`](../system_design/design-s3-object-storage) | Review consistent hashing |
| Payment / financial systems | [`design-payment-system.md`](../system_design/design-payment-system) | Distinguish delivery from unique business effects; define the sink transaction scope |

### Role-relevant practice guides

| Guide | Practice focus |
|-------|-------------------------------|
| [`design-data-pipeline.md`](../system_design/design-data-pipeline) | Generic scaffold; add availability, revisions, publication gates, and crash protocols |
| [`design-observability-platform.md`](../system_design/design-observability-platform) | Add freshness/correction SLIs and incident evidence, not only tool names |

### System design interview framework (40-minute timeline)

```
0–5 min   Clarify scope: scale, consistency requirements, read/write ratio
5–15 min  High-level design: components, data flow, APIs
15–30 min Deep dive: chosen bottleneck (storage, queue, caching layer)
30–35 min Trade-offs, failure handling, monitoring
35–40 min Follow-up questions
```

---

## Python Deep Dive (main track weeks 1–2)

**Goal:** Demonstrate senior-level Python knowledge — not just "Python works" but *why* it works and where it breaks.

### asyncio internals

```python
# sketch: fetch() and aiohttp are assumed
import asyncio

# One event-loop thread advances one task at a time cooperatively.
# Local-file operations may block; async def does not offload them.
# GIL-enabled pure-Python CPU work often needs processes; native kernels may release the GIL.
# This sketch creates all tasks up front; it is NOT bounded-memory ingestion.

async def fetch_all(urls: list[str]) -> list[str]:
    async with aiohttp.ClientSession() as session:
        # gather() fires all coroutines concurrently, waits for all
        return await asyncio.gather(*[fetch(session, url) for url in urls])

# TaskGroup (Python 3.11+) — cancels siblings on non-cancellation failure
async def safe_fetch_all(session, urls: list[str]) -> list[str]:
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(fetch(session, url)) for url in urls]
    return [t.result() for t in tasks]
```

| Concept | Key point |
|---------|-----------|
| Event loop | Single-threaded; runs coroutines cooperatively via `await` yield points |
| `gather()` vs `wait()` | `gather` raises the first error but does **not** cancel the other awaitables (or collects errors with `return_exceptions=True`); `wait` returns `(done, pending)` sets so you handle partial results |
| `TaskGroup` | Non-cancellation child failure cancels siblings; failures are grouped, with special handling for KeyboardInterrupt/SystemExit (Python 3.11+) |
| GIL impact | asyncio overlaps I/O waits on one thread, so the GIL is not the bottleneck; for CPU work use `ProcessPoolExecutor` |
| Blocking-call pitfall | Blocking code inside `async def` stalls every coroutine; use an async library, or offload with `asyncio.to_thread` / `run_in_executor` |

### FastAPI patterns

```python
# sketch: User model and async_session come from the SQLAlchemy block below
from collections.abc import AsyncIterator
from fastapi import FastAPI, Depends
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

app = FastAPI()

# Dependency injection: DB session per request, auto-closed
async def get_db() -> AsyncIterator[AsyncSession]:
    async with async_session() as session:
        yield session  # `async with` closes the session after the response

@app.get("/users/{user_id}")
async def get_user(user_id: int, db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(User).where(User.id == user_id))
    return result.scalar_one_or_none()
```

### SQLAlchemy async patterns

```python
# fragment: User, user_id, and data are assumed
from sqlalchemy import select
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker
from sqlalchemy.orm import selectinload

# Async engine — use asyncpg driver
engine = create_async_engine("postgresql+asyncpg://user:pass@host/db")
async_session = async_sessionmaker(engine, expire_on_commit=False)

# Eager loading prevents N+1 queries
stmt = select(User).options(selectinload(User.orders)).where(User.id == user_id)

# Upsert pattern (PostgreSQL)
from sqlalchemy.dialects.postgresql import insert
stmt = insert(User).values(**data).on_conflict_do_update(
    index_elements=["email"], set_={"name": data["name"]}
)
```

### pytest patterns

**Incomplete test sketch:** fixture rollback does not undo commits already made by the application. Use and verify a disposable database/schema, explicit cleanup, or correctly configured external-transaction/savepoint isolation for commit-capable integration tests. The example below is not proof of isolation.

```python
# sketch: needs pytest-asyncio (asyncio_mode = "auto") or @pytest.mark.anyio
import pytest
from httpx import AsyncClient

@pytest.fixture
async def db_session():
    async with async_session() as session:
        yield session
        await session.rollback()  # only rolls back a still-active transaction

@pytest.mark.parametrize("email,valid", [
    ("a@b.com", True),
    ("notanemail", False),
])
async def test_email_validation(email, valid):
    assert validate_email(email) == valid

# Testing async FastAPI routes
async def test_get_user(client: AsyncClient):
    response = await client.get("/users/1")
    assert response.status_code == 200
```

### Python internals cheat sheet

| Question | Answer |
|----------|--------|
| What is the GIL? | On GIL-enabled CPython, one thread at a time executes Python bytecode; native code may release it. Optional free-threaded builds from 3.13 need separate compatibility/synchronization analysis. |
| When does asyncio help? | I/O-bound: DB, HTTP, file. Not CPU-bound. |
| `threading` vs `asyncio` | threading for legacy blocking libs; asyncio for modern async-native code |
| `__slots__` | Can remove an instance dictionary if the inheritance hierarchy permits; measure memory rather than assuming universal savings |
| Descriptor protocol | How `@property`, `@classmethod` work — `__get__/__set__/__delete__` |
| `functools.cache` vs `lru_cache` | `cache` = unbounded `lru_cache`; use `lru_cache(maxsize=N)` for bounded caching |

---

## Data Pipelines & Databases (main track weeks 3–5)

**Goal:** Design, build, and diagnose the synthetic practice pipeline. The integrated [foundation chapter](https://github.com/phuongdinh1411/python-books/blob/main/worldquant-prep/backend-data-foundations.md) provides fuller correctness/ownership contracts; the older snippets below remain incomplete teaching sketches.

### PostgreSQL internals

| Topic | What to know |
|-------|-------------|
| `EXPLAIN ANALYZE` | Read the query plan: Seq Scan vs Index Scan, actual vs estimated rows, buffers |
| Index types | B-tree (default, range/equality), GIN (full-text, JSONB), partial index (`WHERE active = true`) |
| MVCC | Read Committed snapshots are per statement; Repeatable Read uses a transaction snapshot. Long readers can hold back cleanup. |
| `VACUUM ANALYZE` | VACUUM makes dead-tuple space reusable when safe; ANALYZE updates statistics. Ordinary VACUUM generally does not shrink the whole file. |
| Window functions | `ROW_NUMBER()`, `LAG()`, `LEAD()`, `SUM() OVER (PARTITION BY ...)` — essential for financial data |

### SQL optimization checklist

```sql
-- 1. INCLUDE can support index-only scans; visibility may still require heap reads.
CREATE INDEX idx_orders_user ON orders(user_id) INCLUDE (amount, created_at);

-- 2. Prefer sargable ranges when appropriate; expression indexes can support functions.
-- BAD:  WHERE DATE(created_at) = '2024-01-01'
-- GOOD: WHERE created_at >= '2024-01-01' AND created_at < '2024-01-02'

-- 3. Eligible side-effect-free CTEs may be folded; multiple references and explicit
-- MATERIALIZED / NOT MATERIALIZED affect behavior. Verify the actual plan.

-- 4. Upsert with ON CONFLICT
INSERT INTO prices (symbol, date, close)
VALUES ('AAPL', '2024-01-01', 185.20)
ON CONFLICT (symbol, date) DO UPDATE SET close = EXCLUDED.close;
```

### Kafka fundamentals

```
Producer → [Topic: prices] → Consumer Group A (analytics service)
                           → Consumer Group B (risk service)

Topic partitioning:
  - Partition count = max parallelism for a consumer group
  - Messages with same key → same partition → ordered delivery per key
  - Offset = position within partition; consumers commit offsets

Delivery semantics:
  at-most-once   → commit before processing (may lose messages)
  at-least-once  → commit after processing (may duplicate — handle with idempotency)
  exactly-once   → Kafka transactions + idempotent producer, Kafka-to-Kafka only;
                   external sinks still need idempotent writes (upsert by key)
```

| Setting | Purpose |
|---------|---------|
| `acks=all` | Producer waits for all in-sync replicas to acknowledge |
| `enable.idempotence=true` | Deduplicates retried producer sends |
| `isolation.level=read_committed` | Consumer only reads committed transactions |
| `auto.offset.reset=earliest` | Without a valid committed offset, start from earliest retained data; does not rewind valid existing offsets |

### Airflow DAG patterns

**Legacy/version-dependent sketch:** pin Airflow and check its import paths. Pass immutable object/manifest IDs through XCom for bulk data, not full row lists. Use explicit data intervals, timezone-aware dates, rerun-safe writes, bounded backfills, and publication gates. This block has not been deployed or tested.

```python
# sketch: fetch_from_source_api, normalize, upsert_to_postgres are assumed
from airflow.decorators import dag, task
from datetime import datetime, timedelta

@dag(
    schedule="0 6 * * *",          # daily at 06:00 (scheduler timezone, UTC by default)
    start_date=datetime(2024, 1, 1),
    catchup=False,
    default_args={"retries": 2, "retry_delay": timedelta(minutes=5)},
)
def prices_pipeline():

    @task
    def extract() -> list[dict]:
        return fetch_from_source_api()

    @task
    def transform(raw: list[dict]) -> list[dict]:
        return [normalize(row) for row in raw]

    @task
    def load(rows: list[dict]):
        upsert_to_postgres(rows)

    load(transform(extract()))

prices_pipeline()
```

| Pattern | Use case |
|---------|---------|
| `@task` decorator (TaskFlow API) | Clean Python tasks with automatic XCom passing |
| Sensor operators | Wait for file/DB condition before proceeding |
| `depends_on_past=True` | Dependency on the previous task instance under the installed version's rules; not a cross-DAG quality guarantee |
| External task sensor | Cross-DAG dependencies |

### Batch vs streaming decision matrix

| Factor | Choose Batch | Choose Streaming |
|--------|-------------|-----------------|
| Latency requirement | Minutes to hours OK | Seconds or less required |
| Data volume | Any | Continuous high-throughput |
| Complexity | Simple transforms | Complex stateful aggregations |
| Cost | Lower ops overhead | Higher (Kafka cluster, state management) |
| Example | End-of-day P&L calculation | Real-time fraud detection |

---

## Low-Level Design & Software Architecture (week 7)

**Goal:** Design clean, extensible systems — demonstrate senior judgment on trade-offs.

### Existing resources to review

| Resource | Focus for WorldQuant |
|----------|---------------------|
| [`digital-wallet-service.md`](../low_level_design/digital-wallet-service) | Idempotency keys, double-spend prevention, audit log |
| [`logging-framework.md`](../low_level_design/logging-framework) | Observer pattern, structured logging, async log buffers |
| [`lru-cache.md`](../low_level_design/lru-cache) | Thread safety with `asyncio.Lock`, TTL-based expiration |

### Design patterns for financial software

| Pattern | When to use | Example |
|---------|------------|---------|
| **Strategy** | Swappable algorithms | Different pricing models per instrument |
| **Factory** | Object creation based on type | Create `EquityOrder` vs `FuturesOrder` |
| **Observer** | React to state changes | Publish P&L updates to multiple consumers |
| **Circuit Breaker** | Protect against cascading failures | Stop calling a failing downstream API |
| **Saga** | Distributed transactions without 2PC | Multi-service trade settlement |
| **Outbox** | Reliable event publishing | Atomically write business + outbox rows in one DB transaction; relay to Kafka later with duplicate-safe consumption |

### Circuit breaker implementation sketch

**Incomplete concurrency model:** no limit on half-open probes or protection against stale concurrent successes resetting newly opened state. Failure classification, validation, and cancellation policy are also missing. Discuss the state machine; do not treat it as production-ready code.

```python
import time

class ServiceUnavailableError(Exception):
    pass

class CircuitBreaker:
    def __init__(self, failure_threshold=5, reset_timeout=60):
        self.state = "CLOSED"   # CLOSED → OPEN → HALF_OPEN → CLOSED or OPEN
        self.failures = 0
        self.threshold = failure_threshold
        self.reset_timeout = reset_timeout
        self.reset_at = 0.0

    async def call(self, func, *args):
        if self.state == "OPEN":
            if time.monotonic() < self.reset_at:
                raise ServiceUnavailableError()
            self.state = "HALF_OPEN"

        try:
            result = await func(*args)
            self._on_success()
            return result
        except Exception:
            self._on_failure()
            raise

    def _on_failure(self):
        self.failures += 1
        if self.state == "HALF_OPEN" or self.failures >= self.threshold:
            self.state = "OPEN"
            self.reset_at = time.monotonic() + self.reset_timeout

    def _on_success(self):
        self.failures = 0
        self.state = "CLOSED"
```

---

## Mock Interviews & Behavioral (week 8)

### System design mock topics (practice scenarios, not confirmed rounds)

1. **Design a real-time market data pipeline** — Kafka ingestion → normalization → time-series DB → API
2. **Design a backtesting platform** — historical data retrieval, parallel simulation, result storage
3. **Design a financial data warehouse** — ETL, slowly-changing dimensions, query optimization

### Behavioral prep (STAR format)

| Question type | Story to prepare |
|---------------|-----------------|
| Debugging production incident | A time you diagnosed a non-obvious failure under pressure |
| High-autonomy architecture decision | A time you owned a technical direction without explicit direction |
| Mentoring a junior engineer | A time your code review or pairing meaningfully improved someone's work |
| Trade-off decision | A time you chose simplicity over completeness (or vice versa) and why |
| Cross-functional communication | A time you translated a technical constraint for a non-engineer stakeholder |

### "Why WorldQuant" prep

- WorldQuant's **BRAIN platform** — quantitative alpha research using statistical signals
- They run **systematic strategies** — everything is data-driven, pipelines are business-critical
- Unique angle: engineering work directly ties to investment performance — high stakes, high feedback loop

---

## Pages Built for This Plan

| Page | Status | Why |
|------|--------|-----|
| [`system_design/design-data-pipeline.md`](../system_design/design-data-pipeline) | ✅ Created | Core WorldQuant use case |
| [`pattern/AsyncPython.md`](../pattern/async-python) | ✅ Created | Senior Python differentiator |
| [`system_design/design-observability-platform.md`](../system_design/design-observability-platform) | ✅ Created | OpenTelemetry/Grafana/ELK from JD |
