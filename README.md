# exam-prep-workflow

A Claude Skill for systematically preparing for any closed-book or conceptual exam given course materials.

[![Built with Claude Skills](https://img.shields.io/badge/Built%20with-Claude%20Skills-orange)](https://docs.claude.com/en/docs/agents-and-tools/agent-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> Drop in your slides, recitations, and homework. Claude scans them, drafts a personalized study plan, and walks you through topic-by-topic with intuition-first teaching, cheat-sheet items, and verbatim practice problems from your real source materials.

---

## What it does

Given any exam and a folder of course materials, this skill runs a structured two-phase workflow:

**Phase 1 — Setup (~15–25 min)**
1. Bulk-extracts all PDFs to text for fast skimming
2. Drafts an `overview.md` summarizing exam scope, topic list, materials inventory, difficulty tiers, and a study plan
3. Waits for your approval / adjustments
4. Creates a `Topics/` subfolder with one folder per topic
5. Spawns parallel subagents to draft `[topic].md` per topic — concept→source map, formulas, practice problems, cheat-sheet items, common pitfalls
6. Sets up todo tracking

**Phase 2 — Review loop (~20–60 min per topic)**
For each topic:
1. Posts a coverage map (concept → source, exam-relevance, difficulty tier, what's NOT in scope)
2. Teaches in micro-lessons (~200–400 words, intuition first, end with a check-in, wait for confirmation)
3. Provides compact cheat-sheet items
4. Pulls **one practice problem verbatim from your source materials** for solo attempt
5. Marks topic complete, moves on

When time is short, the skill switches to **triage mode**: skip approval steps, compress lessons, prioritize cheat sheet > drilling > deep teaching, recommend a sleep budget.

---

## Why this works

Five design choices, validated on a real Columbia AI exam (COMS 4701):

1. **Verbatim practice questions.** Paraphrasing changes the difficulty. The skill always pulls problems from real source materials (cumulative reviews > recitations > homework > past exams) without rewording.
2. **Intuition before formulas.** Every micro-lesson opens with a real-world analogy, then introduces the math. Students learn faster and retain longer.
3. **One concept per message.** No mega-dump explanations. The skill paces deliberately, with check-ins after each concept and adjustments based on user feedback.
4. **Coverage maps before teaching.** Each topic starts with "here's what's in the deck, here's what's exam-relevant, here's what to skip." Reduces wasted effort.
5. **Honest about figures.** When a dataset table or game tree was a figure that didn't extract, the skill says so and reconstructs from solution text — not paraphrase.

---

## Installation

### Claude Code

```bash
# Clone or download the repo
git clone https://github.com/lukeguo/exam-prep-workflow.git

# Place the skill folder in your skills directory
mv exam-prep-workflow ~/.claude/skills/

# Or, install the packaged .skill file
claude skills install exam-prep-workflow.skill
```

### Cowork (Claude desktop)

Drop the `.skill` file into the Skills section of the desktop app, or follow the in-app install flow.

### Manual (any environment)

The skill is just a folder with `SKILL.md` + `references/`. Place it anywhere Claude can read, and ensure it's in the agent's skills path.

---

## Usage

The skill triggers automatically. Simply provide your course materials and ask Claude for help:

> "I have an exam in 3 days. Here's the syllabus and all the slides — help me prepare."

Or:

> "Studying for my AI midterm. Materials are in this folder."

Or just upload materials and let context do the work — the skill triggers on a wide range of prep-related phrasings.

You can also explicitly invoke:

> "Use the exam-prep-workflow skill on these materials."

Once invoked, the skill will:
1. Acknowledge the upcoming exam
2. Scan all materials
3. Show you `overview.md` for approval
4. Begin the topic-by-topic walkthrough

You stay in control throughout — confirm scope, request more or less depth, ask for additional examples, request triage mode.

---

## Workflow at a glance

```
                         ┌─ Phase 1: Setup ──────────────────────┐
  Course materials ───→  │  scan → overview.md → user approves   │
                         │  → Topics/ folder + subagents draft   │
                         │     [topic].md files per topic        │
                         └───────────────────────────────────────┘
                                          │
                                          ▼
                         ┌─ Phase 2: Review loop (per topic) ────┐
                         │  coverage map → micro-lessons →       │
                         │  cheat-sheet items → practice drill   │
                         │  → mark complete → next topic         │
                         └───────────────────────────────────────┘
                                          │
                                          ▼
                         ┌─ Final assembly ──────────────────────┐
                         │  consolidated cheat sheet →           │
                         │  exam morning protocol                │
                         └───────────────────────────────────────┘
```

---

## Repo layout

```
exam-prep-workflow/
├── README.md                        (this file)
├── SKILL.md                         (the skill body — workflow + rules)
├── LICENSE                          (MIT)
└── references/
    ├── topic_template.md            (per-topic [topic].md format)
    ├── cheat_sheet_principles.md    (density rules for cheat-sheet items)
    └── drill_protocol.md            (verbatim practice question protocol)
```

The packaged distributable is `exam-prep-workflow.skill` — a zip of the above.

---

## Pacing rules

These rules are baked into the skill and govern every interaction:

- **Define every term on first use.** Assume nothing about the user's prior knowledge.
- **One concept per message** (~200–400 words).
- **Intuition first**, then formula or procedure.
- **End each lesson with a small check-in** — a true/false, a tiny computation, or "does this make sense?"
- **Wait for user confirmation** before moving on.
- **Adapt to feedback dynamically.** "Go faster" → compress. "Too dense" → redo with more analogies.
- **Save user feedback as memory** if memory is available.

---

## Cheat-sheet density principles

The cheat sheet is the single highest-leverage artifact. The skill produces compact, recall-triggering blocks per topic:

- Plain text formulas (no LaTeX unless requested)
- Tables for comparisons across multiple methods
- Step-by-step procedures, not prose
- Common constants memorized (e.g., `log₂(3) ≈ 1.585`)
- One worked example only when it adds density (e.g., "1/3 + 2/3 entropy = 0.918")
- Common pitfalls in 1 line each

Target: 10–30 lines per topic, ~80–120 lines total for an 8.5×11 double-sided sheet.

See [`references/cheat_sheet_principles.md`](references/cheat_sheet_principles.md) for the full rule set.

---

## Drill protocol

When pulling a practice question, the skill follows this priority:

1. Cumulative review materials (e.g., final-review recitations) — best because they mirror exam breadth
2. Topic-specific recitation problems
3. Homework solutions
4. Past exams

The question is presented **verbatim from the source**. If the original references a figure (game tree, dataset table) that didn't extract, the skill flags this honestly and reconstructs what it can from the solution text.

A "Guidance (not in original)" section is added after the verbatim question for hints, precomputed log values, or approach reminders — clearly marked as not part of the source.

See [`references/drill_protocol.md`](references/drill_protocol.md) for the full protocol.

---

## Triage mode

If the user has less than 24 hours to the exam, the skill switches to triage:

1. Skip approval steps on `overview.md`
2. Compress micro-lessons (2–3 concepts per message instead of 1)
3. Skip "light recognition only" content entirely
4. Prioritize cheat sheet > practice drilling > deep teaching
5. Recommend a sleep budget — minimum 6 hours, even if topics aren't all done

The skill never compromises sleep recommendations. Sleep beats one more topic.

---

## Example: COMS 4701 Exam 2 (Columbia AI)

The skill was developed and validated on a real Columbia COMS 4701 (Artificial Intelligence) Exam 2 prep session. The exam covered 11 topics across three "acts":

- **Act I — Reasoning** (Adversarial Search, Logical Agents)
- **Act II — Classical ML** (KNN, Decision Trees, Linear Regression, Perceptron, Naive Bayes, Ensembles)
- **Act III — Deep Learning** (Neural Networks, LLMs)

Materials: 11 slide decks, 6 recitations (R7–R12), 3 homework solutions.

Workflow execution:
- Phase 1 setup: ~20 minutes
- Phase 2 per chapter: 20–60 minutes depending on tier
- Cheat sheet final assembly: ~30 minutes
- Total: ~12 hours of focused work, designed to fit a 3-day window

A real student went from "I haven't attended any lectures" to exam-ready, with an 8.5×11 cheat sheet and verbatim-practice familiarity, in under 12 hours.

---

## Customization

- **Adjust pacing**: tell Claude "go slower" / "go faster" / "just give me the formula." The skill picks up your preference and applies it to subsequent lessons.
- **Skip topics**: edit the `overview.md` topic list before subagents launch.
- **Different output formats**: ask for LaTeX, ASCII tables, JSON — the skill defaults to plain text but adapts.
- **Different drill style**: ask for "just give me the solution" or "let me try without hints."

---

## Limitations

- **Subagents required for parallel topic drafting** (Phase 1 Step 1.5). Claude.ai without subagents will run topics serially, which is slower but still works.
- **PDF extraction quality** depends on `pdftotext`. Image-heavy PDFs or scanned slides may lose figures — the skill will reconstruct from solution text where possible but cannot recover all visuals.
- **Practice problem source must exist.** If the user has no recitations / past exams / homework with solutions, the drill phase becomes weaker. The skill will flag this and offer concept review instead.

---

## Contributing

Contributions welcome — particularly:
- Templates for additional subject areas (math-heavy, code-heavy, language exams)
- Improved figure-reconstruction heuristics
- Localization for non-English course materials
- Better triage-mode protocols

Open an issue or PR.

---

## License

MIT — see [`LICENSE`](LICENSE).

---

## Acknowledgments

Built iteratively across a real exam-prep session, with explicit user feedback shaping every pacing rule. Thanks to the [Anthropic Skill Creator](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) framework for the underlying skill format.

---

> _"Sleep beats one more deck."_ — the skill's deepest rule.
