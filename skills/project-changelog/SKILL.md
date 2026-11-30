---
name: "project-changelog"
description: "Record changes to the /docs spec: write CHANGELOG.md entries, bump the spec version, and run client change requests (record verbatim, impact analysis, approve, apply). Use when the client or user asks to change, add or remove something, when another project-* skill records a change, or for 'convert my changelog' / 'what changed since …'."
---

# Project Changelog & Change Requests

Every change to the spec is recorded once, in the right place, in a form someone can read months later.

A **design fix** (only how a screen looks changes) isn't a CR: it goes to `project-ui-design` Fix mode. Unsure which kind? `project-docs-system` §4.12.

**First:** load `project-docs-system`.

Three places, three jobs:

| File | Reader | Holds |
|------|--------|-------|
| `CHANGELOG.md` | Team, future you | One short line per change, grouped by day and spec version |
| `06-change-requests/CR-NNN-*.md` + `cr-log.md` | Client, team | The full story of one requested change: words, impact, decision, what changed |

Details live in the CR / IS / Q / ADR file. The changelog line only points to it.

---

## 1. Writing a changelog entry

Read the top of `CHANGELOG.md`; the format is in template `changelog`.

1. **Heading:** today's `## YYYY-MM-DD — spec vX.Y`. If today's heading already exists, add to it; otherwise add a new one at the top.
2. **Group** under `### Added` · `Changed` · `Deprecated` · `Answered` · `Approved` · `Decided` · `Fixed` (only the groups you use, in that order).
3. **One line per item**, IDs first, one plain sentence, ≤ ~120 characters, ending with the ref in brackets:
   - `- SCR-040 UI approved.`
   - `- F-06-01, SCR-100: "This financial year" filter added (CR-004).`
   - `- Q-031, Q-033, Q-034 answered: GST shown per line; rounding to 2 decimals.`
4. **One line per unit of work**, not per file: a Questions round is one `Answered` line; approving a module is one `Approved` line; applying a CR is one `Changed` line pointing at the CR.
5. File names are left out: the IDs lead to the files.

**Done when** the line is under today's heading and every ID in it exists.

## 2. Spec versions

`README.md` → **Spec version**. Bump it when you write the entry that causes it; the new version goes in the day heading.

| Event | Bump | Example |
|-------|------|---------|
| Docs generated | set `v0.1` | |
| A module or global doc approved; a CR implemented | minor | v0.4 → v0.5 |
| Phase reaches **Spec approved** | `v1.0` | baseline for the build |
| After v1.0: a CR implemented | minor | v1.2 → v1.3 |
| After v1.0: a CR that adds or removes a module | major | v1.3 → v2.0 |

Answers, fixes and drafts don't bump. When the repo uses git, offer a tag `spec-vX.Y` on `v1.0` and on major bumps.

## 3. Change requests

### 3.1 Record (before changing anything else)
A client request is recorded first, even if small or likely rejected.
1. Next `CR-NNN`; create the CR file (template `change-request`). Client's words first, verbatim; then a clear restatement.
2. Type: `New feature` · `Change to existing` · `Removal` · `Bug / correction` · `Clarification` · `Non-functional`.
3. Status `Received`; add a row to `cr-log.md`.

### 3.2 Analyse
1. Search `/docs` for every affected ID: features, flows, rules, ACs, screens, entities, ADRs.
2. **Designed screens and tasks:** for each affected screen with a UI design status, and each task in `05-delivery/tasks/` that covers an affected feature, add a row to "Designed screens and tasks affected".
3. Fill new items, items to deprecate, and the effect on scope, effort, timeline, cost, risks and conflicts with rules or ADRs.
4. Status `Analysed`. Changelog: `- CR-NNN received: <title>.` under `Changed`.
5. Present the impact summary and ask: approve / reject / defer / needs info. Affected docs stay as they are until the user decides.

```
Received → Analysed → Approved → Implemented → Verified → Closed
                    ↘ Rejected · Deferred · Needs info → Analysed
```

### 3.3 Apply an approved CR
Order matters: the decision is committed before the spec changes, so the history shows what was agreed apart from how it was applied.

1. **Record the decision.** Status `Approved`, who and when, in the CR file and `cr-log.md`. Changelog: `- CR-NNN approved: <title>.`
2. **Commit the decision:** `CR-NNN approved: <title>` (CR file, cr-log, changelog only). Ask first unless the user said to always commit.
3. **Apply to the spec.** Make every change from the impact analysis; mark each changed item `Changed by CR-NNN` in its History. Deprecate removed items: `Removed by CR-NNN` / `Replaced by …`. Update screen inventory, scope overview, roadmap. A technical choice → ADR.
4. **Mark designed work.** Each affected screen's UI design and each affected task → `Needs update (CR-NNN)`.
5. Fill "Changes made"; status `Implemented`; update `cr-log.md`. Changelog: one `Changed` line pointing at the CR; bump the spec version (§2).
6. **Commit the spec change:** `CR-NNN applied: <title>`.
7. **Fix the design.** Screens marked `Needs update` → `project-ui-design` Fix mode, one at a time, each re-approved. Tasks marked `Needs update` → `project-tasks` re-planning.
8. When every affected screen and task is updated: CR `Verified`, then `Closed`; record it; commit.

**Done when** no item marked `Needs update (CR-NNN)` is left for this CR.

## 4. Convert an old changelog

For "convert my changelog" (old table format: `| Date | Type | Files | IDs | Summary | Ref |`):
1. Count the old rows. Copy the old file to `CHANGELOG-old.md` next to it.
2. Group rows by date (newest first). Map types: Added → Added, Changed/CR → Changed, Deprecated → Deprecated, Answered → Answered, Approved → Approved, Decision → Decided, Fix/Improvement → Fixed.
3. Rewrite each row as one line under §1 rules: keep every ID and the ref, cut the summary to its point, leave out the Files column. Rows that only repeat each other (e.g. "X in review" followed by "X approved" on the same day) may merge into one line that keeps all IDs.
4. Work out the spec versions from the approvals and CRs (§2) and add them to the day headings; set `README.md` → Spec version.
5. Report: old rows, new lines, merges made. The user checks the result, then deletes `CHANGELOG-old.md`.

**Done when** every ID in the old file appears in the new one.

## 5. "What changed since …"

For "what changed since <date / version / CR>": read `CHANGELOG.md` from the top down to that point and summarise by module, with the CR list. This is the source for client updates.
