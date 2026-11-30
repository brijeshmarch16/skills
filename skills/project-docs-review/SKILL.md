---
name: "project-docs-review"
description: "Review loop for the /docs spec: ask open questions, review and approve docs or modules, make architecture decisions (stack ADRs), triage the inbox, audit gaps, show status and next step, and improve these skills from feedback. Use after project-kickoff, when continuing project docs, or for 'where are we?'."
---

# Project Docs Review

The step-by-step loop where the user reviews the draft spec, answers open questions and approves each part, until the Phase reaches **Spec approved**.

**First:** load `project-docs-system`. Then read `/docs/README.md`, `/docs/open-questions.md` and `/docs/_intake/inbox.md`: the files are the truth, not an earlier chat.
`/docs` missing → suggest `project-kickoff`.

---

## Modes

Pick the mode from what the user says. If unclear, run Status.

| Mode | User says (examples) | Section |
|------|----------------------|---------|
| Questions | "ask me open questions", "next questions", "questions for M-02" | 1 |
| Review | "review M-02", "review users", "go through the scope" | 2 |
| Approve | "approve M-02", "approve all global docs" | 3 |
| Decisions | "pick the stack", "which database", "architecture decisions" | 3a |
| Audit | "check for gaps", "audit the docs" | 4 |
| Status | "where are we?", "status", "what's next?" | 5 |
| Triage | "note this: …", "sort my notes", "triage the inbox" | 6 |
| Improve system | "improve the docs system", "review system feedback" | 7 |
| New intake | "I have more intake", "more notes", "here are more files" | docs-system §4.8 |
| Change | the client asks for a change; an answer changes an approved item | `project-changelog` |
| Design fix | "the login screen looks wrong", "move the form right" | `project-ui-design` Fix mode |

Unsure which kind a request is? Classify it first (`project-docs-system` §4.12).

---

## Review order

Suggest units in this order, skipping approved ones:
1. **Global docs**: `01-problem`, `02-users-roles`, `03-scope-overview`, `04-constraints`, `05-integrations`, `06-glossary`.
2. **Data model**: `01-data` overview + entities.
3. **Decisions**: the stack ADRs (mode 3a).
4. **Modules** in the roadmap build order (foundation modules first).

Spec approved needs all four (docs-system §3 gate). A module approved while a global doc it depends on is still `Draft` is fine, but say once that the global doc is still open.

## 1. Questions mode

1. From `open-questions.md`, pick **3–5 Open questions**:
   - Filter by area if the user named one.
   - Order: High first → those that block the most IDs → oldest.
   - Group related questions in the same round.
2. Ask them with AskUserQuestion (suggested answers as options), or numbered with `a) / b) / c)`. One line of context per question: why it matters, what it blocks.
3. Always allow "Skip", "Not sure" and "Defer".
4. For each answer:
   - Update every doc the question blocks. Replace the `❓ Q-NNN` / `Assumption` marker with the real content.
   - New gaps revealed by the answer → new open questions.
   - `open-questions.md`: `Answered` + the answer + date. Skipped → stays `Open`. Deferred → `Deferred`.
   - The answer changes an `✅ Approved` item → stop and run it as a CR (`project-changelog`).
5. Record the round: **one** changelog line listing the Q IDs and what changed (`project-changelog`).
6. Report: what changed, questions remaining by priority, and offer the next round.

## 2. Review mode

Review **one unit at a time**: a global doc, the data model, or one module (README + flows + rules + screens with their ACs).

1. Set the unit `In review` (and Phase `In review` if it was `Generated`).
2. Present a short summary, not the whole file. Use tables for features, rules, screens.
3. Then list, clearly separated:
   - **Assumptions to confirm** (each with its `Q-`)
   - **Open questions** for this unit
   - **Gaps you notice** (a Must feature with no failure AC, a flow step with no screen, a rule with no error message, a screen with no empty/error state)
4. Ask the user: confirm, correct, or add. Apply changes as in Questions mode.
5. When the unit has no High open questions left, suggest approving it.

**Modules with many screens:** README → flows → rules first, then screens (with their ACs) in batches of ~5.

## 3. Approve mode

1. Approve **only on the user's explicit instruction**.
2. Before approving, check the unit: remaining High open questions, unconfirmed assumptions, audit issues. If any exist, list them and ask whether to approve anyway (record that choice).
3. Set `✅ Approved` on the doc and its items; update the `README.md` tables.
4. Record it (`project-changelog`: `Approved` line; a module approval bumps the spec minor version).
5. Re-check the Phase gate (docs-system §3). When **Spec approved** is met: set Phase, bump spec to **v1.0**, and say: *"The spec is approved. Next: `project-ui-design`; it starts with the design system questions."*
6. Remind once: changes to approved items now go through a CR.
7. Offer a commit (§4.11).

## 3a. Decisions mode

Architecture decisions belong in the spec: the UI design needs the component library, and the tasks need the stack. Settle them after the global docs and data model, or earlier when a High question is really a tech choice.

1. Read `04-constraints.md`, `05-integrations.md`, `01-data/` and existing ADRs.
2. List the decisions the spec forces, each tied to IDs: app framework, UI library, forms/validation, database + ORM, auth, file storage, email / WhatsApp / SMS, heavy work (PDF, Excel, imports), hosting. Skip what an ADR already settles.
3. For each open one, give 2–3 options with pros and cons tied to the spec (scale, team size, budget, integrations). Look up current facts (versions, limits, prices) when the choice depends on them.
4. Ask with AskUserQuestion, recommended option first; "decide later" becomes a `Q-`.
5. Write the ADRs (template `adr`): one per decision, or one "Tech stack" ADR with a decision table. Status `Accepted` once the user chose. Update `04-constraints.md` → Tech preferences.
6. Record it (`project-changelog`, `Decided`); offer a commit.

**Done when** framework, UI library, database, auth and hosting each have an `Accepted` ADR.

## 4. Audit mode

Run the audit (`project-docs-system` §4.9). Report as a table: Issue · File · ID · Suggested fix, grouped by severity. Fix only what the user approves; record fixes as `Fixed`.

## 5. Status mode

Show briefly:
- **Phase** and spec version, plus any mismatch with the files (e.g. modules approved but global docs still `Draft`; Phase says `Generated` but units are in review). Offer to correct it.
- Doc / module status: Draft / In review / Approved, plus UI and Build columns once they apply
- Open questions: count by priority; top 3 High
- Assumptions still unconfirmed
- Open CRs (`cr-log.md`) and items marked `Needs update`
- Untriaged inbox rows, and loose notes files at the repo root (`note.md`, `notes.txt`, `todo.md`)
- **Recommended next step** (one line), naming the skill when it's another one, e.g. "Approve the 6 global docs, then pick the stack (Decisions)." After Spec approved: `project-ui-design`; after UI design: `project-tasks`.

Update `README.md` "Next steps" to match.

## 6. Triage mode

- **"Note this: …"** → add a row to `_intake/inbox.md` verbatim, confirm in one line, continue what you were doing.
- **"Triage"** → for each untriaged row (and each line of a loose notes file the user agrees to move), propose one: intake session (new info from the user) · CR (changes something approved or built) · `Q-` (needs a decision) · drop. Ask with AskUserQuestion, apply, fill **Triaged to**. Once a loose notes file is fully moved, offer to delete it.

## 7. Improve the system

Improves these skills (templates, questions, steps), not the project.

**Capture (any mode):** when the user says something like "this question is useless", "we always need a field for X", "this step is annoying", or you notice a template gap twice, add an `SF-NNN` row to `/docs/_meta/system-feedback.md` and carry on.

**When the user asks to improve the system:**
1. Read `_meta/system-feedback.md` (and other projects' feedback files if the user points to them).
2. Group by skill: `project-docs-system` (rules, templates), `project-kickoff`, `project-docs-review`, `project-changelog`, `project-ui-design`, `project-tasks`.
3. For each group, propose concrete edits: the file, the exact text to add, remove or replace.
4. Let the user choose which to apply.
5. Apply them in the **skills source repo** (ask for its path if it isn't the current repo; the installed plugin copy is read-only and gets overwritten on update). Then tell the user to run `/reload-plugins`.
6. Mark the rows `Implemented <date>` or `Rejected`.

---

## General rules

- One unit or one round at a time; each turn is answerable in a few minutes.
- Summaries in chat, details in files.
- End every turn with what changed and one suggested next step.
