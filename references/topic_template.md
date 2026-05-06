# Topic file template

Each subagent should produce a `[topic].md` inside its topic folder. Use this template.

```markdown
# Topic N — [Topic Name]

## Difficulty tier
🟢 Light  /  🟡 Medium  /  🔴 Heavy

Reasoning: [1 sentence — why this tier]

## Concept → source map

| Concept | Where to find it | Exam relevant? | Notes |
|---|---|---|---|
| [Concept] | Slide N–M, Recitation X Problem Y | ✅ HIGH yield | mechanical / conceptual |
| ... | ... | ⚠️ light | recognition only |
| ... | ... | ❌ out of scope | per professor or syllabus |

## Formulas / procedures

[List the key formulas. Use plain text by default. Include step-by-step procedures for any algorithm.]

```
formula 1
formula 2
```

## Practice problems available

- **Source A, Problem N**: [one-line description] — [HIGH yield / standard / light]
- **Source B, Problem M**: [one-line description] — [...]

## Common pitfalls

- [Mistake 1]: [why it's a trap]
- [Mistake 2]: [...]

## Cheat-sheet items (compact)

[Final compressed version for the physical cheat sheet. ~10–30 lines max per topic. Plain text formulas. Procedures step-by-step. One small worked example if it adds density.]

## Suggested micro-lesson order

1. [Concept A] — intuition first, then formula
2. [Concept B] — ...
...

Final lesson: practice drill on [Source X, Problem Y].
```

## Tips for the subagent

- **Don't invent content.** Only what's in the materials.
- **Be specific about source.** "Slide 14, formula in slide 11" — not "in the deck somewhere."
- **Mark exam relevance honestly.** If something is in the deck but the professor explicitly excluded it, mark ❌.
- **Keep cheat-sheet items DENSE.** Aim for max useful info per square inch, not exhaustiveness.
