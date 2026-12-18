---
layout: simple
title: "Expected Value of Portfolio Return with Discrete Outcomes"
permalink: /worldquant/expected_value_of_portfolio_return
difficulty: Medium
tags: [probability, statistics, array, finance, worldquant]
---

# Calculate Expected Value of Portfolio Return with Discrete Outcomes

## Problem Overview

| Attribute | Value |
|-----------|-------|
| **Difficulty** | Medium |
| **Category** | Array & Math / Probability |
| **Key Technique** | Weighted sums, two-pass variance, input validation |
| **Source** | [Terview: WorldQuant](https://terview.ai/interview-questions-bank/worldquant), Mid-level SWE, Online Assessment |

> Terview gives a short prompt. The function contract, validation rules, examples, and extensions below are a reconstruction that matches it.

### In 60 seconds
- **Formulas:** `E[R] = Σ pᵢ·rᵢ`, `Var[R] = Σ pᵢ·(rᵢ − E[R])²`.
- **What gets graded:** validation (equal lengths, non-negative probabilities that sum to 1 within a tolerance) and a numerically stable variance. Prefer the two-pass form over `E[R²] − E[R]²`.
- **Complexity:** O(n) time, O(1) extra space.

---

## Problem Statement

A portfolio's return over the next period takes one of `n` discrete values. You are given:
- `returns[i]`: the portfolio return in scenario `i` (for example `-0.10` means −10%)
- `probs[i]`: the probability of scenario `i`

**Part 1.** Compute the **expected portfolio return** `E[R]`.

**Part 2.** Extend the function to also return the **variance** `Var[R]`. Standard deviation is optional.

```python
def expected_return_and_variance(returns: list[float], probs: list[float]) -> tuple[float, float]:
    ...
```

**Rules:**
- `len(returns) == len(probs) >= 1`, otherwise raise `ValueError`.
- Every `probs[i] >= 0`, and `Σ probs` must equal `1` within a tolerance (default `1e-9`). Otherwise raise `ValueError`. Do not silently normalize unless the caller asks for it.
- Duplicate return values are allowed. They behave the same as merged scenarios.

**Constraints (assumed):** `1 <= n <= 10^6`, `|returns[i]| <= 10`.

---

## Examples

### Example 1
```
returns = [-0.10, 0.05, 0.20]
probs   = [ 0.20, 0.50, 0.30]

E[R]   = 0.2(-0.10) + 0.5(0.05) + 0.3(0.20) = -0.02 + 0.025 + 0.06 = 0.065
Var[R] = 0.2(-0.165)² + 0.5(-0.015)² + 0.3(0.135)²
       = 0.005445 + 0.0001125 + 0.0054675 = 0.011025
Std    = 0.105

Output: (0.065, 0.011025)
```

### Example 2: degenerate distribution
```
returns = [0.03], probs = [1.0]  ->  (0.03, 0.0)
```

### Example 3: invalid input
```
returns = [0.1, 0.2], probs = [0.5, 0.6]  ->  ValueError (probabilities sum to 1.1)
```

---

## Solution

```python
import math

def expected_return_and_variance(returns: list[float], probs: list[float],
                                 tol: float = 1e-9) -> tuple[float, float]:
    if not returns or len(returns) != len(probs):
        raise ValueError("returns and probs must be non-empty and of equal length")
    if any(p < 0 for p in probs):
        raise ValueError("probabilities must be non-negative")
    if abs(math.fsum(probs) - 1.0) > tol:
        raise ValueError("probabilities must sum to 1")

    mean = math.fsum(p * r for r, p in zip(returns, probs))
    # Two-pass variance: avoids the catastrophic cancellation of E[R^2] - E[R]^2
    var = math.fsum(p * (r - mean) ** 2 for r, p in zip(returns, probs))
    return mean, var
```

### Vectorized (NumPy) version
```python
import numpy as np

def expected_return_and_variance_np(returns, probs):
    r, p = np.asarray(returns, float), np.asarray(probs, float)
    if r.shape != p.shape or r.size == 0 or (p < 0).any() or not np.isclose(p.sum(), 1.0):
        raise ValueError("invalid distribution")
    mean = p @ r
    return mean, p @ (r - mean) ** 2
```

---

## Why the Two-Pass Variance?
`E[R²] − E[R]²` subtracts two nearly equal numbers when the mean is large compared with the spread. Daily returns are a good example: mean ≈ 0.0005, std ≈ 0.01, so in prices the two terms are close. The subtraction can lose most of the significant digits, or even produce a small negative variance. Subtracting the mean first and then squaring avoids this. `math.fsum` also limits rounding error when you add up many terms.

---

## Complexity
O(n) time (two passes), O(1) extra space.

## Extensions Interviewers Ask
- **Multi-asset portfolio:** with weights `w` and scenario matrix `R` (scenario × asset), the portfolio return per scenario is `R @ w`. Then apply the same function, or use `E = w·μ` and `Var = wᵀΣw`.
- **Downside metrics** from the same distribution: probability of loss `Σ_{rᵢ<0} pᵢ`, semi-variance `Σ_{rᵢ<E} pᵢ(rᵢ−E)²`, VaR (quantile of the sorted outcomes), and CVaR (average loss beyond VaR). See the [Terview question bank](/worldquant/terview_question_bank#domain-design-a-metric-combining-expected-return-and-downside-risk) for the related metric-design question.
- **Compounding:** the expected multi-period growth rate is `E[log(1+R)]`, not `log(1+E[R])` (Jensen's inequality, and the reason the Kelly criterion uses logs).
- **Streaming scenarios:** use Welford-style weighted updates of the mean and the M2 accumulator. See [Online EWMA Mean and Variance](/worldquant/online_ewma_mean_and_variance).
