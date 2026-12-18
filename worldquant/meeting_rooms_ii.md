---
layout: simple
title: "Meeting Rooms II"
permalink: /worldquant/meeting_rooms_ii
difficulty: Medium
tags: [intervals, greedy, heap, sweep-line, worldquant]
---

# Meeting Rooms II

## Problem Overview

| Attribute | Value |
|-----------|-------|
| **Difficulty** | Medium |
| **Category** | Intervals / Greedy |
| **Key Technique** | Sort by start + min-heap of end times (or two-array sweep) |
| **Source** | [Terview: WorldQuant](https://terview.ai/interview-questions-bank/worldquant), reported in 100% of WorldQuant interviews · [LeetCode 253](https://leetcode.com/problems/meeting-rooms-ii/) |

### In 60 seconds
- **Pattern:** Sweep line over interval endpoints.
- **Key insight:** The answer is the largest number of meetings running at the same moment. Process meetings by start time and keep the end times of the rooms in use in a min-heap. If the earliest-ending room is free by the time the next meeting starts, reuse it.
- **Complexity:** O(n log n) time, O(n) space.
- **Trap:** `[1, 5]` and `[5, 10]` can share a room, because intervals are half-open. Use `<=` when you compare.

---

## Problem Statement

You are given an array of meeting time intervals `intervals`, where `intervals[i] = [start_i, end_i]`. A meeting occupies its room during the half-open interval `[start_i, end_i)`, so a meeting that ends at time `t` frees its room for a meeting that starts at `t`.

Return the **minimum number of conference rooms** needed to hold all the meetings.

**Input:** `intervals`, a list of `[start, end]` pairs (not necessarily sorted)

**Output:** an integer, the minimum number of rooms

**Constraints:**
- `1 <= intervals.length <= 10^4`
- `0 <= start_i < end_i <= 10^6`

---

## Examples

### Example 1
```
Input:  intervals = [[0,30],[5,10],[15,20]]
Output: 2
Explanation: [0,30] overlaps both others; [5,10] and [15,20] can share the second room.
```

### Example 2
```
Input:  intervals = [[7,10],[2,4]]
Output: 1
```

### Example 3
```
Input:  intervals = [[1,5],[5,10]]
Output: 1   (back-to-back meetings reuse the room)
```

---

## Brute Force → Optimal Reasoning

**Brute force:** For every time point between the minimum start and the maximum end, count the meetings that cover it. That costs O(n · T), or O(n²) if you only check start points. It is too slow when coordinates go up to 10^6.

**Insight:** The room count only changes at start and end points. Sort by start time. When a meeting begins, the room that frees up first is the only one worth reusing, and a min-heap of end times gives you that room in O(log n).

---

## Approach 1: Min-Heap of End Times — O(n log n)

```python
import heapq

def min_meeting_rooms(intervals: list[list[int]]) -> int:
    if not intervals:
        return 0
    intervals = sorted(intervals)          # by start time
    ends: list[int] = []                   # end times of rooms in use
    for start, end in intervals:
        if ends and ends[0] <= start:      # earliest room is free -> reuse it
            heapq.heapreplace(ends, end)
        else:                              # every room is busy -> open a new one
            heapq.heappush(ends, end)
    return len(ends)
```

## Approach 2: Two Sorted Arrays (Sweep) — O(n log n)

Starts and ends don't need to stay paired. You only need to know how many meetings have started and how many have ended by each moment.

```python
def min_meeting_rooms_sweep(intervals: list[list[int]]) -> int:
    starts = sorted(s for s, _ in intervals)
    ends = sorted(e for _, e in intervals)
    rooms = best = j = 0
    for s in starts:
        while j < len(ends) and ends[j] <= s:   # release rooms that are already free
            j += 1
            rooms -= 1
        rooms += 1
        best = max(best, rooms)
    return best
```

---

## Dry Run: Example 1

Sorted: `[0,30], [5,10], [15,20]`

| Meeting | Heap before | Action | Heap after |
|---|---|---|---|
| [0,30] | [] | new room | [30] |
| [5,10] | [30] | 30 > 5, new room | [10, 30] |
| [15,20] | [10, 30] | 10 ≤ 15, reuse | [20, 30] |

Answer = heap size = **2**.

---

## Complexity

| Approach | Time | Space |
|---|---|---|
| Min-heap | O(n log n) | O(n) |
| Two-array sweep | O(n log n) | O(n) |

## Edge Cases
- A single meeting needs 1 room.
- Touching intervals (`end == start`) share a room.
- When every meeting is identical, the answer is `n`.

## Follow-ups Interviewers Ask
- **Return the room assignment**, not just the count: keep `(end, room_id)` in the heap.
- **Meeting Rooms III (LC 2402):** with a fixed number of rooms, delayed meetings wait for the lowest-numbered free room. Use two heaps.
- **Quant framing:** what is the peak number of concurrent open orders or positions? It is the same sweep.
