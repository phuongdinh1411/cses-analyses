---
layout: simple
title: "Minimum Number of Visited Cells in a Grid"
permalink: /worldquant/minimum_number_of_visited_cells_in_a_grid
difficulty: Hard
tags: [grid, bfs, union-find, shortest-path, worldquant]
---

# Minimum Number of Visited Cells in a Grid

## Problem Overview

| Attribute | Value |
|-----------|-------|
| **Difficulty** | Hard |
| **Category** | Grid Traversal / BFS |
| **Key Technique** | BFS plus "next unvisited cell" pointers per row and per column (union-find) |
| **Source** | [Terview: WorldQuant](https://terview.ai/interview-questions-bank/worldquant), reported in 87.5% of WorldQuant interviews · [LeetCode 2617](https://leetcode.com/problems/minimum-number-of-visited-cells-in-a-grid/) |

> The Terview summary only says "reach a target cell with movement constraints". The problem it refers to is LeetCode 2617, reconstructed in full below.

### In 60 seconds
- **Pattern:** Unweighted shortest path, so BFS.
- **Key insight:** Each cell has up to `m + n` outgoing edges, which makes the plain BFS O(mn·(m+n)). The first BFS visit to a cell is already its shortest distance. After that, no later jump needs to scan it again. Keep, for every row and every column, a union-find "next unvisited index" pointer so each scan skips visited cells. Every cell is then removed once from its row and once from its column.
- **Complexity:** O(mn · α(mn)) time, O(mn) space.
- **Trap:** The count includes the start cell, so a 1×1 grid returns `1`.

---

## Problem Statement

You are given a **0-indexed** `m x n` integer matrix `grid`. You start at the top-left cell `(0, 0)`.

From cell `(i, j)` you can make one move:
- **Rightward** to any cell `(i, k)` with `j < k <= grid[i][j] + j`, or
- **Downward** to any cell `(k, j)` with `i < k <= grid[i][j] + i`.

Return the **minimum number of cells you need to visit** to reach the bottom-right cell `(m - 1, n - 1)`, counting both the start and the end cell. If no valid path exists, return `-1`.

**Constraints:**
- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 10^5`
- `1 <= m * n <= 10^5`
- `0 <= grid[i][j] < m * n`
- `grid[m - 1][n - 1] == 0`

---

## Examples

### Example 1
```
Input:  grid = [[3,4,2,1],
                [4,2,3,1],
                [2,1,0,0],
                [2,4,0,0]]
Output: 4
Explanation: One optimal path visits 4 cells:
             (0,0) -right 1-> (0,1) -down 3-> (3,1) -right 2-> (3,3)
```

### Example 2
```
Input:  grid = [[3,4,2,1],
                [4,2,1,1],
                [2,1,1,0],
                [3,4,1,0]]
Output: 3
Explanation: (0,0) -down 3-> (3,0) -right 3-> (3,3)
```

### Example 3
```
Input:  grid = [[2,1,0],
                [1,0,0]]
Output: -1
Explanation: Every reachable cell eventually hits a 0 before (1,2).
```

---

## Brute Force → Optimal Reasoning

**Plain BFS:** From each popped cell, scan up to `grid[i][j]` cells to the right and below. Each scan touches cells that were already visited, so it can cost O(m + n) per cell. A grid of large values gives O(mn·(m+n)), about 10^5 · 10^5 in the worst case (one long row). That is too slow.

**Observation:** BFS visits cells in non-decreasing distance order. When some cell first reaches `(i, k)`, that distance is final. A visited cell never needs to be looked at again by any row or column scan. What you need is a structure per row (and per column) that answers "what is the next unvisited index ≥ x?" and supports "delete index x". A union-find over the indices, where each deleted index points to `x + 1`, does both in near-O(1) amortized time. A `SortedList` would also work, at O(log) per operation.

**Why the first BFS pop is optimal:** BFS processes level `d` before level `d + 1`. The first time a cell gets enqueued is therefore at the smallest possible level, and deleting it from both row and column structures loses no shorter path.

---

## Optimal Solution: BFS + Union-Find "Next Pointer"

```python
from collections import deque

def minimum_visited_cells(grid: list[list[int]]) -> int:
    m, n = len(grid), len(grid[0])
    if m == 1 and n == 1:
        return 1

    # row_next[i][j] -> smallest unvisited column >= j in row i (n means none)
    # col_next[j][i] -> smallest unvisited row    >= i in column j (m means none)
    row_next = [list(range(n + 1)) for _ in range(m)]
    col_next = [list(range(m + 1)) for _ in range(n)]

    def find(parent: list[int], x: int) -> int:
        root = x
        while parent[root] != root:
            root = parent[root]
        while parent[x] != root:            # path compression
            parent[x], x = root, parent[x]
        return root

    def mark_visited(i: int, j: int) -> None:
        row_next[i][j] = j + 1               # delete column j from row i
        col_next[j][i] = i + 1               # delete row i from column j

    queue = deque([(0, 0)])
    mark_visited(0, 0)
    dist = 1
    while queue:
        dist += 1                            # cells enqueued now are reached in `dist` cells
        for _ in range(len(queue)):
            i, j = queue.popleft()
            reach = grid[i][j]

            k = find(row_next[i], j + 1)     # rightward jumps
            while k <= min(j + reach, n - 1):
                if i == m - 1 and k == n - 1:
                    return dist
                mark_visited(i, k)
                queue.append((i, k))
                k = find(row_next[i], k + 1)

            k = find(col_next[j], i + 1)     # downward jumps
            while k <= min(i + reach, m - 1):
                if k == m - 1 and j == n - 1:
                    return dist
                mark_visited(k, j)
                queue.append((k, j))
                k = find(col_next[j], k + 1)
    return -1
```

### Alternative: DP with monotonic heaps (also O(mn log(mn)))
Process cells in row-major order. Keep one min-heap per row and one per column, holding `(dist, reach_limit)`. Before reading the top of a heap, pop the entries whose `reach_limit` is below the current index. Then `dist[i][j] = 1 + min(top of row heap i, top of column heap j)`.

---

## Complexity
- **Time:** O(mn · α(mn)). Each cell is deleted once per structure and each `find` is amortized near-constant.
- **Space:** O(mn) for the pointer arrays and the queue.

## Edge Cases
- `1x1` grid → `1`.
- `grid[0][0] == 0` with a larger grid → `-1`.
- A single row or single column turns this into Jump Game II (LC 45), and the same code handles it.

## Related
- LC 45 Jump Game II (1-D version, greedy BFS)
- LC 1345 Jump Game IV (BFS where you delete the edge bucket after use, the same "visit once" trick)
- [Longest Consecutive-Increasing Path in a Grid](/worldquant/longest_consecutive_increasing_path_in_a_grid)
