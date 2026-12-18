---
layout: simple
title: "Find Median from Data Stream"
permalink: /worldquant/find_median_from_data_stream
difficulty: Hard
tags: [heap, data-stream, design, median, worldquant]
---

# Find Median from Data Stream

## Problem Overview

| Attribute | Value |
|-----------|-------|
| **Difficulty** | Hard |
| **Category** | Data Stream / Heap / Design |
| **Key Technique** | Two heaps: a max-heap for the lower half and a min-heap for the upper half |
| **Source** | [Terview: WorldQuant](https://terview.ai/interview-questions-bank/worldquant), reported in 87.5% of WorldQuant interviews · [LeetCode 295](https://leetcode.com/problems/find-median-from-data-stream/) |

### In 60 seconds
- **Pattern:** Two balanced heaps.
- **Key insight:** The median only depends on the largest element of the lower half and the smallest element of the upper half. Keep `lo` as a max-heap and `hi` as a min-heap with `len(lo) == len(hi)` or `len(lo) == len(hi) + 1`.
- **Complexity:** `addNum` O(log n), `findMedian` O(1).
- **Trap:** Python's `heapq` only provides a min-heap. Store negated values in `lo`.

---

## Problem Statement

The **median** is the middle value of an ordered integer list. If the list has an even number of elements, there is no single middle value, and the median is the mean of the two middle values.

- For `[2, 3, 4]`, the median is `3`.
- For `[2, 3]`, the median is `(2 + 3) / 2 = 2.5`.

Implement the `MedianFinder` class:

- `MedianFinder()` initializes the object.
- `void addNum(int num)` adds the integer `num` from the data stream.
- `double findMedian()` returns the median of all elements added so far. Answers within `10^-5` of the actual value are accepted.

**Constraints:**
- `-10^5 <= num <= 10^5`
- At least one element has been added before `findMedian` is called.
- At most `5 * 10^4` calls in total to `addNum` and `findMedian`.

---

## Example

```
Input:
["MedianFinder", "addNum", "addNum", "findMedian", "addNum", "findMedian"]
[[], [1], [2], [], [3], []]

Output:
[null, null, null, 1.5, null, 2.0]

Explanation:
addNum(1)    -> arr = [1]
addNum(2)    -> arr = [1, 2]
findMedian() -> (1 + 2) / 2 = 1.5
addNum(3)    -> arr = [1, 2, 3]
findMedian() -> 2.0
```

---

## Brute Force → Optimal Reasoning

| Approach | addNum | findMedian | Note |
|---|---|---|---|
| Append, then sort on each query | O(1) | O(n log n) | Too slow with many queries |
| Keep a sorted list (`bisect.insort`) | O(n) because of shifting | O(1) | Acceptable for 5·10⁴ calls but O(n²) overall |
| **Two heaps** | **O(log n)** | **O(1)** | Optimal |

---

## Optimal Solution: Two Heaps

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.lo: list[int] = []   # max-heap (values negated): lower half
        self.hi: list[int] = []   # min-heap: upper half

    def addNum(self, num: int) -> None:
        # 1. Push into lo, then move lo's max to hi. This keeps every lo value <= every hi value.
        heapq.heappush(self.lo, -num)
        heapq.heappush(self.hi, -heapq.heappop(self.lo))
        # 2. Rebalance so lo has the same size as hi, or one more element.
        if len(self.hi) > len(self.lo):
            heapq.heappush(self.lo, -heapq.heappop(self.hi))

    def findMedian(self) -> float:
        if len(self.lo) > len(self.hi):
            return float(-self.lo[0])
        return (-self.lo[0] + self.hi[0]) / 2.0
```

### Dry Run

| Op | lo (max-heap) | hi (min-heap) | Median |
|---|---|---|---|
| add 1 | [1] | [] | |
| add 2 | [1] | [2] | |
| find | | | (1+2)/2 = 1.5 |
| add 3 | [2, 1] | [3] | |
| find | | | 2.0 |

---

## Complexity
- `addNum`: O(log n), with at most three heap operations.
- `findMedian`: O(1).
- Space: O(n).

## Follow-ups (from LeetCode, often asked)
1. **All numbers are in `[0, 100]`:** keep a count array of size 101 and a total. To find the median, walk the counts: O(101), effectively O(1).
2. **99% of numbers are in `[0, 100]`:** keep the count array plus two overflow counters (or small heaps) for values below 0 and above 100. The median almost always falls inside the count array.
3. **Sliding-window median (LC 480):** you also have to remove elements. Use two heaps with lazy deletion, or an order-statistics tree. See [Rolling Rank in a Sliding Window](/worldquant/rolling_rank_in_a_sliding_window).
4. **Quant framing:** a running median of trade sizes or spreads is a robust, outlier-resistant level estimate for a tick stream.
