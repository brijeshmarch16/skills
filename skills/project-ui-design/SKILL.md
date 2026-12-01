---
name: "project-ui-design"
description: "Design the UI from the approved spec: agree a design system first, then design one screen at a time from its SCR doc as pages in one artifact, review and approve each, and fix approved designs. Use for 'design the UI', 'design system', 'next screen', a UI bug or 'change how SCR-… looks'."
---

# Project UI Design

Turns approved screen docs into approved screen designs, one at a time, all built from one design system so they map straight to code.

**Pick the path:**
- Building the UI (design system, next screen) → §1 → §2 → §3
- Changing an approved design (a UI bug, a tweak, a change request's design step) → §4

```
1. Design system  →  approved  →  2. Screens, one at a time  →  all MVP approved  →  3. Finish  →  project-tasks
                                   4. Fix mode: any approved screen, any time
```

## Before you start

- **Load** `project-docs-system`. Read `README.md`, `03-design/screen-inventory.md`, `03-design/navigation-map.md`, `03-design/shared-components.md`, `04-constraints.md` and every stack ADR.
- **Gate:** Phase **Spec approved** (docs-system §3), stack ADRs included. Not met → list what's missing and ask whether to start anyway. Fix mode has no gate.
- **Tool:** an **artifact** (load `artifact-design` and, if available, `frontend-design` before writing a page). The user names another tool (Figma, code) → use it with the same steps.
- **Resuming:** `design-system.md` exists → read it and the inventory's `UI design` column, say where things stand in one line, and continue at the first screen that isn't `✅ Approved`.

## Recording

Every step below that says **record** means all of these, in this order:

| What | Where |
|---|---|
| Screen status: `In review` (with the artifact link) or `✅ Approved` | the screen's `SCR-` file and the inventory's `UI design` column |
| History row, on approval only | the screen's `SCR-` file |
| Changelog line | `project-changelog` §1 |
| Offer one commit | messages below |

Commit messages: `Design system approved` · `SCR-NN-NNN UI approved; SCR-NN-MMM UI in review` · `SCR-NN-NNN UI fix: <what>` · `CR-NNN: <title>`.

---

## 1. Design system

1. **Ask** in one or two rounds with AskUserQuestion, recommended answer first; use option previews for colour swatches, type samples and layout sketches:
   - Component library: from the stack ADR (e.g. shadcn/ui + Tailwind); ask only if no ADR settles it
   - Colour base and brand colour (none yet → the library's neutral default)
   - Theme: light / dark / both for the MVP
   - Font and number font (money, quantities, codes)
   - Platforms and breakpoints (desktop and phone widths from `04-constraints`)
   - Domain colours the spec needs (statuses from entity lifecycles, warnings)
   - Look and feel: dense or roomy, borders or shadows, icon set
   - Shared layouts: app shell (sidebar / top bar / bottom nav on phone), auth pages, list → detail, forms in pages or side sheets
2. Record the choices in an ADR (`adr` template): "Design system and UI design workflow".
3. Create `03-design/design-system.md` (template `design-system`): foundations, and one component entry per item in `shared-components.md` plus what the screens need.
4. Create **one artifact** named `<Project> UI`. First page "Design system": colours (with token names), type scale, spacing, radius, and every component in all its states. Use the library's token names exactly, so the design maps 1:1 to code.
5. Link the artifact from `design-system.md` and the ADR. The user reviews; apply feedback until they approve.
6. `design-system.md` → `✅ Approved`; Phase → `UI design`; **record**.

**Done when** every component the screen docs use has a design-system entry and the user approved the page.

## 2. Screens, one at a time

**Order** (write it into `design-system.md` → "UI design order"): the navigation map's main path first (login → onboarding → home → the core action's screens), then the remaining modules in roadmap build order.

For each screen:
1. Read its `SCR-` file, including its acceptance criteria, and every ID it links (features, flows, rules, entities).
2. Gaps that block the design (missing field, unclear action, missing state) → ask the user. An answer that changes the approved screen doc is a CR (`project-changelog`).
3. Add the screen to its module's page `M-NN <Module>` in the same artifact (create the page if missing), below the module's other screens under an `SCR-NN-NNN <Name>` title, using only design-system tokens and components:
   - Desktop and phone frames
   - Exactly the states the screen doc lists, each in its own frame
   - Real-looking sample data from the domain (the client's products, names, amounts)
4. The screen needs a component or token the design system lacks → add it to the design system page and `design-system.md` first, then use it.
5. Screen → `In review`; **record**.
6. The user reviews → fix → repeat. Approved → `✅ Approved`; **record**; start the next screen.

**Review rules:**
- One screen in review at a time.
- An issue in an already approved screen, found by you or raised by the client as a CR, waits until the current screen is approved, then goes through Fix mode (§4). A CR that touches the screen in review is folded into its current review.

**Done when** every MVP screen in the inventory has UI design `✅ Approved`.

## 3. Finish

1. Changelog: `- UI design complete: design system + N screens approved.`; offer a commit.
2. Report: screens approved, components added along the way, CRs raised.
3. Next step: *"Run `project-tasks` to turn the spec and designs into build tasks."*

**Done when** the report is given and the user knows the next step.

## 4. Fix mode

For a problem or change in an approved design ("the login UI is wrong: image left, form right"), and for a change request's design step (`project-changelog` §3.2).

**Show first, write after:** the canvas changes first and the user approves what they see; the docs change only after that.

1. **Classify** (`project-docs-system` §4.12) and say it in one line. A feature, field, action, state or rule changes → it is also a CR: record it quietly (`project-changelog` §3.1) and continue here.
2. **Find the blast radius.** Does the same layout, component or token appear on other screens (e.g. login and signup share an auth layout)? Ask: *"Apply to SCR-NN-NNN too?"*
3. **Fix the canvas.** A shared component or token → change it on the design system page first, then on every screen that uses it. Unsure which way to go → put 2–3 options on the canvas, let the user pick, remove the rest.
4. **Review.** Every changed screen → `In review`; they are reviewed together as one review. The user approves, asks for changes (back to 3) or rejects.
5. **Close out:**
   - **Rejected** → restore the previous version from the artifact history; screens → `✅ Approved`. A CR → `project-changelog` §3.2.3.
   - **Approved, nothing new decided** (a mistake fixed, spacing, alignment, polish, matching what's already decided) → screens → `✅ Approved`; the artifact's version history is the record; no changelog line.
   - **Approved, something new decided** (a new element, layout pattern or component, a rule for many screens, or a CR) → hand off to `project-changelog` §3.3–3.4: the user reviews the changelog lines, then the docs change (the screen's "Content shown", `design-system.md`, or the CR's spec changes). Screens → `✅ Approved`; **record**.
6. Tasks exist for a changed screen (`05-delivery/tasks/`) and the change alters what must be built → task → `Needs update`; re-plan with `project-tasks`.

**Done when** every changed screen is `✅ Approved` again, and a change that decided something has user-reviewed changelog lines and matching docs.
