---
name: "project-docs-system"
description: "Shared rulebook for /docs project specs: folder layout, IDs, statuses, project phases, templates, edit rules and feedback classification. Loaded by the other project-* skills before they touch /docs; also use for a direct edit to the docs (add a module, feature, screen, entity, ADR, open question)."
user-invocable: false
---

# Project Docs System (rulebook)

A markdown spec in `/docs` that takes a software project from idea to build-ready tasks. Scales from small apps to 50+ screens. Every item has a permanent ID, is linked to what it affects, and every change is recorded.

This skill is the **rulebook**, not a step. The step skills load it:

| Step | Skill | Phase it moves the project to |
|------|-------|-------------------------------|
| 1 | `project-kickoff` | Intake → Generated |
| 2 | `project-docs-review` | In review → Spec approved (incl. architecture ADRs) |
| 3 | `project-ui-design` | UI design (design system, every screen, design fixes) |
| 4 | `project-tasks` | Ready to build |
| any | `project-changelog` | Records every change; owns change requests and the changelog |

Templates live in [`templates/`](templates/). Read a template only when you create that file.

---

## 1. Core principles

1. **Global vs module.** Whole-product items live in `00-project`, `01-data`, `03-design`, `04-decisions`. Module items live in that module's folder.
2. **Everything has an ID.** IDs are permanent: never reuse or renumber. Removed items become `Deprecated`, never deleted.
3. **Everything is linked.** Screens → features, flows, rules, and their acceptance criteria (full rows in the screen file; an AC used by several screens is copied to each). Tasks → features, ACs, screens, tables. CRs → everything they affect. Questions → what they block.
4. **Every change is recorded** in `CHANGELOG.md` the `project-changelog` way. A client request gets a `CR-` file (their words) before anything else changes. Order for anything the user can see: design on the canvas → user approves it → changelog lines → user reviews them → spec updated.
5. **Unknowns stay visible.** Unknown → `TBD` + an open question. A guess → `Assumption` + an open question to confirm it. Business rules, prices, limits and legal requirements come from the user.
6. **One question list.** All open questions live in `/docs/open-questions.md`. Other files only reference `Q-` IDs.
7. **Approved items are protected.** An item marked `✅ Approved` changes only through a CR (`project-changelog`) or the user's explicit instruction.
8. **Progress lives in files.** Any session can continue from `/docs` alone. Write every change to the files as you make it.

---

## 2. Folder structure

```
/docs
  README.md                 ← index: phase, spec version, doc status, next steps   (docs-readme)
  CHANGELOG.md              ← spec history, newest first                          (changelog)
  open-questions.md         ← ALL open questions                                   (open-questions)
  /_intake
    README.md               ← one row per intake session                           (intake-readme)
    understanding.md        ← confirmed one-page summary + history                 (understanding)
    inbox.md                ← quick notes waiting for triage                       (inbox)
    /sessions/IS-NNN-<yyyy-mm-dd>-<topic>.md                                       (intake-session)
    /resources/IS-NNN-<description>.<ext>   ← copies of files received
  /_meta/system-feedback.md ← ideas to improve these skills                        (system-feedback)
  /00-project
    01-problem.md (problem) · 02-users-roles.md (users-roles) · 03-scope-overview.md (scope-overview)
    04-constraints.md (constraints) · 05-integrations.md (integrations) · 06-glossary.md (glossary)
  /01-data
    data-model-overview.md (data-model-overview) · /entities/E-NN-<name>.md (entity)
  /02-modules/M-NN-<name>
    README.md (module-readme) · flows.md (flows) · rules.md (rules)
    /screens/SCR-NN-NNN-<name>.md (screen; holds that screen's acceptance criteria)
  /03-design
    screen-inventory.md (screen-inventory) · navigation-map.md (navigation-map)
    shared-components.md (shared-components) · design-system.md (design-system)
  /04-decisions/ADR-NNN-<title>.md (adr)
  /05-delivery
    roadmap.md (roadmap) · release-checklist.md (release-checklist)
    /tasks/T-NNN-<title>.md (task)
  /06-change-requests
    cr-log.md (cr-log) · CR-NNN-<title>.md (change-request)
```

The name in brackets is the template: `templates/<name>.md`. Later-phase files (`design-system.md`, `tasks/`) are created by the skill that owns that phase, not at kickoff.

**File naming:** lowercase, hyphen-separated: `SCR-03-002-booking-details.md`, `M-03-payments/`.

---

## 3. IDs, statuses, phases

| Prefix | Item | Format | Example |
|--------|------|--------|---------|
| `M-` | Module | `M-NN` | `M-02` Appointments |
| `F-` | Feature | `F-<module>-<NN>` | `F-02-03` |
| `R-` | Role | `R-NN` | `R-01` Admin |
| `FL-` | Flow | `FL-<module>-<NN>` | `FL-02-01` |
| `BR-` | Business rule | `BR-<module>-<NN>` (global `BR-00-NN`) | `BR-02-04` |
| `E-` | Entity | `E-NN` | `E-03` Booking |
| `INT-` | Integration | `INT-NN` | `INT-01` |
| `AC-` | Acceptance criterion | `AC-<feature>-<NN>` | `AC-F-02-03-01` |
| `SCR-` | Screen | `SCR-<module>-<NNN>` | `SCR-03-002` |
| `ADR-` | Decision | `ADR-NNN` | `ADR-002` |
| `CR-` | Change request | `CR-NNN` | `CR-007` |
| `Q-` | Open question | `Q-NNN` (global) | `Q-031` |
| `RK-` | Risk | `RK-NN` | `RK-04` |
| `SF-` | System feedback | `SF-NNN` | `SF-003` |
| `IS-` | Intake session | `IS-NNN` | `IS-002` |
| `T-` | Build task | `T-NNN` | `T-014` |

- Screen IDs start at 001 inside each module (`SCR-01-001`, `SCR-02-001` …). Numbers are never reused; a removed screen keeps its ID.
- Find the next free ID by reading the existing files.

**Doc / item status:** `Draft` → `In review` → `✅ Approved` · `Deprecated`
**UI design status (screens):** `—` → `In review` → `✅ Approved` · `Needs update (CR-NNN)`
**Task status:** `To do` → `In progress` → `Done` · `Blocked` · `Needs update (CR-NNN)`
**Inline markers:** `TBD` · `Assumption` (with `Q-` ref) · `❓ Q-NNN`
**Priority (MoSCoW):** `M` Must · `S` Should · `C` Could · `W` Won't (this release)
**Release:** `MVP` · `v1.1` · `v2` · `Later`

### Project phases
`README.md` → **Phase** is one of these. A step skill checks the gate before it starts. If the gate isn't met, it lists what's missing and asks whether to go on anyway (record that choice in `CHANGELOG.md`).

| Phase | Gate to enter (all true) |
|-------|--------------------------|
| Intake | — |
| Generated | `understanding.md` confirmed |
| In review | First unit set `In review` |
| Spec approved | All `00-project` docs, `01-data` and every MVP module `✅ Approved`; stack ADRs `Accepted` (framework, UI library, database, auth, hosting); no High open questions |
| UI design | Spec approved. Finished when `design-system.md` and every MVP screen's UI design are `✅ Approved` |
| Ready to build | UI design finished; tasks in `05-delivery/tasks/` approved |

Whoever changes a status re-checks the gate and updates **Phase** the moment it is met.

---

## 4. Shared operations

### 4.1 Create the structure
(Used by `project-kickoff`.) Create the Intake-to-Spec folders from §2 with their templates. Fill what is known. `CHANGELOG.md` first entry: spec v0.1 "Docs generated". Empty `cr-log.md`, `open-questions.md`, `system-feedback.md`, `inbox.md` with their headers.

### 4.2 Add a module
1. Next `M-NN`; create the module folder from the module templates.
2. Add to `03-scope-overview.md`; reserve a screen block in `screen-inventory.md`.
3. Update the permission matrix in `02-users-roles.md`.
4. Record it (`project-changelog`).

### 4.3 Add or edit an item
1. Correct file + next free ID; use the template.
2. **Update every linked place:**
   - Feature → module README table; ACs in every screen file that covers it (≥ 1 Happy, ≥ 1 Failure); scope overview if MVP changes
   - AC → every screen that covers its feature, same row in each; a change edits every copy
   - Flow → `flows.md` index; every screen used exists in `screen-inventory.md`
   - Rule → `rules.md`; referenced from the flow step / screen
   - Entity → `data-model-overview.md`; file in `/entities`; tasks that list it
   - Screen → `screen-inventory.md`; `navigation-map.md`; file in module `/screens`
3. Item `✅ Approved`, or its screen has UI / its feature has tasks? → it's a CR (`project-changelog`). A change to how an approved screen *looks* is a design fix (§4.12), not a CR.
4. Record it (`project-changelog`).

### 4.4 Add an open question
1. Next `Q-NNN` in `open-questions.md`.
2. Fill: question, area, **blocks** (IDs that can't be finished without it), priority, 2–4 suggested answers.
3. Put `❓ Q-NNN` where the answer is needed.

**Priority:** `High` = blocks a Must feature, a data entity or an architecture decision. `Medium` = blocks a Should feature or a screen detail. `Low` = wording, nice-to-have.

### 4.5 Record a decision (ADR)
For choices that matter later (stack, database, auth, design system, build vs buy, scope cuts, rule interpretations). Next `ADR-NNN`; link from affected docs; a replaced ADR → `Superseded by ADR-NNN`; record it.

### 4.6 Fix or improve documents
Typos, wording, missing links, formatting → fix and record as `Fixed`. A change to behaviour, scope or an approved rule is a CR.

### 4.7 Capture input
| Input | Where it goes |
|-------|---------------|
| A one-line idea, mid-task ("note this") | `_intake/inbox.md` row; keep working |
| More explanation, meeting notes, files from the user | Intake session (§4.8) |
| A client asking to change, add or remove something | CR (`project-changelog`) |
| Loose notes found outside `/docs` (`note.md`, `notes.txt`, `todo.md` at the repo root) | Tell the user; offer to move each into `inbox.md` and triage |

**Triage** the inbox when the user asks or at the start of a review: each row becomes an IS session, CR or `Q-`, or is dropped; fill **Triaged to**.

### 4.8 Record a new intake session
For new input from the **user / product owner**.
1. Next `IS-NNN`; create the session file (template `intake-session`). Paste the input **verbatim**. List every reference file read with a short summary. Read only the files the user names. Copy each into `_intake/resources/IS-NNN-<description>.<ext>` (keep the original) and link it.
2. Ask follow-up rounds only about what's new; record the Q&A in the same file. A past session file changes only in its "Impact" section.
3. Update `understanding.md` and its history table. A big change (new module, role or core rule) → ask the user to confirm again.
4. Apply to the docs (4.2 / 4.3). Approved items need a CR. New unknowns become `Q-` items.
5. Fill "Impact", add a row to `_intake/README.md`, record it with Ref `IS-NNN`.

### 4.9 Audit
Report as a table (Issue · File · ID · Suggested fix), grouped by severity; fix only what the user approves.
- [ ] Every Must feature: ≥ 1 Happy + ≥ 1 Failure AC on its screens
- [ ] An AC copied to several screens is identical in each
- [ ] Every Must feature on ≥ 1 screen
- [ ] Every flow step maps to an existing screen; every screen maps to ≥ 1 feature or flow
- [ ] Module screen files ↔ `screen-inventory.md` match
- [ ] No broken or duplicate IDs
- [ ] Every entity used exists in `/01-data`
- [ ] Permission matrix covers every module and role
- [ ] Glossary terms used consistently
- [ ] Every `Assumption` has an open `Q-`; every `❓ Q-` exists; answered Qs are applied
- [ ] Every `Approved` CR is `Implemented` or scheduled; every `Needs update` item has an open CR
- [ ] `README.md` status table and **Phase** match the files (§3 gates)
- [ ] `_intake/inbox.md` has no untriaged rows; no loose notes files outside `/docs`
- From UI design on: every MVP screen has a UI design status and link
- From Ready to build on: every Must feature and AC is covered by a task; every task's IDs exist

### 4.10 Record system feedback
When the user says a template, question or step is missing, useless or annoying (or you notice one), add an `SF-NNN` row to `_meta/system-feedback.md` and carry on with the project. Changes to the skills themselves happen in `project-docs-review` → "improve the system".

### 4.11 Commit rhythm
When the repo is a git repo, after each finished unit (a review round, an approval, a CR, a screen, a task list) offer one commit. Message: `<IDs> <what happened>`, e.g. `SCR-03-001 UI approved; SCR-03-003 UI in review`. Commit only when the user agrees, or has said to always commit.

### 4.12 Classify feedback
When the user reports a problem or asks for a change, decide its kind first and say it in one line ("Design fix on SCR-01-001, no spec change"). The user can correct the kind.

| Kind | Test | Goes to |
|------|------|---------|
| **Design fix** | Only how a screen looks changes: layout, spacing, colour, images, wording style. Content, inputs, actions, states and rules in the SCR doc stay the same | `project-ui-design` Fix mode. Recorded only if it makes a new decision (see there) |
| **Spec change** | A feature, field, input, action, state, rule, role or scope changes | Change request (`project-changelog`) |
| **New input** | New information or ideas, not a change to something approved | Inbox or intake session (§4.7) |
| **Skill problem** | The process itself is wrong: a missing question or template, a step that misfired | `SF-` row (§4.10) |

One request can hold two kinds ("move the form right and add a phone login"): split it and run each.

### 4.13 General behaviour
- Edit existing files rather than creating new ones.
- A module `flows.md` with > ~15 flows → split into `/flows/FL-….md` with an index.
- After any operation, summarise briefly: files changed, new IDs, new questions, decisions needed, one next step.
