---
name: "project-kickoff"
description: "Start a new project: interview the user about their idea, record notes, confirm understanding, then generate the full draft spec in /docs with open questions. Use when the user says new project or explains a new idea."
---

# Project Kickoff (Intake → Generate)

Turns a user's rough explanation of a new project into a complete **draft** spec, without making them fill in templates.

**First:** load `project-docs-system` (rules, IDs, phases). Read each template from `project-docs-system/templates/` when you create that file.

Two stages with a confirmation gate between them:

```
Stage A: Intake  →  user confirms understanding.md  →  Stage B: Generate
```

**Before starting, check the repo:**
- `/docs/_intake/` exists → **resume**: read `_intake/README.md`, the latest session file and `understanding.md`, tell the user where things stand, and continue from there. Restart only if the user asks.
- `/docs` exists but is a different docs system → ask where to write before starting.
- Loose notes files at the repo root (`note.md`, `notes.txt`, `todo.md`, `ideas.md`) → read them and treat them as part of the user's explanation (list them under "Reference files reviewed").
- More input after kickoff finished → a new intake session (`project-docs-system` §4.8), not a new kickoff.

---

## Stage A — Intake

Goal: understand what the user wants to build, in their words, with as little effort for them as possible.

### A1. Capture the explanation
1. Create `/docs/_intake/README.md` (template `intake-readme`), `/docs/_intake/inbox.md` (`inbox`) and the first session file `/docs/_intake/sessions/IS-001-<yyyy-mm-dd>-kickoff.md` (`intake-session`).
2. Paste the user's explanation **verbatim** under "Input (verbatim)". List any reference files the user gave under "Reference files reviewed", and read only those. Copy them into `_intake/resources/`.
3. If the user hasn't explained anything yet, ask one open question: *"Tell me about the project: what problem it solves, who uses it, and anything you already know it must do. Rough is fine."*

### A2. Reflect back
In 3–5 bullet points, say what you understood: problem, users, main things the system does. Ask: *"Is this right? Anything missing?"* This catches big misunderstandings before detailed questions.

### A3. Question rounds
Ask in **rounds of 3–5 questions**, one topic per round, in this order. Skip anything already answered.

| Round | Topic | What you need to learn |
|-------|-------|------------------------|
| 1 | Problem & goal | Who has the problem, current workaround, the ONE core action, how success is measured |
| 2 | Users & roles | Types of users, what each can / can't do, admins, how accounts are created |
| 3 | Modules & features | Main areas of the product, key features per area, what's MVP vs later, what's explicitly out |
| 4 | Key rules | What's blocked / allowed, approvals, calculations, cancellations/refunds, status changes |
| 5 | Data & integrations | Main things stored, sensitive data, payments / email / SMS / WhatsApp / auth / existing systems |
| 6 | Constraints | Scale at launch, platforms (web / mobile / PWA), tech preferences, deadline, budget, team |

**Question style:**
- Use AskUserQuestion with 2–4 suggested answers per question. Without it, number the questions and give `a) / b) / c)` answers.
- Always allow **"Not sure / decide later"**: that answer becomes an open question, not a blocker.
- Plain language; use jargon only when the user does.
- Things that can be reasonably assumed → assume them and list them as assumptions.

After each round, append the Q&A to `IS-001`.

### A4. Know when to stop
Stop asking when you have at least:
- [ ] Problem + core action
- [ ] Roles (even rough)
- [ ] Module list with key features
- [ ] Rough MVP vs later split
- [ ] Scale and platform

Everything else can be open questions. If the user says "that's enough" or "just generate", stop immediately.

### A5. Write and confirm `understanding.md`
1. Write `/docs/_intake/understanding.md` (`understanding`): one page, plain language.
2. Include an **"Assumptions I made"** list and a **"Still unknown"** list.
3. Show the user a short summary and ask them to confirm or correct.
4. Apply corrections. When the user confirms, set status `✅ Confirmed by user on [date]`.

Stage B starts only after the user confirms. (Exception: the user explicitly says to go ahead without confirming; note that in the file.)

---

## Stage B — Generate

Goal: build the full draft so the user can review it piece by piece. Work through B1–B5 without asking the user anything.

### B1. Create the structure
`project-docs-system` §4.1: the Intake-to-Spec folders and files from their templates. Later-phase files (`design-system.md`, `05-delivery/tasks/`) are left for their skills.

### B2. Fill the global docs
From `understanding.md` and `IS-001`:
- `01-problem.md`: problem statement, core action, objectives
- `02-users-roles.md`: roles (`R-`), can / cannot lists, first permission matrix
- `03-scope-overview.md`: modules (`M-`), MVP includes, out of scope, screen ID prefix per module (`SCR-<module>-`)
- `04-constraints.md`: scale, platforms, tech preferences, deadline, first risks
- `05-integrations.md`: integrations mentioned or clearly needed
- `06-glossary.md`: key domain terms the user used
- `01-data/`: entities (nouns from features and flows), main fields, relationships

### B3. Fill each module
For every module:
1. `README.md`: features (`F-`) with MoSCoW priority and release.
2. `flows.md`: a happy-path flow for every **Must** feature, plus obvious error paths.
3. `rules.md`: rules the user mentioned + obvious ones (marked `Assumption`).
4. Screens: list every screen the flows need in `03-design/screen-inventory.md` with status `Draft`. Create screen files **only for MVP screens**, with the header table and purpose filled; detail sections are left for review.
5. Acceptance criteria: in each MVP screen file, ≥ 1 Happy + ≥ 1 Failure per Must feature it covers (an AC used by several screens is copied to each).

### B4. Mark what's uncertain
- Anything guessed → `Assumption` inline + an open question to confirm it.
- Anything unknown → `TBD` inline + an open question.
- Every open question goes into `open-questions.md` with **Blocks**, **Priority** and **suggested answers**.
- Business rules, prices, limits and legal requirements → open questions with suggested answers.

### B5. Finish
1. All docs `Draft`. `README.md`: Phase `Generated`, spec version `v0.1`, status table filled (incl. open Q count per doc), "Next steps" filled.
2. `CHANGELOG.md`: first entry, spec v0.1 "Docs generated from intake (IS-001)" (`project-changelog` format).
3. Run the audit (`project-docs-system` §4.9) silently and fix structural problems (broken IDs, missing inventory rows).
4. Offer a commit: `Docs v0.1: generated from intake IS-001` (§4.11).
5. Report briefly:
   - What was created: number of modules, features, flows, screens, entities
   - Open questions by priority, and the top 3 High ones
   - Assumptions to confirm
   - Next step: *"Say 'ask me open questions' or 'review the global docs' to start `project-docs-review`."*
