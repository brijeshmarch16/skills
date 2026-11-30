---
name: "project-changelog"
description: "Record changes to the /docs spec: write CHANGELOG.md entries, bump the spec version, and run client change requests (record verbatim, design first, user approves the design, user reviews the changelog, then update the spec). Use when the client or user asks to change, add or remove something, when another project-* skill records a change, or for 'convert my changelog' / 'what changed since …'."
---

# Project Changelog & Change Requests

Every change to the spec is recorded once, in the right place, in a form someone can read months later.

A **design fix** (only how a screen looks changes) isn't a CR: it goes to `project-ui-design` Fix mode. It follows the same order: design, user approves, changelog line reviewed, then any doc update. Unsure which kind? `project-docs-system` §4.12.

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

The user approves what they **see**, then what they **read**, in that order:

```
1 Record → 2 Design → 3 User approves the design → 4 Changelog → 5 User reviews the changelog → 6 Update the spec → 7 Commit
```

Never ask the user to approve a written impact analysis, or to read spec files, before they have seen the design. A change with nothing to see (a rule, limit, role or data change with no screen change) skips 2–3 and starts at 4.

### 3.1 Record (quietly, before changing anything else)
1. Next `CR-NNN`; create the CR file (template `change-request`). Client's words first, verbatim; then a clear restatement.
2. Type: `New feature` · `Change to existing` · `Removal` · `Bug / correction` · `Clarification` · `Non-functional`.
3. Status `Received`; add a row to `cr-log.md`.
4. Check the impact for yourself: search `/docs` for every affected ID (features, flows, rules, ACs, screens, entities, ADRs, tasks) and fill the CR's impact tables. Don't present them. Tell the user only a real surprise, in one line (another screen changes too, a rule conflicts, built tasks must be redone).

### 3.2 Design first
1. Every affected screen → `project-ui-design` Fix mode: change the artifact (desktop, phone, every state). Unsure which way to go → show 2–3 options on the canvas and let the user pick.
2. Status `Designed`. Tell the user what changed on the canvas, with links, and ask them to approve it there.
3. They ask for changes → fix and show again. They reject → put the design back; status `Rejected`; changelog `- CR-NNN rejected: <title>.`

### 3.3 Changelog, reviewed by the user
1. Design approved → status `Approved` (who, when, their words) in the CR file and `cr-log.md`.
2. Write the changelog lines this CR will add (§1 rules): what changes in the spec, in plain words, IDs first. One line per unit of work, for example:
   - `- CR-005 approved: onboarding is a form only; the header preview stays in Settings.`
   - `- SCR-002, FL-01-03: header preview removed; Log out moves under the form (CR-005).`
3. Show the lines and ask the user to review them. Fix them until they agree. This is the user's last check before the spec changes, so the lines must say everything the spec edit will do.

### 3.4 Update the spec
1. Make exactly the changes the reviewed lines describe; mark each changed item `Changed by CR-NNN` in its History. Deprecate removed items: `Removed by CR-NNN` / `Replaced by …`. Update screen inventory, scope overview, roadmap. A technical choice → ADR.
2. Screens redesigned in 3.2 → UI design `✅ Approved`, History row `UI updated for CR-NNN`. Tasks that cover a changed feature → `Needs update (CR-NNN)` → `project-tasks` re-planning.
3. Fill "Changes made"; status `Implemented` (`Closed` when no task is left to re-plan); update `cr-log.md`. Add the reviewed lines to `CHANGELOG.md`; bump the spec version (§2).
4. **Commit once:** `CR-NNN: <title>` (CR file, cr-log, changelog, spec). Stage only this CR's changes. Ask first unless the user said to always commit.

```
Received → Designed → Approved → Implemented → Closed
   ↘ (nothing to see) → Approved after the changelog review
   ↘ Rejected · Deferred · Needs info
```

**Done when** the spec matches the approved design and the reviewed changelog lines, and no item marked `Needs update (CR-NNN)` is left for this CR.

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
