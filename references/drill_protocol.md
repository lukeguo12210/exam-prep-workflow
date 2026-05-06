# Practice drill protocol

How to extract and pose practice questions from source materials so they best simulate the exam.

## Source priority

When picking a practice question for a topic, prefer in this order:

1. **Cumulative review materials** (e.g., a final-review recitation, an old final exam) — these mimic the breadth and difficulty of an exam.
2. **Topic-specific recitation problems** — focused practice with detailed solutions.
3. **Homework solutions** — usually deeper than recitation, with explanation.
4. **Past exams** if available — closest to the real thing.

## How to pose the question

### Rule 1: Verbatim from the source

Copy the question exactly as it appears in the source. Do not paraphrase.

**Why:** Exam practice tests the skill of recognizing question patterns. If you paraphrase, you change the difficulty and may strip out important details (numbers, units, "show your work" instructions).

### Rule 2: Note figure dependencies honestly

If the original question references a figure (game tree, dataset table, network diagram) that didn't extract to text:

- Acknowledge the figure exists in the original
- Reconstruct the figure's content from the solution text where possible
- Flag the reconstruction explicitly: "[DATASET TABLE FIGURE — not extracted, but the marginals from the solution are: ...]"

This is honest and lets the user know what came from the source vs. what you reconstructed.

### Rule 3: Add a "Guidance (not in original)" section

After the verbatim question, add a small guidance section IF needed:

- Pre-computed values (logarithms, common roots) the user would have on a scientific calculator
- Hints about which formula to apply
- Tips about common mistakes

Mark this section clearly as **not in original** so the user knows what was added.

### Rule 4: Don't solve before they try

Pose the question. Wait for the user's attempt. **Don't show the solution preemptively** unless they explicitly say "show me."

If they reply with their answer, check it against the official solution. Note any differences gently — they may have gotten the right answer with different notation.

### Rule 5: After checking, distill the lesson

After they've attempted and you've checked, write 2–3 lines about:

- What pattern this question type tests
- Common mistakes to avoid
- How to spot this kind of question on exam day

This is more durable than just "you got it right."

## Format template

```markdown
## Practice — [Source] Problem N (your turn)

> **N. [Topic Name]**
>
> [Verbatim question text from source]
>
> [If figure: "DATASET TABLE FIGURE — reconstructed from solution: ..."]
>
> **(a)** [verbatim part a]
> **(b)** [verbatim part b]
> ...

### Guidance (not in original)

- [Hint or precomputed value]
- [Approach reminder]

Try it on paper. Reply with your answers and I'll check.
```

## Worked example

Source: R12 P3 (Linear Regression).

The actual recitation has a 7-row dataset. The question asks for closed-form β computation.

### How NOT to pose it

```
Try a linear regression problem. Compute β₀ and β₁ for some house data.
```

(Loses the actual numbers, the "round to 2 decimals" instruction, and the prediction sub-part.)

### How to pose it

```markdown
## R12 P3 verbatim (your turn)

> **3. Linear Regression**
>
> Suppose we have data giving the square footage (in hundreds) of houses in Long Island along with their prices (in millions).
>
> | Footage | Price |
> |---|---|
> | 0.5 | 1.0 |
> | 0.7 | 1.2 |
> | 1.0 | 1.3 |
> | 1.25 | 2.0 |
> | 1.3 | 1.5 |
> | 1.4 | 2.1 |
> | 1.6 | 1.9 |
>
> A real estate agency wants to build a regression model to predict the price of properties per square footage. Let's help them by performing a linear regression `y = β₀ + β₁·x`.
>
> **(a) (5 points)** Find the β₀ and β₁ using the formulas seen in class. No need to standardize the data. Show all intermediary calculations. Round all to the nearest hundredths.
>
> **(b) (5 points)** What would be the predicted y of a new house with footage = 1.1?

### Guidance (not in original)

You'll need: Σxᵢ, Σyᵢ, Σxᵢ², Σxᵢyᵢ. Build a small table. n = 7.
```

The verbatim version preserves the data, the point distribution, the rounding rule, and the prediction question — all useful for exam realism.

## Common pitfall in pose-and-check

If the user replies with the right answer in different notation (e.g., "β = 0.96, intercept = 0.50" instead of "β₁ = 0.96, β₀ = 0.50"), accept it. Don't be pedantic. Note the convention difference but credit them.

If they got the wrong answer with right method (e.g., arithmetic slip), explain the slip and reaffirm the method. **Method correctness > arithmetic perfection** for exam scoring.
