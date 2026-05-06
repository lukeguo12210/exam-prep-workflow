# Cheat sheet density principles

The cheat sheet is the highest-leverage artifact in exam prep. These rules govern how to compress concepts into reusable cheat-sheet entries.

## Goals

- **Density**: maximum useful info per square inch
- **Recall trigger**: each entry should bring back the full concept when you read it on exam day
- **No fluff**: cut anything that doesn't earn its place

## Rules

### 1. Plain text formulas by default

Don't use LaTeX unless the user explicitly asks. Plain text is portable, fits in tight spaces, and renders identically everywhere.

✓ `H(S) = -Σ pᵢ log₂(pᵢ)`
✗ `H(S) = -\sum_{i=1}^{c} p_i \log_2 p_i`

### 2. Procedures as numbered steps

If a concept is a multi-step procedure, write it as:

```
PROCEDURE NAME:
1. [Step]
2. [Step]
3. [Step]
```

Not as prose.

### 3. Tables for comparisons

If you have 2–4 things that vary along the same dimensions, use a table.

```
              Bagging   Boosting   Random Forest
Training      Parallel  Sequential Parallel
Diversity     Bootstrap Reweight   Features
Overfit risk  Lower     Higher     Lowest
```

### 4. Worked example only when it earns its place

A worked example is worth ~5–10 lines. Include it only if:
- The procedure is non-obvious from the formula alone
- It shows a common arithmetic pattern (e.g., "1/3 + 2/3 entropy = 0.918")
- It illustrates a trap or gotcha

Skip it if the formula is self-explanatory.

### 5. Common pitfalls in 1 line each

```
PITFALLS:
  • Forgot to scale by √d_k → wrong attention weights
  • Used train data for hyperparam tuning → data leakage
```

### 6. Group related items

Group all `H(S)` and `IG(S, A)` formulas together. Group all distance metrics together. Don't sprinkle.

### 7. Use whitespace to separate

Visual breaks make a dense sheet readable. A blank line between groups is worth its space.

### 8. Memorize-able constants

If certain values keep coming up (e.g., `log₂(3) ≈ 1.585`), put them on the sheet. Saves calculator time on the exam.

```
COMMON LOGS:
  log₂(3) ≈ 1.585    log₂(1/3) ≈ -1.585
  log₂(2/3) ≈ -0.585
```

## Example: density before vs. after

### Before (verbose)

```
The perceptron is a linear classifier that takes inputs x₁, x₂, ..., x_d, 
multiplies each by a corresponding weight w₁, w₂, ..., w_d, adds them up, 
and adds a bias term w₀. Then it applies the sign function to determine 
the predicted class. The output is +1 or -1.

When the perceptron makes a mistake on a training example, it updates 
its weights using the rule w_j ← w_j + α · y_i · x_ij where α is the 
learning rate, y_i is the true label, and x_ij is the j-th feature of 
the i-th example.
```

### After (dense)

```
PERCEPTRON:
  ŷ = sign(w₀ + w₁x₁ + ... + w_d·x_d)

  Update on mistake (y · ŷ ≤ 0):
    wⱼ ← wⱼ + α · y · xⱼ
    w₀ ← w₀ + α · y         (bias update)
```

7 lines vs. 8. Same information. Way more scannable on exam day.

## Length guidance

Aim for **10–30 lines per topic** on the cheat sheet. If a topic needs more, you're including too much. Strip out:
- Anything labeled "light recognition only"
- Long worked examples (replace with one short pattern)
- Detailed proofs (just state the result)
- Cultural / historical context

## What goes on the printed cheat sheet (final consolidation)

A typical 8.5×11 double-sided cheat sheet holds ~80–120 lines of dense content.

Distribute by topic difficulty:
- 🔴 Heavy topics: ~15–20 lines each
- 🟡 Medium topics: ~10–15 lines each
- 🟢 Light topics: ~5–10 lines each

Plus:
- Common constants
- Procedural templates ("how to compute X step by step")

Build the per-topic sheets first, then assemble.
