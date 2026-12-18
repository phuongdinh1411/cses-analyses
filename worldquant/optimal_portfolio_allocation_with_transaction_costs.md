---
layout: simple
title: "Optimal Portfolio Allocation with Transaction Costs"
permalink: /worldquant/optimal_portfolio_allocation_with_transaction_costs
difficulty: Hard
tags: [dynamic-programming, finance, optimization, array, worldquant]
---

# Optimal Portfolio Allocation with Transaction Costs

## Problem Overview

| Attribute | Value |
|-----------|-------|
| **Difficulty** | Hard |
| **Category** | Dynamic Programming / Finance |
| **Key Technique** | DP over (day, asset held), similar to a Viterbi path |
| **Source** | [Terview: WorldQuant](https://terview.ai/interview-questions-bank/worldquant), Mid-level SWE, Onsite |

> Terview gives a two-sentence prompt. The input format, constraints, examples, and follow-ups below are a reconstruction that matches it.

### In 60 seconds
- **Pattern:** State-machine DP. The state is which asset you hold today.
- **Key insight:** `best[d][b] = returns[d][b] + max_a(best[d-1][a] - cost[a][b])`. The best path into today's asset only depends on yesterday's best values, so you can drop older days.
- **Complexity:** O(D·A²) time with a general cost matrix, O(D·A) with a uniform switching cost. O(A) space for the value, O(D·A) if you also return the path.
- **Trap:** A greedy rule ("hold the best asset each day") fails because the switching cost can exceed the daily gain.

---

## Problem Statement

You manage capital that must be fully invested in **exactly one of `A` assets** on each of `D` consecutive days.

- `returns[d][a]` is the expected return of asset `a` on day `d`. Returns are additive: the total is the sum of the daily returns, as with log-returns or returns quoted in basis points.
- `cost[a][b]` is the transaction cost you pay when you hold asset `a` on day `d-1` and asset `b` on day `d`. `cost[a][a] = 0`, and the matrix need not be symmetric.
- On day `0` you can pick any asset at no cost.

Choose one asset per day to **maximize the cumulative net return**:

```
total = Σ_d returns[d][pick[d]]  -  Σ_{d≥1} cost[pick[d-1]][pick[d]]
```

Return the maximum total. For the follow-up, also return the sequence of assets that achieves it.

**Input:**
- `returns`: `D x A` matrix of numbers
- `cost`: `A x A` matrix of non-negative numbers

**Output:** the maximum cumulative net return (and optionally `pick`, a list of `D` asset indices)

**Constraints (assumed):**
- `1 <= D <= 10^5`, `1 <= A <= 100`, `D · A² <= 10^8`
- `-10^4 <= returns[d][a] <= 10^4` (basis points), `0 <= cost[a][b] <= 10^4`

---

## Examples

### Example 1
```
returns (bps) = [[50, 20],     # day 0: asset0 = +50, asset1 = +20
                 [10, 60],     # day 1
                 [40, 30]]     # day 2
cost          = [[ 0, 30],
                 [30,  0]]

Output: 110, pick = [0, 1, 1]
Explanation: 50 (hold 0) - 30 (switch 0->1) + 60 + 30 = 110.
  Never switching:            0,0,0 -> 100     1,1,1 -> 110 (tie)
  Chasing the best each day:  0,1,0 -> 50-30+60-30+40 = 90
```

### Example 2: the switching cost makes switching never worth it
```
returns = [[10, 0], [0, 15], [10, 0]], cost = [[0, 100], [100, 0]]
Output: 20  (hold asset 0 every day)
```

---

## Brute Force → Optimal Reasoning

**Brute force:** enumerate all `A^D` asset sequences. That is exponential.

**Greedy fails:** taking `argmax_a returns[d][a]` each day ignores the cost of switching (Example 1 gives 90 instead of 110).

**Optimal substructure:** Once you know you hold asset `b` on day `d`, the best total up to day `d` only depends on what you held on day `d-1`. Define

```
best[0][a] = returns[0][a]
best[d][b] = returns[d][b] + max_a ( best[d-1][a] - cost[a][b] )
answer     = max_b best[D-1][b]
```

This is a longest path in a layered DAG, the same structure as the Viterbi algorithm.

---

## Optimal Solution: O(D·A²) DP with Path Reconstruction

```python
def max_cumulative_return(returns: list[list[float]],
                          cost: list[list[float]]) -> tuple[float, list[int]]:
    D, A = len(returns), len(returns[0])
    best = list(returns[0])                # best[a] = best total ending on day d holding a
    parents: list[list[int]] = []          # parents[d-1][b] = asset held on day d-1

    for d in range(1, D):
        new_best, parent = [0.0] * A, [0] * A
        for b in range(A):
            a_star = max(range(A), key=lambda a: best[a] - cost[a][b])
            new_best[b] = best[a_star] - cost[a_star][b] + returns[d][b]
            parent[b] = a_star
        best = new_best
        parents.append(parent)

    last = max(range(A), key=lambda a: best[a])
    path = [last]
    for parent in reversed(parents):       # walk back from the last day
        path.append(parent[path[-1]])
    return best[last], path[::-1]
```

## Speed-up: Uniform Switching Cost `c` → O(D·A)

If every switch costs the same `c`, then `max_a(best[a] - cost[a][b]) = max(best[b], max_all - c)`, so each day only needs the previous day's maximum.

```python
def max_cumulative_return_uniform(returns: list[list[float]], c: float) -> float:
    best = list(returns[0])
    for row in returns[1:]:
        top = max(best)
        best = [max(best[b], top - c) + row[b] for b in range(len(row))]
    return max(best)
```

---

## Dry Run: Example 1

| Day | best[asset0] | best[asset1] |
|---|---|---|
| 0 | 50 | 20 |
| 1 | max(50, 20-30) + 10 = **60** | max(50-30, 20) + 60 = **80** (from 0) |
| 2 | max(60, 80-30) + 40 = **100** | max(60-30, 80) + 30 = **110** (from 1) |

Answer = 110. Walking back gives the path `1 ← 1 ← 0`, so `pick = [0, 1, 1]`.

---

## Complexity

| Variant | Time | Space |
|---|---|---|
| General cost matrix | O(D·A²) | O(A), or O(D·A) with the path |
| Uniform cost `c` | O(D·A) | O(A) |
| Brute force | O(A^D) | O(D) |

## Edge Cases
- `D == 1`: the answer is `max(returns[0])`.
- `A == 1`: no switching is possible, so the answer is the column sum.
- All returns negative: you must still be invested, so the DP picks the least-bad path. A cash asset with return `0` can be added as one more column.
- Multiplicative returns `(1 + r)`: convert to `log(1 + r)` and proportional costs to `log(1 - cost)`, and the problem becomes additive again.

## Follow-ups Interviewers Ask
- **Fractional allocation across assets** turns this into a convex optimization problem (mean-variance with L1 turnover penalty), which is no longer a DP.
- **Limit of at most K switches:** add a dimension, `best[d][b][k]`, for O(D·A²·K).
- **Streaming days:** the DP is online. Each new day updates `best` in O(A²).
- **Ties:** state whether the earliest asset index or the fewest switches wins.
