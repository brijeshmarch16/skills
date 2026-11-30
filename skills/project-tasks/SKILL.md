---
name: "project-tasks"
description: "Turn the approved spec, screen designs and ADRs into small, ordered build tasks in /docs/05-delivery/tasks, each with its features, acceptance criteria, screens, tables and server actions. Use for 'make tasks', 'plan the build', 'what do I build first', or to re-plan tasks after a change request."
---

# Project Tasks

Turns the finished spec and designs into tasks small enough to build, test and commit in one sitting. Each task carries everything a builder needs, so nothing has to be decided again while building.

**First:** load `project-docs-system`. Read `05-delivery/roadmap.md`, `04-decisions/` (stack ADRs), `01-data/` (entities), every module README and `rules.md`, the screen files (they hold the acceptance criteria), and `03-design/screen-inventory.md`.
**Gate:** Phase **UI design** finished: every MVP screen's UI design `✅ Approved`. If not met, list what's missing and ask whether to start anyway.

---

## 1. Slice

Make **vertical slices**: each task delivers one thing a user can do, through every layer (tables → server actions → screen → tests).

1. **T-001 is the skeleton:** app scaffold on the stack from the ADRs, design-system tokens and base components, database connection, auth, app shell and navigation, a deploy to a preview URL.
2. Then follow the roadmap build order. One task per Must feature, or per flow when a feature is big. Split until each task is **S** (≤ ½ day) or **M** (≤ 1 day); split an **L** again.
3. Shoulds and Coulds for this release come after all Musts of their module.

**Done when** every MVP Must feature and every one of its ACs is covered by exactly one task (an AC copied to several screens counts once), and every task depends only on earlier tasks.

## 2. Fill each task

One file per task: `05-delivery/tasks/T-NNN-<title>.md` (template `task`), status `To do`.
- **Features, ACs, rules**: the IDs it delivers.
- **Screens**: SCR IDs with the approved UI page link.
- **Tables**: the entities it creates or changes, with the fields from `01-data/entities/` it needs.
- **Server actions**: one line per read or write the screens need: name, input, who may call it (permission matrix in `02-users-roles.md`), rules it enforces.
- **Depends on** and **Size**.
- Anything the spec or ADRs leave open for this task → an open question (`Q-`) linked from the task, status `Blocked` until answered.

## 3. Review and finish

1. Fill the `## Tasks` table in `roadmap.md` and link each roadmap phase to its tasks.
2. Show the user the task list (ID · task · size · depends on) and the critical path. Apply changes.
3. On approval: Phase → `Ready to build`; record it (`project-changelog`): `- T-001–T-NNN: build tasks created.`; offer a commit.
4. Report: number of tasks by size, blocked tasks and their questions, the first 3 tasks to build.

## Re-planning after a change

A CR marks tasks `Needs update (CR-NNN)` (`project-changelog`). For each: rewrite its scope, ACs, tables and actions; status back to `To do`. New features get new tasks with the next free `T-` IDs. A task that turns out too big → split it into new IDs; the old one becomes `Deprecated — split into T-…`. Record and commit as above.
