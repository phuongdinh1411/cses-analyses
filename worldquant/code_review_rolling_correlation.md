---
layout: simple
title: "Code Review: Fix a Buggy Rolling Correlation Function"
permalink: /worldquant/code_review_rolling_correlation
difficulty: Medium
tags: [code-review, debugging, statistics, rolling-window, ai-assisted-coding, worldquant]
---

# Code Review: Fix a Buggy Function Computing Rolling Correlation of Two Asset Return Series

## Problem Overview

| Attribute | Value |
|-----------|-------|
| **Difficulty** | Medium |
| **Category** | AI-Assisted Coding / Code Review |
| **Key Technique** | Spot statistical bugs (centering, ddof, window bounds), handle zero variance, align the output |
| **Source** | [Terview: WorldQuant](https://terview.ai/interview-questions-bank/worldquant), Mid-level SWE, Online Assessment |

> Terview describes the task but does not include the buggy code. The function below is a reconstruction containing the bugs this kind of exercise usually plants, together with the review you would be expected to write.

### In 60 seconds
- **Format:** you get a function (possibly AI-generated) that "mostly works". Find every bug, explain its effect, and ship a corrected, tested version.
- **The bugs to look for:** a window loop that is off by one, the mean divided by the wrong length, sample covariance mixed with population std, division by zero on flat windows, output that is not aligned to the input, and no input validation.
- **Correct result:** Pearson `r = Σ(x−x̄)(y−ȳ) / sqrt(Σ(x−x̄)² · Σ(y−ȳ)²)` per window. The normalization factors cancel out, which removes the ddof question entirely.

---

## Problem Statement

You are given a Python function that is supposed to compute the **rolling Pearson correlation** between two asset return series over a fixed window. Identify the bugs and correct them so the results are accurate.

**Contract of the corrected function:**
- **Input:** two equal-length float arrays `x`, `y` (length `n`) and an integer `window` with `2 <= window <= n`.
- **Output:** a float array of length `n`. `out[t]` is the correlation of `x[t-window+1 : t+1]` and `y[t-window+1 : t+1]`. The first `window - 1` entries are `NaN`, which matches `pandas.Series.rolling(window).corr(...)`.
- If either series has zero variance inside a window, that entry is `NaN`, not an exception and not `inf`.
- Raise `ValueError` on mismatched lengths or an invalid window.

### The Buggy Code

```python
import numpy as np

def rolling_corr(x, y, window):
    n = len(x)
    result = []
    for i in range(n - window):                         # (1)
        xs = x[i:i + window]
        ys = y[i:i + window]
        mx = sum(xs) / len(x)                           # (2)
        my = sum(ys) / len(y)
        cov = sum((xs[j] - mx) * (ys[j] - my)
                  for j in range(window)) / (window - 1)  # (3)
        sx = np.std(xs)                                 # (3)
        sy = np.std(ys)
        result.append(cov / (sx * sy))                  # (4)
    return result                                       # (5)
```

### What it outputs

```
x = [0.01, 0.02, -0.01, 0.03, 0.00]
y = [0.02, 0.03, -0.02, 0.05, 0.01]      window = 3

buggy   -> [1.544, 1.6268]                       # |r| > 1 is impossible; also only 2 values
correct -> [nan, nan, 0.9897, 0.9993, 0.9803]

x = [1, 2, 3, 4], y = [2, 4, 6, 8], window = 2   # perfectly correlated
buggy   -> [6.5, 14.5]
correct -> [nan, 1.0, 1.0, 1.0]
```

Any |r| > 1 is a sign of a normalization bug, and checking for it is a good habit in reviews.

---

## Review: Bug List

| # | Line | Bug | Effect | Fix |
|---|---|---|---|---|
| 1 | `range(n - window)` | Off by one. The last window `[n-window, n)` is skipped. | Missing the most recent value, which is the one a live signal needs | `range(n - window + 1)`, or iterate on the window end `t` |
| 2 | `/ len(x)` | Mean divided by the **series** length, not the window length | The deviations are not centered, so the covariance is wrong | Divide by `window` (or use `np.mean(xs)`) |
| 3 | `/(window-1)` with `np.std` | Sample covariance (ddof=1) divided by population std (ddof=0). `np.std` also recomputes its own mean, which disagrees with the wrong `mx` | Result is scaled by `w/(w-1)`, plus the centering error | Use the ratio of raw sums, where every normalizer cancels |
| 4 | `cov / (sx * sy)` | No check for a flat window (constant price, halted stock, zero-filled gaps) | `ZeroDivisionError`, or `inf`/`nan` with a NumPy warning | Return `NaN` when either sum of squares is ≈ 0 |
| 5 | `return result` | Output length is `n - window` and not aligned to timestamps | Callers zip it against dates and end up shifted by `window-1`, which is a look-ahead or look-behind bug | Return length `n` with a `NaN` prefix |
| 6 | (missing) | No validation of `len(x) == len(y)` or of `2 <= window <= n` | `zip`-style silent truncation, or an empty result | Raise `ValueError` |
| 7 | (perf) | O(n·w) because every window is recomputed | Slow for tick data | O(n) running sums (below) |

---

## Corrected Version: Clear O(n·w)

```python
import math

def rolling_corr(x: list[float], y: list[float], window: int) -> list[float]:
    n = len(x)
    if len(y) != n:
        raise ValueError("x and y must have equal length")
    if not 2 <= window <= n:
        raise ValueError("window must satisfy 2 <= window <= len(x)")

    out = [math.nan] * n
    for end in range(window - 1, n):                 # end index of each window
        xs = x[end - window + 1 : end + 1]
        ys = y[end - window + 1 : end + 1]
        mx, my = sum(xs) / window, sum(ys) / window
        sxy = sum((a - mx) * (b - my) for a, b in zip(xs, ys))
        sxx = sum((a - mx) ** 2 for a in xs)
        syy = sum((b - my) ** 2 for b in ys)
        out[end] = math.nan if sxx == 0 or syy == 0 else sxy / math.sqrt(sxx * syy)
    return out
```

## Optimized Version: O(n) Running Sums

```python
def rolling_corr_fast(x: list[float], y: list[float], window: int,
                      eps: float = 1e-15) -> list[float]:
    n = len(x)
    if len(y) != n or not 2 <= window <= n:
        raise ValueError("bad input")
    out = [math.nan] * n
    sx = sy = sxx = syy = sxy = 0.0
    for i in range(n):
        a, b = x[i], y[i]
        sx += a; sy += b; sxx += a * a; syy += b * b; sxy += a * b
        if i >= window:                               # drop the value leaving the window
            a0, b0 = x[i - window], y[i - window]
            sx -= a0; sy -= b0; sxx -= a0 * a0; syy -= b0 * b0; sxy -= a0 * b0
        if i >= window - 1:
            cov = sxy - sx * sy / window
            vx = sxx - sx * sx / window
            vy = syy - sy * sy / window
            out[i] = math.nan if vx <= eps or vy <= eps else cov / math.sqrt(vx * vy)
    return out
```

> **Caveat to mention in the review:** `Σx² − (Σx)²/w` suffers from catastrophic cancellation when the mean is large relative to the spread, such as raw prices. That is less of a problem for returns. To guard against it, de-mean the inputs globally first, recompute the sums from scratch every few thousand steps, or use Welford-style updates. Clamp the final `r` to `[-1, 1]`.

---

## Tests to Add (what the reviewer should ask for)

```python
import math, random, statistics

def ref(x, y, w):                      # brute-force reference (Python 3.10+)
    return [math.nan] * (w - 1) + [statistics.correlation(x[e-w+1:e+1], y[e-w+1:e+1])
                                   for e in range(w - 1, len(x))]

def close(a, b, tol=1e-9):
    return (math.isnan(a) and math.isnan(b)) or abs(a - b) < tol

# 1. Perfect correlation and anti-correlation
assert rolling_corr([1, 2, 3, 4], [2, 4, 6, 8], 2)[1:] == [1.0, 1.0, 1.0]
assert all(close(v, -1.0) for v in rolling_corr([1, 2, 3, 4], [4, 3, 2, 1], 3)[2:])
# 2. Flat window -> NaN, no exception
assert math.isnan(rolling_corr([1, 1, 1], [1, 2, 3], 3)[2])
# 3. Output alignment
assert len(rolling_corr([0.1] * 5 + [0.2], [0.3, 0.1, 0.2, 0.5, 0.4, 0.0], 3)) == 6
# 4. Randomized check against the reference, for both implementations
for _ in range(100):
    n = random.randint(2, 30); w = random.randint(2, n)
    x = [random.gauss(0, 1) for _ in range(n)]; y = [random.gauss(0, 1) for _ in range(n)]
    assert all(close(a, b) for a, b in zip(rolling_corr(x, y, w), ref(x, y, w)))
    assert all(close(a, b, 1e-6) for a, b in zip(rolling_corr_fast(x, y, w), ref(x, y, w)))
```

---

## Complexity

| Version | Time | Space |
|---|---|---|
| Buggy / naive | O(n·w) | O(w) per window |
| Corrected clear | O(n·w) | O(n) output |
| Running sums | O(n) | O(n) output, O(1) state |

## How to Present a Code Review in the Interview
1. **Restate the contract** first (alignment, NaN policy, ddof). Many of these bugs only count as bugs once the contract is written down.
2. **Order findings by severity:** wrong numbers (bugs 2 and 3) first, then crashes (4), then silent misalignment (1 and 5), then validation and performance.
3. **Prove each bug** with a minimal failing input, such as `r > 1` on a perfectly linear pair.
4. **Ship the fix with tests** and a reference implementation. Mention `pandas.Series.rolling(w).corr()` as the oracle.
5. **Follow-up:** missing values. See [Rolling Correlation With Missing Values](/worldquant/rolling_correlation_with_missing_values) for the NaN-skipping variant with a `min_periods` rule.
