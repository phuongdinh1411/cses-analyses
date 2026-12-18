---
layout: simple
title: "WorldQuant Question Bank (Terview)"
permalink: /worldquant/terview_question_bank
tags: [worldquant, interview-questions, question-bank]
---

# WorldQuant Interview Question Bank (Terview)

> **Source:** [terview.ai/interview-questions-bank/worldquant](https://terview.ai/interview-questions-bank/worldquant), 12 questions: Coding 75%, Behavioral 8%, Domain 8%, System Design 8%. Half are Medium and half are Hard.
> Terview only publishes a one- or two-sentence summary per question. Every page linked below rebuilds the **full problem statement** (I/O contract, constraints, examples, edge cases) and adds a verified Python solution. For the four LeetCode problems the statement follows the original. For the WorldQuant-specific ones, the reconstructed details are marked as such on each page.

## In 60 seconds
- **Most reported:** Meeting Rooms II (100%), then Find Median from Data Stream, Minimum Visited Cells in a Grid, and Regex Matching (87.5% each).
- **Main topics:** DP (regex, portfolio switching), heaps and streams (median, top-K), grid BFS, and quant-flavoured math (probability, expected value, rolling correlation).
- **OA style:** finance-flavoured implementation tasks where input validation and numerical stability are graded along with the algorithm.

---

## Coding Questions (9)

| # | Question | Topic | Difficulty | Level / Round | Frequency | Page |
|---|---|---|---|---|---|---|
| 1 | Meeting Rooms II | Greedy / Intervals | Medium | — | **100%** | [Solution](/worldquant/meeting_rooms_ii) · [LC 253](https://leetcode.com/problems/meeting-rooms-ii/) |
| 2 | Find Median from Data Stream | Data Stream / Heap | Hard | — | 87.5% | [Solution](/worldquant/find_median_from_data_stream) · [LC 295](https://leetcode.com/problems/find-median-from-data-stream/) |
| 3 | Minimum Number of Visited Cells in a Grid | Grid Traversal / BFS | Hard | — | 87.5% | [Solution](/worldquant/minimum_number_of_visited_cells_in_a_grid) · [LC 2617](https://leetcode.com/problems/minimum-number-of-visited-cells-in-a-grid/) |
| 4 | Regular Expression Matching | Dynamic Programming | Hard | — | 87.5% | [Solution](/worldquant/regular_expression_matching) · [LC 10](https://leetcode.com/problems/regular-expression-matching/) |
| 5 | Optimal Portfolio Allocation with Transaction Costs | Dynamic Programming | Hard | Mid SWE · Onsite | — | [Solution](/worldquant/optimal_portfolio_allocation_with_transaction_costs) |
| 6 | Calculate Conditional Probability of Market Events | Probability | Medium | New Grad QR Intern · Phone | — | [Solution](/worldquant/conditional_probability_of_market_events) |
| 7 | Real-time Top-K Asset Returns Stream | Heap / Sliding Window | Medium | Mid SWE · OA | — | [Solution](/worldquant/realtime_top_k_asset_returns_stream) |
| 8 | Calculate Expected Value of Portfolio Return with Discrete Outcomes | Array & Math | Medium | Mid SWE · OA | — | [Solution](/worldquant/expected_value_of_portfolio_return) |
| 9 | Code Review: Fix a Buggy Rolling Correlation Function | AI-Assisted Coding | Medium | Mid SWE · OA | — | [Solution](/worldquant/code_review_rolling_correlation) |

### Reconstructed Problem Statements (summary)

1. **Meeting Rooms II:** Given `intervals[i] = [start, end)`, return the minimum number of rooms so that no two overlapping meetings share a room. `n ≤ 10^4`, `0 ≤ start < end ≤ 10^6`. `[[0,30],[5,10],[15,20]] → 2`.
2. **Find Median from Data Stream:** Implement `MedianFinder` with `addNum(int)` in O(log n) and `findMedian()` in O(1). For an even count, return the mean of the two middle values. Follow-ups: values in `[0,100]`, and 99% of values in `[0,100]`.
3. **Minimum Visited Cells in a Grid:** Start at `(0,0)` of an `m×n` grid. From `(i,j)` you may jump right to `(i,k)` for `j < k ≤ j+grid[i][j]`, or down to `(k,j)` for `i < k ≤ i+grid[i][j]`. Return the minimum number of cells visited, including start and end, to reach `(m-1,n-1)`, or `-1`. `m·n ≤ 10^5`.
4. **Regular Expression Matching:** Full-string match of `s` against `p`, where `.` matches any one character and `x*` matches zero or more `x`. `|s|, |p| ≤ 20`.
5. **Optimal Portfolio Allocation with Transaction Costs:** `returns[d][a]` (D days × A assets) and switching costs `cost[a][b]`. Hold exactly one asset per day, and pay `cost[a][b]` when you switch from `a` to `b` between consecutive days. Maximize the total net return and return the path. DP in O(D·A²), or O(D·A) with a uniform cost.
6. **Conditional Probability of Market Events:** Given `P(A)` and `P(B)`, (1) compute `P(A|B)` assuming independence, which equals `P(A)`. (2) Given `P(B|A)` with `P(B)` held fixed, compute `P(A|B) = P(B|A)P(A)/P(B)`. Reject inconsistent inputs (`P(A∩B) > P(B)`, or an implied `P(B|¬A) ∉ [0,1]`).
7. **Real-time Top-K Asset Returns Stream:** `add(asset, ret)` and `top_k(k)`. An asset's score is the mean of its last N returns. Ties go to the smaller id. `add` must be sublinear in the number of assets.
8. **Expected Value of Portfolio Return:** Given scenario `returns[i]` with `probs[i]`, validate the distribution, then return `E[R] = Σpᵢrᵢ` and `Var[R] = Σpᵢ(rᵢ−E)²` (two-pass for stability).
9. **Code Review: Rolling Correlation:** Given a buggy rolling Pearson function, find and fix the off-by-one window, the wrong mean denominator, the ddof mismatch, the missing zero-variance guard, and the misaligned output. Output must have length `n` with a NaN prefix. Bonus: an O(n) running-sums version.

---

## Non-Coding Questions (3)

### Domain: Design a metric combining expected return and downside risk
*Hard · Senior · Quantitative Researcher · Onsite*

**Full prompt:** Design a single metric that scores a portfolio on both its expected return and its downside risk, for example the probability of losing more than a threshold. Define it mathematically, justify each choice, and explain how you would use it as the objective (or a constraint) in portfolio optimization.

**Answer outline:**
- **Candidates:** Sortino ratio `(E[R] − τ) / sqrt(E[min(R−τ,0)²])`; mean–CVaR `E[R] − λ·CVaR_α(R)`; Omega ratio `E[(R−τ)⁺] / E[(τ−R)⁺]`; a chance-constrained form `max E[R] s.t. P(R < −L) ≤ ε`.
- **Pick and justify:** `U(w) = E[R_w] − λ·CVaR_α(R_w)`. CVaR is coherent (sub-additive, so diversification never looks worse), it captures tail severity and not just the probability of a tail event, and over scenarios it is convex in `w`. The Rockafellar–Uryasev reformulation makes it a linear program.
- **Why not plain VaR or probability of loss:** neither is convex and neither is sub-additive, they ignore how big the loss is beyond the threshold, and the optimization over them is combinatorial.
- **Practice:** estimate on out-of-sample scenarios (historical, bootstrap, or a stressed set), choose λ and α from risk appetite, add turnover and leverage constraints, and check how stable the estimate is. Tail estimates are noisy, so use enough scenarios or EVT.
- Related coding: [Expected Value of Portfolio Return](/worldquant/expected_value_of_portfolio_return).

### System Design: Scalable backtesting system on large historical data
*Hard · Senior · ML Engineer · Onsite*

**Full prompt:** Design an architecture that backtests many trading strategies over years of tick-level historical market data. It must support parallel execution and incremental updates as new data arrives, and it must report performance metrics. Describe the components, data flow, storage, and how you handle data volume and latency.

**Answer outline:**
- **Data layer:** raw ticks in object storage as columnar Parquet, partitioned by `date/symbol`. Keep point-in-time, survivorship-free reference data (corporate actions, delistings) as a versioned "as-of" store. Pre-aggregate bars and features once and cache them.
- **Execution:** a job scheduler splits the work into (strategy × date range × symbol universe) shards and sends them to a worker pool (Ray, Spark, or Kubernetes jobs). An event-driven engine replays ticks in timestamp order and models fills, slippage, latency, and fees. Vectorized fast paths handle bar-level strategies.
- **Incremental updates:** strategies keep checkpointed state. When a new day lands, only that day's shard runs, starting from the previous checkpoint. Content-hash `(code version, params, data version)` so that unchanged results come from cache.
- **Results:** PnL, positions, and trades go to a columnar results store. A metrics service computes Sharpe, drawdown, turnover, IC, and capacity, with a dashboard and side-by-side comparison of runs.
- **Correctness:** prevent look-ahead bias (as-of joins, no future corporate actions), keep runs reproducible with pinned data and code versions, and support walk-forward or out-of-sample splits.
- See also: [Data Pipeline design](/system_design/design-data-pipeline), [Rolling IC at Scale](/worldquant/rolling_information_coefficient_at_scale).

### Behavioral: A time you identified a subtle data bias affecting a model's outcome
*Medium · Mid · Quantitative Research Consultant · Onsite*

**Full prompt:** Describe a situation where you found that hidden bias in the data was making a quantitative model's results misleading or suboptimal. Explain how you detected it, how you communicated the issue, and how you fixed it.

**Answer outline (STAR):**
- **Situation and Task:** a model or backtest whose results looked too good, or which degraded in live trading.
- **Action, detection:** a sanity check such as comparing in-sample and out-of-sample results, finding a feature that is suspiciously predictive, or noticing performance concentrated in delisted names. The root cause is something like survivorship bias, look-ahead bias (restated fundamentals, a timestamp misaligned by one bar), or selection bias in the training universe.
- **Action, communication:** quantify the impact (for example, Sharpe 2.1 drops to 0.9 after the fix), show a minimal reproducible example, and explain it to stakeholders without blame.
- **Action, fix:** point-in-time data, as-of joins, and automated leakage tests in CI.
- **Result:** a corrected model, a prevented loss or bad deployment, and a process change that catches the same bias next time.

---

## How This Fits the Prep Plan
- Weekly schedule: [WorldQuant Study Plan](/worldquant/worldquant_study_plan)
- Interview process and question collection: [WorldQuant Senior SWE Prep](/worldquant/worldquant_senior_swe_prep)
- Related existing pages: [Rolling Correlation With Missing Values](/worldquant/rolling_correlation_with_missing_values), [Online EWMA](/worldquant/online_ewma_mean_and_variance), [Top-K Portfolio Selection](/worldquant/top_k_portfolio_selection_with_stability_constraint)
