---
name: "project-kickoff"
description: "Start a new project: interview the user about their idea, record notes, confirm understanding, then generate the full project-docs-system draft with open questions. Use when the user says new project or explains a new idea."
---

# Project Kickoff (Intake → Generate)

Turns a user's rough explanation of a new project into a complete **draft** documentation set, without making them fill in templates.

**First:** load the `project-docs-system` skill. All structure, IDs, statuses and templates come from it.

Two stages with a confirmation gate between them:

```
Stage A: Intake  →  user confirms understanding.md  →  Stage B: Generate
```

**Resuming:** if `/docs/_intake/` already exists, read `_intake/README.md`, the latest session file and `understanding.md`. Tell the user where things stand and continue from there. Never restart an existing intake without asking.
**More input later:** new explanation or files after this skill finished → a new intake session (`project-docs-system` §4.9a), not a new kickoff.
**Existing docs elsewhere:** if the repo already has a different docs system, ask where to write before starting.

---

## Stage A — Intake

Goal: understand what the user wants to build, in their words, with as little effort for them as possible.

### A1. Capture the explanation
1. Create `/docs/_intake/README.md` (template 5.4a) and the first session file `/docs/_intake/sessions/IS-001-<yyyy-mm-dd>-kickoff.md` (template 5.4).
2. Paste the user's explanation **verbatim** under "Input (verbatim)". Don't tidy it. List any reference files the user gave under "Reference files reviewed", and read only those.
3. If the user hasn't explained anything yet, ask one open question: *"Tell me about the project — what problem it solves, who uses it, and anything you already know it must do. Rough is fine."*

### A2. Reflect back
In 3–5 bullet points, say what you understood: problem, users, main things the system does. Ask: *"Is this right? Anything missing?"* This catches big misunderstandings before detailed questions.

### A3. Question rounds
Ask in **rounds of 3–5 questions**, one topic per round, in this order. Skip anything already answered in the explanation.

| Round | Topic | What you need to learn |
|-------|-------|------------------------|
| 1 | Problem & goal | Who has the problem, current workaround, the ONE core action, how success is measured |
| 2 | Users & roles | Types of users, what each can / can't do, admins, how accounts are created |
| 3 | Modules & features | Main areas of the product, key features per area, what's MVP vs later, what's explicitly out |
| 4 | Key rules | What's blocked / allowed, approvals, calculations, cancellations/refunds, status changes |
| 5 | Data & integrations | Main things stored, sensitive data, payments / email / SMS / auth / existing systems |
| 6 | Constraints | Scale at launch, platforms (web / mobile), tech preferences, deadline, budget, team |

**Question style:**
- Use the AskUserQuestion tool when available, with 2–4 suggested answers per question. Otherwise number the questions and give suggested answers as `a) / b) / c)`.
- Always allow **"Not sure / decide later"** — that answer becomes an open question, not a blocker.
- Plain language. No jargon unless the user uses it.
- Don't ask about things that can be reasonably assumed; assume them and list them as assumptions.

After each round, append the Q&A to the session file (`IS-001`).

### A4. Know when to stop
Stop asking when you have at least:
- [ ] Problem + core action
- [ ] Roles (even rough)
- [ ] Module list with key features
- [ ] Rough MVP vs later split
- [ ] Scale and platform

Everything else can be open questions. If the user says "that's enough" or "just generate", stop immediately.

### A5. Write and confirm `understanding.md`
1. Write `/docs/_intake/understanding.md` from the template: one page, plain language.
2. Include an **"Assumptions I made"** list and a **"Still unknown"** list.
3. Show the user a short summary and ask them to confirm or correct.
4. Apply corrections. When the user confirms, set status `✅ Confirmed by user on [date]`.

**Do not start Stage B until the user confirms.** (Exception: the user explicitly says to go ahead without confirming — note that in the file.)

---

## Stage B — Generate

Goal: build the full draft so the user can review it piece by piece. Don't ask the user anything during this stage.

### B1. Create the structure
Follow `project-docs-system` §4.1: create all folders and files from its templates.

### B2. Fill the global docs
From `understanding.md` and the `IS-001` session file:
- `01-problem.md` — problem statement, core action, objectives
- `02-users-roles.md` — roles (`R-`), can / cannot lists, first permission matrix
- `03-scope-overview.md` — modules (`M-`), MVP includes, out of scope, screen ID blocks
- `04-constraints.md` — scale, platforms, tech preferences, deadline, first risks
- `05-integrations.md` — integrations mentioned or clearly needed
- `06-glossary.md` — key domain terms the user used
- `01-data/` — entities (nouns from features and flows), main fields, relationships

### B3. Fill each module
For every module:
1. `README.md` — features (`F-`) with MoSCoW priority and release.
2. `flows.md` — a happy-path flow for every **Must** feature; add obvious error paths.
3. `rules.md` — rules the user mentioned + obvious ones (marked `Assumption`).
4. `acceptance-criteria.md` — ≥ 1 Happy + ≥ 1 Failure per Must feature.
5. Screens: list every screen the flows need in `03-design/screen-inventory.md` with status `Draft`. Create screen spec files **only for MVP screens**, with the header table and purpose filled; leave detail sections for review.

### B4. Mark what's uncertain
- Anything guessed → `Assumption` inline + an open question to confirm it.
- Anything unknown → `TBD` inline + an open question.
- Every open question goes into `open-questions.md` (core §4.4) with **Blocks**, **Priority** and **suggested answers**.
- Don't invent business rules, prices, limits or legal requirements; ask instead.

### B5. Finish
1. All docs status `Draft`. `README.md` phase = `Generated`, status table filled (incl. open Q count per doc), "Next steps" filled.
2. `CHANGELOG.md`: entry `Project docs generated from intake`.
3. Run the core audit (§4.9) silently and fix structural problems (broken IDs, missing inventory rows).
4. Report to the user, briefly:
   - What was created: number of modules, features, flows, screens, entities
   - Number of open questions by priority, and the top 3 High ones
   - Number of assumptions to confirm
   - Next step: *"Say 'ask me open questions' to start reviewing, or 'review [module]' to go through one area."* (handled by `project-docs-review`)
5. Deliver the docs: if working in a connected folder, write them there; otherwise send a zip of `/docs` and mention the key files.