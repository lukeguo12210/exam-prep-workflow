---
name: exam-prep-workflow
description: "Systematic exam preparation given course materials. Use this skill whenever the user mentions an upcoming exam, quiz, midterm, or final and provides course materials (slides, lecture notes, recitations, homeworks, textbook chapters). The skill follows a structured workflow — scan all materials, draft an overview.md, get user approval on topics, organize materials into a Topics/ subfolder, launch a subagent per topic to draft a per-topic study plan, set up todo tracking, then review topic by topic with intuition-first micro-lessons, cheat-sheet items, and practice drills from real source materials. Trigger on phrases like 'help me study for', 'I have an exam in', 'prep for', 'review for', 'studying for', or when the user uploads course materials with any signal of needing to prepare. Do not require the user to explicitly request this workflow — if they have materials and an exam, use it."
---

# Exam Prep Workflow

A structured workflow for helping a user prepare for any exam given their course materials.

## When this skill applies

- The user has an upcoming exam (any subject, any level — quiz to final)
- They have provided source materials (slides, notes, recitations, homework, textbook chapters, past exams)
- They want systematic preparation, not just answers to one-off questions

If they're mid-question on a single concept, you may not need the full workflow — just answer. Use this skill when the goal is broad preparation across multiple topics.

## Two-phase structure

| Phase | What happens | Time |
|---|---|---|
| **Phase 1 — Setup** | Scan materials → draft overview → user approves → organize into Topics/ → subagent drafts per-topic plans → todo tracking | ~15–25 min |
| **Phase 2 — Review loop** | Topic-by-topic teaching: coverage map → micro-lessons → cheat-sheet items → practice drill | ~20–60 min per topic |

---

## Phase 1: Setup

### Step 1.1 — Initial scan

Read every file the user provided. For PDFs, extract to text with `pdftotext` so they're searchable and easy to skim:

```bash
mkdir -p extracted
for f in path/to/materials/**/*.pdf; do
  pdftotext -layout "$f" "extracted/$(basename "$f" .pdf).txt"
done
```

Skim every extracted file for:
- Topics covered (slide deck names, chapter headings)
- Exam scope (specific chapters, exclusions explicitly mentioned)
- Format (closed-book, materials allowed, types of questions)
- Practice problems (recitations, HW solutions, past exams)

### Step 1.2 — Draft `overview.md`

Save to the workspace alongside the materials. Use this template:

```markdown
# [Exam Name] — Overview

## Exam details
- Date, time, location
- Format (closed-book? open-book? cheat sheet allowed?)
- Topics in scope
- Explicit exclusions

## Topic list (proposed)
1. [Topic 1] — [one-line description]
2. [Topic 2] — ...
   ...

## Materials inventory
- Slides: [list]
- Recitations: [list]
- Homeworks: [list]
- Other: [list]

## Difficulty tiering (proposed)
- 🟢 Light: [definition-heavy / conceptual]
- 🟡 Medium: [formulas + mechanical computation]
- 🔴 Heavy: [dense, multi-step procedures]

## Suggested study order
[Logical progression — usually follows the syllabus, but can be reordered for pedagogical flow]

## Time estimate
- Per topic teaching: ~X min
- Cheat sheet assembly: ~30 min
- Practice drill: ~Y min total
- Total: ~Z hours
```

Show `overview.md` to the user. **Wait for approval before continuing.**

### Step 1.3 — Adjust based on user feedback

User may:
- Add/remove topics
- Adjust scope ("professor said skip X")
- Reorder
- Note pre-existing knowledge ("I already know Y, focus on Z")

Update `overview.md` to reflect their adjustments.

### Step 1.4 — Create `Topics/` subfolder

```
workspace/
├── overview.md
├── extracted/         (text-extracted PDFs)
└── Topics/
    ├── 01-TopicName/
    ├── 02-TopicName/
    └── ...
```

Inside each topic subfolder, copy or note the relevant source files. (Don't move originals — copy or use a manifest.)

### Step 1.5 — Subagent per topic, in parallel

Launch one subagent per topic. Each subagent:
1. Rescans materials in its folder
2. Identifies key concepts, formulas, procedures
3. Maps each concept to its source (slide #, problem #)
4. Marks exam-relevant vs. out-of-scope
5. Drafts `[topic].md` inside the topic folder

Use the template in `references/topic_template.md`.

### Step 1.6 — Confirm setup

After all subagents finish, send the user a single short message:
- N topics drafted
- Total estimated time
- Cheat-sheet item count (target: fits the physical cheat sheet)

Pause for user acknowledgment.

### Step 1.7 — Set up progress tracking

Use TaskCreate (or whatever todo mechanism is available). One task per topic + final tasks: cheat-sheet assembly, practice drill, exam-morning protocol.

---

## Phase 2: Topic-by-topic review

For each topic in sequence:

### Step 2.1 — Post the coverage map

Open the topic with a coverage map (drawn from `[topic].md`):
- Difficulty tier
- Concept → source table
- High-yield exam targets
- Step-by-step plan for the topic
- What's NOT in scope (so user knows what to skip)

User confirms scope before teaching starts.

### Step 2.2 — Teach in micro-lessons

Each micro-lesson is **one concept, ~200–400 words**, structured as:

1. **Intuition first** — real-world analogy, no formulas
2. Then introduce formula or procedure
3. End with a small check-in question
4. **Wait for user confirmation** before sending the next lesson

If the user says "go faster" or "I get it," compress further. If they say "too dense," redo with more intuition. Adjust pace dynamically.

### Step 2.3 — Cheat-sheet items

After teaching, provide a **compact cheat-sheet block** for this topic. See `references/cheat_sheet_principles.md` for density rules.

Default format: plain text with formulas, tight, no LaTeX unless user requests it. Include:
- Key formulas
- Step-by-step procedures
- One worked example if it adds density
- Common pitfalls in 1-2 lines

### Step 2.4 — Practice drill

Pose one practice problem **verbatim from the source materials**. Don't paraphrase — exam practice tests recognition of question patterns. Source priority:
1. Cumulative review materials (e.g., a final-review recitation)
2. Topic-specific recitation
3. Homework problems with solutions
4. Past exams

Add a "Guidance (not in original)" section after the verbatim question if helpful (precomputed log values, hint about approach). But the question itself should match the source.

If the source has a figure (game tree, dataset table) that didn't extract well, note that honestly and reconstruct what you can.

User attempts. They reply with their answer. Check against the official solution.

### Step 2.5 — Mark complete, move on

Update todo. Move to next topic.

---

## Pacing rules

- **Define every term** on first use. Assume nothing about prior knowledge.
- **One concept per message**, ~200–400 words.
- **End each lesson with a check-in** — small computation, true/false, or "does this make sense?"
- **Wait for user confirmation** before moving on.
- If they ask for more intuition, redo with more analogies.
- If they ask to go faster, condense further.
- If they correct your approach, update the workflow for the rest of the session and save as a feedback memory if you have memory.

---

## Triage mode (time pressure)

If the user signals less than 24 hours to exam:

1. **Skip the overview.md approval step.** Acknowledge time, proceed.
2. **Compress micro-lessons.** 2–3 concepts per message instead of 1.
3. **Skip out-of-scope and "light recognition" material entirely.** Stick to high-yield only.
4. **Prioritize cheat sheet > practice drill > deep teaching.** A finished cheat sheet beats one more concept taught.
5. **Recommend a sleep budget.** Minimum 6 hours sleep, even if topics aren't all done. Sleep beats one more deck.

---

## Materials handling

- Use `pdftotext -layout` for bulk PDF extraction.
- Save extracted text in a sibling `extracted/` folder.
- Read extracted text rather than re-parsing PDFs each time — much faster.
- Don't delete or modify source files.
- For figures (trees, tables) that don't extract: note honestly and reconstruct from solution text where possible.

---

## Workspace structure (final)

By end of Phase 1:
```
workspace/
├── overview.md
├── extracted/                    (text dumps of source PDFs)
└── Topics/
    ├── 01-Topic1/
    │   ├── [topic1].md
    │   └── [source files copied here]
    ├── 02-Topic2/
    │   └── ...
    └── ...
```

By end of Phase 2:
```
workspace/
├── overview.md
├── cheat-sheet-final.md          (consolidated for printing)
├── extracted/
└── Topics/                       (with progress notes added)
```

---

## Important rules

- **Don't add content not in materials.** If a concept is your knowledge but not in the deck/textbook, flag it as "not in materials, skip for exam." Honesty > comprehensiveness.
- **Verbatim practice questions.** Paraphrasing changes the difficulty.
- **Honest about figures.** If a dataset table or graph didn't extract, say so. Reconstruct what you can from the solution text.
- **Sleep matters.** If user has < 12 hours to exam, prioritize sleep over perfectionism.
- **Save user feedback as memory** if a memory system is available — e.g., "user wants quicker pace," "user prefers no LaTeX," "user wants intuition before formulas."

---

## Reference files

- `references/topic_template.md` — Format for each `[topic].md`
- `references/cheat_sheet_principles.md` — Density rules for cheat-sheet items
- `references/drill_protocol.md` — How to extract and pose practice questions verbatim
