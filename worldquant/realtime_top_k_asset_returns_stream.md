---
layout: simple
title: "Real-time Top-K Asset Returns Stream"
permalink: /worldquant/realtime_top_k_asset_returns_stream
difficulty: Medium
tags: [heap, sliding-window, streaming, design, worldquant]
---

# Real-time Top-K Asset Returns Stream

## Problem Overview

| Attribute | Value |
|-----------|-------|
| **Difficulty** | Medium |
| **Category** | Heap / Sliding Window / Streaming Design |
| **Key Technique** | Per-asset ring buffer and running sum, plus a lazy-deletion max-heap (or an ordered set) |
| **Source** | [Terview: WorldQuant](https://terview.ai/interview-questions-bank/worldquant), Mid-level SWE, Online Assessment |

> Terview gives a short prompt. The API, window semantics, tie-breaking, examples, and constraints below are a reconstruction that matches it.

### In 60 seconds
- **Pattern:** Sliding window per key, plus a top-K index over all keys.
- **Key insight:** Each new observation changes the average of **one** asset. Update that asset's window sum in O(1). Push its new score onto a max-heap tagged with a version number, and skip stale entries at query time. A balanced BST or `SortedList` keyed by `(-avg, asset)` also works.
- **Complexity:** `add` O(log M), `top_k` O(K log M) amortized. M is the number of assets.
- **Trap:** Ask what "last N observations" means: per asset or global. Ask how to break ties, and how to treat assets with fewer than N observations.

---

## Problem Statement

You receive a continuous stream of `(asset_id, return)` observations. Design a class that keeps track of the **K assets with the highest average return over each asset's last `N` observations**.

```python
class TopKAverageReturns:
    def __init__(self, n: int): ...
    def add(self, asset: str, ret: float) -> None: ...   # ingest one observation
    def top_k(self, k: int) -> list[str]: ...            # current top-k assets
```

**Semantics:**
- The window is **per asset**: an asset's score is the mean of its most recent `min(N, count)` returns. Assets with fewer than `N` observations are averaged over what they have.
- `top_k(k)` returns asset ids sorted by score, highest first. **Ties** go to the lexicographically smaller `asset_id`. If fewer than `k` assets exist, return all of them.
- Calls to `add` and `top_k` are interleaved arbitrarily.

**Constraints (assumed):**
- `1 <= N <= 10^4`, `1 <= k <= 100`
- Up to `10^5` distinct assets, up to `10^7` observations
- `add` must be much cheaper than recomputing all averages.

---

## Example

```
N = 2
add("AAPL", 10)   # AAPL window [10]      avg 10
add("MSFT", 30)   # MSFT window [30]      avg 30
add("AAPL", 50)   # AAPL window [10, 50]  avg 30
top_k(2) -> ["AAPL", "MSFT"]   # tie at 30, broken by name

add("GOOG", 40)   # GOOG avg 40
top_k(2) -> ["GOOG", "AAPL"]

add("AAPL", 70)   # AAPL window [50, 70]  avg 60 (10 slid out)
top_k(2) -> ["AAPL", "GOOG"]
```

---

## Brute Force → Optimal Reasoning

| Approach | add | top_k | Problem |
|---|---|---|---|
| Store all history, recompute every average per query | O(1) | O(total obs) | Grows without bound |
| Per-asset deque + running sum, `heapq.nsmallest` over all assets | O(1) | O(M log K) | Acceptable when queries are rare |
| **Per-asset deque + lazy max-heap** | **O(log M)** | **O(K log M)** amortized | Good when queries are frequent |
| Per-asset deque + ordered set (`SortedList`) | O(log M) | O(K) | Cleanest if a third-party library is allowed |

The window part is the standard trick: on each `add`, add the new return to `sum[asset]` and, if the window is longer than N, subtract the value that falls out.

---

## Solution: Running Sums + Lazy-Deletion Heap (stdlib only)

```python
import heapq
from collections import deque

class TopKAverageReturns:
    def __init__(self, n: int):
        self.n = n
        self.window: dict[str, deque[float]] = {}
        self.total: dict[str, float] = {}
        self.version: dict[str, int] = {}
        self.heap: list[tuple[float, str, int]] = []    # (-avg, asset, version)

    def add(self, asset: str, ret: float) -> None:
        w = self.window.setdefault(asset, deque())
        w.append(ret)
        self.total[asset] = self.total.get(asset, 0.0) + ret
        if len(w) > self.n:                             # slide the window
            self.total[asset] -= w.popleft()
        v = self.version.get(asset, 0) + 1
        self.version[asset] = v                         # older heap entries become stale
        heapq.heappush(self.heap, (-self.total[asset] / len(w), asset, v))
        if len(self.heap) > 4 * len(self.version) + 64:  # bound memory used by stale entries
            self._rebuild()

    def _rebuild(self) -> None:
        self.heap = [(-self.total[a] / len(self.window[a]), a, self.version[a])
                     for a in self.version]
        heapq.heapify(self.heap)

    def top_k(self, k: int) -> list[str]:
        result, keep = [], []
        while self.heap and len(result) < k:
            entry = heapq.heappop(self.heap)
            _, asset, v = entry
            if v != self.version[asset]:                # stale: drop it for good
                continue
            result.append(asset)
            keep.append(entry)
        for entry in keep:                              # put live entries back
            heapq.heappush(self.heap, entry)
        return result
```

The heap orders on `(-avg, asset)`, so ties come out in lexicographic order with no extra code.

### Alternative with an ordered set
```python
# pip install sortedcontainers
from sortedcontainers import SortedList
# on add: ranked.discard((-old_avg, asset)); ranked.add((-new_avg, asset))
# top_k:  [a for _, a in ranked[:k]]      -> O(log M) add, O(k) query
```

---

## Complexity
- **add:** O(log H) heap push, where H ≤ 4M + 64 because of the periodic rebuild. O(1) for the window update.
- **top_k:** O((K + S) log H), where S is the number of stale entries popped. Each pushed entry is popped as stale at most once, so this is amortized.
- **Space:** O(M·N) for the windows, plus O(M) for the heap.

## Production / Follow-up Discussion
- **Float drift:** running sums pick up rounding error over millions of updates. Recompute a window's sum every N updates, store returns in integer bps, or use Kahan summation.
- **Time-based windows** ("last 5 minutes" instead of "last N ticks"): evict from the deque by timestamp. Evicting can change an asset's score without a new tick for that asset, so `top_k` has to re-check expiry, or a timer has to trigger it.
- **Global window** (last N observations across all assets): one global deque. Each eviction updates the asset that owns the evicted tick.
- **Scaling out:** shard by asset id. Each shard keeps its local top-K, and a coordinator merges the shard results with a K-way heap merge.
- **Related:** [Sliding Window Minimum](/worldquant/sliding_window_minimum), [Top-K Portfolio Selection](/worldquant/top_k_portfolio_selection_with_stability_constraint), [Find Median from Data Stream](/worldquant/find_median_from_data_stream).
