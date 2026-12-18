---
layout: simple
title: "Calculate Conditional Probability of Market Events"
permalink: /worldquant/conditional_probability_of_market_events
difficulty: Medium
tags: [probability, bayes, math, finance, worldquant]
---

# Calculate Conditional Probability of Market Events

## Problem Overview

| Attribute | Value |
|-----------|-------|
| **Difficulty** | Medium |
| **Category** | Probability & Combinatorics |
| **Key Technique** | Definition of conditional probability, Bayes' theorem, consistency checks |
| **Source** | [Terview: WorldQuant](https://terview.ai/interview-questions-bank/worldquant), New Grad / Quant Research Intern, Phone Screen |

> Terview gives a short prompt. The function signatures, validation rules, examples, and follow-ups below are a reconstruction that matches it.

### In 60 seconds
- **Part 1:** If A and B are independent, then `P(A|B) = P(A ∩ B) / P(B) = P(A)P(B) / P(B) = P(A)`. Knowing B tells you nothing about A.
- **Part 2:** If B depends on A through a given `P(B|A)`, Bayes' theorem gives `P(A|B) = P(B|A)·P(A) / P(B)`.
- **What gets graded:** input validation. A given `P(B|A)` can contradict the given `P(B)`, for example by forcing `P(A ∩ B) > P(B)` or an implied `P(B|¬A)` outside `[0, 1]`.

---

## Problem Statement

Let `A` and `B` be two market events, for example:
- `A` = "the central bank raises rates today", and
- `B` = "the index falls more than 1% today".

You are given `p_a = P(A)` and `p_b = P(B)`.

**Part 1.** Assume `A` and `B` are **independent**. Compute `P(A ∩ B)` and `P(A | B)`.

**Part 2.** Now `B` is **dependent** on `A`. You are also given `p_b_given_a = P(B | A)`, and the marginal `P(B) = p_b` stays the same. Compute the updated `P(A | B)`. If the inputs are inconsistent, raise an error, i.e. when no joint distribution has these marginals and this conditional.

Write a function:

```python
def conditional_probabilities(p_a: float, p_b: float, p_b_given_a: float) -> tuple[float, float]:
    """Return (P(A|B) under independence, P(A|B) under the given dependence)."""
```

**Constraints / rules:**
- All inputs must lie in `[0, 1]`.
- `P(A|B)` is undefined when `P(B) = 0`, so raise `ValueError`.
- Consistency: `P(A ∩ B) = P(B|A)·P(A)` must be `≤ P(B)`. The implied `P(B|¬A) = (P(B) − P(A ∩ B)) / (1 − P(A))` must lie in `[0, 1]` (when `P(A) < 1`).
- Compare floats with a small tolerance such as `1e-12`.

---

## Examples

### Example 1
```
p_a = 0.30, p_b = 0.20, p_b_given_a = 0.50

Part 1 (independent): P(A ∩ B) = 0.06, P(A|B) = 0.30
Part 2 (dependent):   P(A ∩ B) = 0.50 · 0.30 = 0.15
                      P(A|B)   = 0.15 / 0.20 = 0.75
                      implied P(B|¬A) = (0.20 − 0.15) / 0.70 ≈ 0.0714   ✓ valid

Output: (0.30, 0.75)
```
Reading: under independence, a 1% sell-off says nothing about a rate hike. With the dependence, seeing the sell-off raises the probability of a hike from 30% to 75%.

### Example 2: inconsistent input
```
p_a = 0.30, p_b = 0.20, p_b_given_a = 0.80
P(A ∩ B) = 0.24 > P(B) = 0.20  ->  ValueError
```

### Example 3
```
p_a = 0.5, p_b = 0, p_b_given_a = 0  ->  ValueError (conditioning on a null event)
```

---

## Derivation

1. **Definition:** `P(A|B) = P(A ∩ B) / P(B)`.
2. **Independence:** `P(A ∩ B) = P(A)·P(B)`, so `P(A|B) = P(A)`.
3. **Multiplication rule:** `P(A ∩ B) = P(B|A)·P(A)`.
4. **Bayes:** `P(A|B) = P(B|A)·P(A) / P(B)`.
5. **Law of total probability**, used for the consistency check: `P(B) = P(B|A)P(A) + P(B|¬A)(1 − P(A))`.

---

## Solution

```python
EPS = 1e-12

def conditional_probabilities(p_a: float, p_b: float, p_b_given_a: float) -> tuple[float, float]:
    for name, v in (("P(A)", p_a), ("P(B)", p_b), ("P(B|A)", p_b_given_a)):
        if not 0.0 <= v <= 1.0:
            raise ValueError(f"{name}={v} outside [0, 1]")
    if p_b == 0:
        raise ValueError("P(A|B) is undefined when P(B) = 0")

    # Part 1: independence -> P(A|B) = P(A)
    independent = p_a

    # Part 2: dependence via P(B|A), with P(B) unchanged
    joint = p_b_given_a * p_a                        # P(A ∩ B)
    if joint > p_b + EPS:
        raise ValueError("inconsistent: P(A ∩ B) > P(B)")
    if p_a < 1:
        p_b_given_not_a = (p_b - joint) / (1 - p_a)  # law of total probability
        if not -EPS <= p_b_given_not_a <= 1 + EPS:
            raise ValueError("inconsistent: implied P(B|¬A) outside [0, 1]")
    dependent = joint / p_b                          # Bayes
    return independent, dependent
```

### Variant: given `P(B|A)` and `P(B|¬A)` instead of `P(B)`
This is the more common Bayes setup, as in "the test is 90% accurate…":

```python
def posterior(p_a: float, p_b_given_a: float, p_b_given_not_a: float) -> float:
    p_b = p_b_given_a * p_a + p_b_given_not_a * (1 - p_a)
    if p_b == 0:
        raise ValueError("P(B) = 0")
    return p_b_given_a * p_a / p_b
```

---

## Complexity
O(1) time and space.

## Follow-ups Interviewers Ask
- **Independent vs mutually exclusive:** if two events have non-zero probability and are mutually exclusive, they are *dependent*, because `P(A|B) = 0 ≠ P(A)`.
- **Lift and correlation:** `P(A|B) / P(A)` is the lift. Above 1 means B makes A more likely. For indicator variables, `Cov(1_A, 1_B) = P(A ∩ B) − P(A)P(B)`.
- **Estimating from data:** given daily boolean series `a[t], b[t]`, estimate `P(A|B) = Σ(a∧b) / Σb`. Discuss sample size, Laplace smoothing, and look-ahead bias.
- **Many events:** apply Bayes sequentially, or naive Bayes if you assume conditional independence.
