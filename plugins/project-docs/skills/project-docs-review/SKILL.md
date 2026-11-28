---
name: "project-docs-review"
description: "Review loop for project-docs-system docs: ask open questions, review and approve docs or modules, audit gaps, show status, and improve the docs system from feedback. Use after project-kickoff or when continuing project docs."
---

# Project Docs Review

The slow, step-by-step loop where the user reviews the draft docs, answers open questions and approves each part.

**First:** load the `project-docs-system` skill (structure, IDs, templates, change requests). Then read `/docs/README.md` and `/docs/open-questions.md` to know where things stand. Never rely on memory from an earlier chat — the files are the truth.

If `/docs` doesn't exist yet, suggest starting with `project-kickoff`.

---

## Modes

Pick the mode from what the user says. If unclear, show Status and offer the next step.

| Mode | User says (examples) | Section |
|------|----------------------|---------|
| Questions | "ask me open questions", "next questions", "questions for M-02" | 1 |
| Review | "review M-02", "review users", "go through the scope" | 2 |
| Approve | "approve M-02", "approve all global docs" | 3 |
| Audit | "check for gaps", "audit the docs" | 4 |
| Status | "where are we?", "status", "what's next?" | 5 |
| Improve system | "improve the docs system", "review system feedback" | 6 |
| New intake | "I have more intake", "more notes", "here are more files" | core §4.9a |

Client requests and changes to approved items go through `project-docs-system` §4.5–4.6.
New input from the user (more explanation, ideas, meeting notes, reference files: "I have more intake", "here are more files") → a new intake session, `project-docs-system` §4.9a.

---

## 1. Questions mode

1. From `open-questions.md`, pick **3–5 Open questions**:
   - Filter by area if the user named one.
   - Order: High priority first → then those that block the most IDs → then oldest.
   - Group related questions in the same round.
2. Ask them with AskUserQuestion when available (suggested answers as options), otherwise numbered with `a) / b) / c)`. Give one line of context per question (why it matters / what it blocks).
3. Always allow "Skip", "Not sure" and "Defer".
4. For each answer:
   - Update every doc the question blocks (rules, features, flows, screens, entities…). Replace the `❓ Q-NNN` / `Assumption` marker with the real content.
   - New gaps revealed by the answer → new open questions.
   - In `open-questions.md`: status `Answered`, the answer, the date. Skipped → stays `Open`. Deferred → `Deferred`.
   - If an answer changes an `✅ Approved` item → stop and handle as a change request (core §4.5).
5. Log one `CHANGELOG.md` entry per round (type `Answered`, list the Q IDs and changed IDs).
6. Report briefly: what changed, questions remaining (by priority), and offer the next round.

## 2. Review mode

Review **one unit at a time**: a global doc, the data model, or one module (README + flows + rules + ACs + screens).

1. Present a short summary of the unit — not the whole file. Use tables for features, rules, screens.
2. Then list, clearly separated:
   - **Assumptions to confirm** (each with its `Q-`)
   - **Open questions** for this unit
   - **Gaps you notice** (e.g. a Must feature with no failure AC, a flow step with no screen, a rule without an error message)
3. Ask the user: confirm, correct, or add. Apply changes as in Questions mode.
4. When the unit has no High open questions left, suggest approving it. Set status `In review` while it's being reviewed.

**For modules with many screens:** review module README → flows → rules → ACs first, then screens in batches of ~5.

## 3. Approve mode

1. Approve **only on the user's explicit instruction**.
2. Before approving, check the unit: remaining High open questions, unconfirmed assumptions, audit issues. If any exist, list them and ask whether to approve anyway (record that choice).
3. Set status `✅ Approved` on the doc and its items; update `README.md`; log in `CHANGELOG.md` (type `Approved`).
4. Remind once: changes to approved items now go through a change request.
5. When all global docs and all MVP modules are approved, set `README.md` phase = `Approved` and tell the user the docs are ready for system design.

## 4. Audit mode

Run the core audit checklist (`project-docs-system` §4.9). Report as a table: Issue · File · ID · Suggested fix, grouped by severity. Fix only what the user approves. Log fixes as `Fix`.

## 5. Status mode

Show briefly:
- Phase (from `README.md`)
- Doc / module status table: Draft / In review / Approved
- Open questions: count by priority; top 3 High
- Assumptions still unconfirmed
- Open client requests (from `cr-log.md`)
- **Recommended next step** (one line), e.g. "Answer 4 High questions on M-02, then review M-02."

Update `README.md` "Next steps" to match.

## 6. Improve the system

Improves the docs system itself (templates, questions, steps) — not the project.

**Capturing feedback (any mode):** whenever the user says something like "this question is useless", "we always need a field for X", "this step is annoying", or you notice a template gap repeatedly, add an `SF-NNN` row to `/docs/_meta/system-feedback.md` (core §4.10) and continue with the current task.

**When the user asks to improve the system:**
1. Read `_meta/system-feedback.md` (and, if the user points to them, the feedback files of other projects).
2. Group the feedback by skill: `project-docs-system` (structure, IDs, templates), `project-kickoff` (intake questions, generation), `project-docs-review` (review loop).
3. For each group, propose concrete changes: exact text to add, remove or replace.
4. Show the proposed changes and let the user choose which to apply.
5. Apply the chosen ones by updating the skills (in Claude: via the skill proposal / edit mechanism; elsewhere: by producing the updated skill text).
6. Mark applied feedback `Applied` (with date), rejected feedback `Rejected`.

---

## General rules

- One unit or one round at a time; keep each turn short enough to answer in a few minutes.
- Summaries in chat, details in files. Don't paste whole docs into the chat.
- Every change is written to the files immediately, so the user can stop at any time and continue in a new session.
- End every turn with what changed and one suggested next step.