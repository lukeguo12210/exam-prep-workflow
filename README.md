<div align="center">

# 📚 exam-prep-workflow

*Turn a folder of slides, recitations, and past homework into a calibrated study plan — with intuition-first teaching, compact cheat sheets, and verbatim drill questions from your real source materials.*

[![Agent Skill](https://img.shields.io/badge/format-Agent%20Skill-6f42c1)](https://agentskills.io)
[![Works with Claude Code](https://img.shields.io/badge/Claude%20Code-✓-orange)](https://docs.claude.com/en/docs/claude-code)
[![Works with Cursor](https://img.shields.io/badge/Cursor-✓-2ea44f)](https://cursor.com)
[![Works with Codex CLI](https://img.shields.io/badge/Codex%20CLI-✓-000)](https://github.com/openai/codex)
[![Works with Gemini CLI](https://img.shields.io/badge/Gemini%20CLI-✓-4285F4)](https://github.com/google-gemini/gemini-cli)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](#contributing)

</div>

> **TL;DR** — Drop in your course materials. The agent scans them, drafts a study plan, walks you through topic-by-topic at a pace you control, builds a printable cheat sheet, and drills you on the *real* questions from your recitations and past exams.

> ✨ Battle-tested on a Columbia COMS 4701 (Artificial Intelligence) midterm: 11 topics, 3 days, ~12 hours of focused work, from "haven't watched a lecture" to exam-ready.

---

## 🚀 Quickstart

```bash
# Any client that reads the Agent Skills format (SKILL.md + frontmatter):
git clone https://github.com/lukeguo12210/exam-prep-workflow.git \
  ~/.skills/exam-prep-workflow
```

Then point your agent at it:

| Client | Path |
|---|---|
| **Claude Code** | `~/.claude/skills/exam-prep-workflow/` |
| **Cursor** | `.cursor/skills/exam-prep-workflow/` (project) or global skills dir |
| **Codex CLI** | `~/.codex/skills/exam-prep-workflow/` |
| **Gemini CLI** | `~/.gemini/skills/exam-prep-workflow/` |
| **Cline / Roo / Aider** | drop into the agent's skills/instructions folder |
| **Anything else** | the skill is just a folder of Markdown — paste `SKILL.md` into a system prompt and reference `references/*.md` as needed |

> The skill follows the open [Agent Skills](https://agentskills.io) convention. Any agent that supports SKILL.md frontmatter discovery can auto-load it. For agents without skill discovery, `SKILL.md` works fine as a prepended system prompt.

Then just tell your agent:

> *"I have an exam in 3 days. Here are my course materials. Help me prep."*

The skill auto-triggers.

---

## 🎯 What it does

```mermaid
flowchart LR
    A[📂 Course<br/>materials] --> B[Phase 1<br/>Setup]
    B --> B1[scan PDFs]
    B1 --> B2[draft<br/>overview.md]
    B2 --> B3{user<br/>approves?}
    B3 -->|yes| B4[parallel subagents<br/>draft per-topic notes]
    B4 --> C[Phase 2<br/>Review loop]
    C --> C1[coverage map]
    C1 --> C2[micro-lessons<br/>intuition first]
    C2 --> C3[cheat-sheet<br/>items]
    C3 --> C4[verbatim<br/>drill problem]
    C4 --> C5{more<br/>topics?}
    C5 -->|yes| C1
    C5 -->|no| D[📄 Final<br/>cheat sheet]
    D --> E[🌅 Exam-morning<br/>protocol]
```

**Phase 1 — Setup** *(~15–25 min)* · Bulk-extract PDFs → draft `overview.md` (scope, topic list, difficulty tiers, study plan) → wait for user approval → spawn parallel agents to draft per-topic notes.

**Phase 2 — Review loop** *(~20–60 min per topic)* · For each topic: coverage map → micro-lessons (one concept per message, intuition before formula) → compact cheat-sheet items → **one verbatim drill problem** from real source materials.

**Triage mode** kicks in automatically when <24h remain: compresses lessons, prioritizes cheat sheet > drilling > deep teaching, and *never* compromises the sleep recommendation.

---

## 🧭 When does it trigger?

The frontmatter the agent matches against:

```yaml
---
name: exam-prep-workflow
description: |
  Use when the user is preparing for a closed-book conceptual exam
  (midterm, final, qualifier, certification) and has provided course
  materials such as slides, recitations, homework, or past exams.
  Triggers on phrases like "exam in N days", "studying for", "help
  me prep", "midterm", or when an exam date is mentioned alongside
  uploaded materials.
---
```

You can also invoke explicitly: *"use the exam-prep-workflow skill on these materials."*

---

## 🧠 Why this works — five design choices

| Principle | Why it matters |
|---|---|
| **Verbatim drill questions** | Paraphrasing changes difficulty and obscures real exam patterns. Pulled in priority order: cumulative reviews → recitations → homework → past exams. |
| **Intuition before formulas** | Every micro-lesson opens with a real-world analogy, then introduces math. Faster encoding, longer retention. |
| **One concept per message** | No mega-dumps. Pacing is deliberate, with check-ins, and adapts to "go faster" / "too dense" feedback. |
| **Coverage map before teaching** | Each topic begins with "here's what's in scope, here's what's not." Cuts wasted effort. |
| **Honest about figures** | When PDF extraction loses a game tree or dataset table, the skill says so and reconstructs from solution text — never silently paraphrases. |

---

## 📦 Repo layout

```
exam-prep-workflow/
├── SKILL.md                         ← the workflow + pacing rules (entrypoint)
├── README.md                        ← this file
├── LICENSE                          ← MIT
└── references/
    ├── topic_template.md            ← per-topic note format
    ├── cheat_sheet_principles.md    ← density rules for cheat-sheet items
    └── drill_protocol.md            ← verbatim practice question protocol
```

The skill is plain Markdown. No build step. No runtime. No dependencies beyond an agent that can read files.

---

## 🎨 Pacing rules (baked into every interaction)

- Define every term on first use — assume nothing about prior knowledge
- One concept per message (~200–400 words)
- Intuition first, then formula or procedure
- End each lesson with a check-in (true/false, micro-computation, or "make sense?")
- Wait for user confirmation before advancing
- Adapt dynamically: "go faster" → compress · "too dense" → more analogies
- Save user pacing preferences as memory if the agent supports it

---

## 📋 Cheat-sheet density principles

The cheat sheet is the highest-leverage artifact. Compact, recall-triggering, no fluff.

- Plain text formulas (no LaTeX unless requested)
- Tables for comparisons across methods
- Step-by-step procedures, not prose
- Memorize common constants inline (`log₂(3) ≈ 1.585`)
- One worked example only when it adds density
- Common pitfalls in one line each

**Target:** 10–30 lines per topic, ~80–120 lines total — fits an 8.5×11 double-sided sheet.

Full rules → [`references/cheat_sheet_principles.md`](references/cheat_sheet_principles.md)

---

## 🎯 Drill protocol

Practice questions are pulled **verbatim from the source** in priority order:

1. Cumulative review materials (mirror exam breadth best)
2. Topic-specific recitation problems
3. Homework solutions
4. Past exams

If the original references a figure that didn't extract from the PDF, the skill flags it honestly and reconstructs from the solution text. A clearly-labeled **"Guidance (not in original)"** section may follow with hints or precomputed log values — never mixed into the verbatim question.

Full protocol → [`references/drill_protocol.md`](references/drill_protocol.md)

---

## 🚨 Triage mode

When less than 24 hours remain:

1. Skip the `overview.md` approval step
2. Compress micro-lessons (2–3 concepts per message)
3. Drop "light recognition only" content entirely
4. Prioritize **cheat sheet > drilling > deep teaching**
5. Recommend a minimum 6-hour sleep budget — even if topics remain

> *Sleep beats one more topic.* The skill never compromises this.

---

## 💡 Example session

```
You: I have my AI midterm in 3 days. Materials are in ./course/.
     11 topics. I haven't watched the lectures.

Skill: [Phase 1] Scanning 11 decks, 6 recitations, 3 homework
       solutions… Drafting overview.md.

       [Posts overview.md: scope, topic list, difficulty tiers,
        12-hour study plan across 3 days, sleep budget.]

       Approve, edit topic list, or request triage mode?

You: Approve. Start with adversarial search.

Skill: [Phase 2 — Adversarial Search]
       Coverage map: minimax, alpha-beta, expectimax. NOT in scope:
       Monte Carlo Tree Search.

       📘 Concept 1/4: Why minimax exists.
       Imagine playing chess against an opponent who plays optimally.
       You can't just maximize your own score — they'll punish you…
       [200 words, ends with check-in]

       Make sense? Want me to redo with a different analogy?

You: Got it, continue.

Skill: [Concept 2/4: the recursion structure…]
```

---

## 🛠️ Customization

- **Pacing:** "go slower" / "go faster" / "just give me the formula" — picked up and applied to subsequent lessons
- **Scope:** edit `overview.md` topic list before per-topic drafting begins
- **Output format:** ask for LaTeX, ASCII tables, JSON — defaults to plain text
- **Drill style:** "just show me the solution" or "let me try without hints"

---

## ⚠️ Limitations

- **Parallel topic drafting** needs an agent that supports subagent spawning (Claude Code, some Cursor setups). Without it, topics draft serially — slower but functional.
- **PDF extraction** uses `pdftotext`. Image-heavy or scanned slides lose figures; the skill reconstructs from solution text where possible.
- **Drill quality** depends on having recitations, homework solutions, or past exams. Without those, the drill phase falls back to concept review.

---

## 🌍 Client compatibility

The Agent Skills format is intentionally simple — Markdown + frontmatter. This skill works (or has been reported to work) with:

- ✅ **Claude Code** (native skill support, native subagents)
- ✅ **Cowork / Claude desktop** (`.skill` install)
- ✅ **Cursor** (project-level `.cursor/skills/` or via system prompt)
- ✅ **Codex CLI**, **Gemini CLI** (skills directory or system prompt)
- ✅ **Cline, Roo, Aider, Continue, Aider** (paste `SKILL.md` as instructions)
- ✅ **Plain LLM API calls** (use `SKILL.md` as the system prompt)

If your client supports either (a) skill discovery via SKILL.md frontmatter, or (b) custom system prompts that can read referenced files, this skill works.

---

## 🤝 Contributing

PRs welcome — especially for:

- Templates for additional subject domains (math-heavy, code-heavy, language exams, law/medicine)
- Improved figure-reconstruction heuristics
- Localization for non-English course materials
- Better triage-mode protocols
- Reports of compatibility with additional agent clients

Open an issue or PR.

---

## 📜 License

MIT — see [`LICENSE`](LICENSE).

---

## ⭐ Star history

<a href="https://star-history.com/#lukeguo12210/exam-prep-workflow&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=lukeguo12210/exam-prep-workflow&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=lukeguo12210/exam-prep-workflow&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=lukeguo12210/exam-prep-workflow&type=Date" />
  </picture>
</a>

---

<div align="center">

*"Sleep beats one more deck."* — the skill's deepest rule.

⭐ If this skill saved your exam, consider starring the repo.

</div>
