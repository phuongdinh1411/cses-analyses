---
layout: simple
title: "Regular Expression Matching"
permalink: /worldquant/regular_expression_matching
difficulty: Hard
tags: [dynamic-programming, string, regex, worldquant]
---

# Regular Expression Matching

## Problem Overview

| Attribute | Value |
|-----------|-------|
| **Difficulty** | Hard |
| **Category** | Dynamic Programming / String |
| **Key Technique** | 2-D DP over (prefix of `s`, prefix of `p`) |
| **Source** | [Terview: WorldQuant](https://terview.ai/interview-questions-bank/worldquant), reported in 87.5% of WorldQuant interviews · [LeetCode 10](https://leetcode.com/problems/regular-expression-matching/) |

### In 60 seconds
- **Pattern:** Two-string DP.
- **Key insight:** `dp[i][j]` is True when `s[:i]` matches `p[:j]`. A `x*` token either matches nothing (`dp[i][j-2]`) or consumes one more `s` character if `x` matches it (`dp[i-1][j]`).
- **Complexity:** O(m·n) time, O(m·n) space, reducible to O(n).
- **Trap:** You have to initialize `dp[0][j]` so that patterns like `a*b*` match the empty string.

---

## Problem Statement

Given an input string `s` and a pattern `p`, implement regular-expression matching that supports `'.'` and `'*'`:

- `'.'` matches **any single character**.
- `'*'` matches **zero or more of the preceding element**.

The match must cover the **entire** input string, not a substring.

**Constraints:**
- `1 <= s.length <= 20`
- `1 <= p.length <= 20`
- `s` contains only lowercase English letters.
- `p` contains only lowercase English letters, `'.'`, and `'*'`.
- Every `'*'` has a valid preceding character (the pattern never starts with `*` and never contains `**`).

---

## Examples

| `s` | `p` | Output | Why |
|---|---|---|---|
| `"aa"` | `"a"` | `false` | `"a"` does not cover the whole of `"aa"` |
| `"aa"` | `"a*"` | `true` | `a*` repeats `a` twice |
| `"ab"` | `".*"` | `true` | `.*` matches any string |
| `"aab"` | `"c*a*b"` | `true` | `c*` matches empty, `a*` matches `aa`, then `b` |
| `"mississippi"` | `"mis*is*p*."` | `false` | |

---

## Brute Force → Optimal Reasoning

**Recursion:** `match(i, j)` checks whether the first characters match, then either:
- `p[j+1] == '*'`: return `match(i, j+2)` (skip `x*`) **or** (`first_match and match(i+1, j)`), or
- otherwise: `first_match and match(i+1, j+1)`.

Without memoization the branching on `*` is exponential. There are only `(m+1)(n+1)` distinct `(i, j)` states, so memoizing or tabulating gives O(m·n).

---

## Optimal Solution: Bottom-Up DP

```python
def is_match(s: str, p: str) -> bool:
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True                                   # empty string matches empty pattern

    # An empty s can only match patterns like a*b*c*
    for j in range(2, n + 1):
        if p[j - 1] == '*':
            dp[0][j] = dp[0][j - 2]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j - 1] == '*':
                zero = dp[i][j - 2]                                  # x* matches nothing
                more = p[j - 2] in (s[i - 1], '.') and dp[i - 1][j]  # x* takes s[i-1]
                dp[i][j] = zero or more
            else:
                dp[i][j] = p[j - 1] in (s[i - 1], '.') and dp[i - 1][j - 1]
    return dp[m][n]
```

### Top-Down Alternative (often easier to explain live)

```python
from functools import lru_cache

def is_match_memo(s: str, p: str) -> bool:
    @lru_cache(maxsize=None)
    def match(i: int, j: int) -> bool:
        if j == len(p):
            return i == len(s)
        first = i < len(s) and p[j] in (s[i], '.')
        if j + 1 < len(p) and p[j + 1] == '*':
            return match(i, j + 2) or (first and match(i + 1, j))
        return first and match(i + 1, j + 1)
    return match(0, 0)
```

---

## Dry Run: `s = "aab"`, `p = "c*a*b"`

| | "" | c | * | a | * | b |
|---|---|---|---|---|---|---|
| **""** | T | F | T | F | T | F |
| **a** | F | F | F | T | T | F |
| **a** | F | F | F | F | T | F |
| **b** | F | F | F | F | F | **T** |

---

## Complexity
- **Time:** O(m·n).
- **Space:** O(m·n). Row `i` only reads rows `i` and `i-1`, so two rows of size `n+1` are enough.

## Edge Cases
- Patterns such as `a*`, `.*`, `a*b*` must match the empty prefix.
- `.*` followed by more characters: `"ab"` vs `".*c"` is `false`.
- A `*` always refers to `p[j-2]`, never to a `*`.

## Related
- LC 44 Wildcard Matching (`?` and `*`, where `*` matches any sequence on its own)
- LC 72 Edit Distance (the same two-string DP table)
