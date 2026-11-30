---
name: "project-ui-design"
description: "Design the UI from the approved spec: agree a design system first, then design one screen at a time from its SCR doc as pages in one artifact, review and approve each, and fix approved designs. Use for 'design the UI', 'design system', 'next screen', a UI bug or 'change how SCR-… looks'."
---

# Project UI Design

Turns approved screen docs into approved screen designs, one at a time, all built from one design system so they map straight to code.

**First:** load `project-docs-system`. Read `README.md`, `03-design/screen-inventory.md`, `03-design/navigation-map.md`, `03-design/shared-components.md`, `04-constraints.md` and any stack ADR.
**Gate:** Phase **Spec approved** (docs-system §3), which includes the stack ADRs. If not met, list what's missing and ask whether to start anyway. Fix mode (§4) has no gate.
**Tools:** design in an **artifact** (load `artifact-design` and, if available, `frontend-design` before writing a page). If the user names another tool (Figma, code), use it with the same steps.

```
1. Design system  →  approved  →  2. Screens, one at a time  →  all MVP approved  →  project-tasks
                                   4. Fix mode: any approved screen, any time
```

**Resuming:** `design-system.md` exists → read it and the inventory's `UI design` column, say where things stand, and continue at the first screen that isn't approved.

---

## 1. Design system

1. **Design system questions** (ask in one or two rounds with AskUserQuestion, recommended answer first; use option previews to show colour swatches, type samples or layout sketches side by side):
   - Component library: taken from the stack ADR (e.g. shadcn/ui + Tailwind); ask only if no ADR settles it
   - Colour base and brand colour (none yet → the library's neutral default)
   - Theme: light / dark / both for the MVP
   - Font and number font (money, quantities, codes)
   - Platforms and breakpoints (desktop width + phone width from `04-constraints`)
   - Domain colours the spec needs (statuses from entity lifecycles, warnings)
   - Look and feel: dense or roomy, borders or shadows, icon set
   - Shared layouts: app shell (sidebar / top bar / bottom nav on phone), auth pages, list → detail, forms in pages or side sheets
2. Record the choices in an ADR (`adr` template): "Design system and UI design workflow".
3. Create `03-design/design-system.md` (template `design-system`): foundations, components (one per item in `shared-components.md` + what the screens need), the screen order.
4. Create **one artifact** named `<Project> UI`. Its first page is "Design system": colours (with token names), type scale, spacing, radius, and every component in all its states. Use the library's token names exactly, so the design maps 1:1 to code.
5. Link the artifact from `design-system.md` and the ADR. Ask the user to review. Apply feedback until they approve.
6. Set `design-system.md` `✅ Approved`; record it (`project-changelog`); Phase → `UI design`; offer a commit.

**Done when** every component in the screens' docs has a design-system entry and the user approved the page.

## 2. Screens, one at a time

**Order:** the navigation map's main path first (login → onboarding → home → the core action's screens), then the remaining modules in roadmap build order. Write the order into `design-system.md` → "UI design order".

For each screen:
1. Read its `SCR-` file, including its acceptance criteria, and every ID it links (features, flows, rules, entities).
2. Gaps that block the design (missing field, unclear action, missing state) → ask the user. An answer that changes the approved screen doc is a CR (`project-changelog`).
3. Add the screen to its module's page `M-NN <Module>` in the same artifact (create the page if missing), stacked below the module's other screens under an `SCR-NNN <Name>` title, using only design-system tokens and components:
   - Desktop and phone frames
   - Every state from the doc: loading, empty, error, success, no permission, and validation errors
   - Real-looking sample data from the domain (the client's products, names, amounts)
4. A component or token the screen needs that isn't in the design system → add it to the design system page and `design-system.md` first, then use it.
5. Set the screen's **UI design** to `In review` (screen file + inventory) with the link. Record it; offer a commit.
6. User reviews → fix → repeat. On approval: `✅ Approved`, a History row in the screen file, record it, offer a commit (`SCR-NNN UI approved; SCR-MMM UI in review`), and start the next screen.

Keep one screen in review at a time. A problem found in an already approved screen while designing a later one → Fix mode (§4) after the current screen is approved.

**Done when** every MVP screen in the inventory has UI design `✅ Approved`.

## 3. Finish

1. Record `- UI design complete: design system + N screens approved.`; offer a commit.
2. Report: screens approved, components added along the way, any CRs raised.
3. Next step: *"Run `project-tasks` to turn the spec and designs into build tasks."*

## 4. Fix mode

For a problem or change in an approved design ("the login UI is wrong: image left, form right"), and for a change request's design step (`project-changelog` §3.2).

**Show first, write after:** the canvas changes first; the user approves what they see; then the changelog line, which the user reviews; only then the docs.

1. **Classify** (`project-docs-system` §4.12) and say it in one line. A feature, field, action, state or rule changes → it is also a CR: record it quietly (`project-changelog` §3.1) and keep going here. The design comes first either way.
2. **Find what else it touches.** Does the same layout, component or token appear on other screens (e.g. login and signup share an auth layout)? Ask: *"Apply to SCR-004 too?"*
3. **Fix** the artifact page(s). A change to a shared component or token → change it on the design system page first, then on every screen that uses it. Unsure which way to go → put 2–3 options on the canvas and let the user pick; remove the ones not picked.
4. Screen(s) → UI design `In review`; the user reviews on the canvas → fix again or approve.
5. **After approval, the changelog.** Does the change decide something the docs don't hold yet?
   - **No** (a mistake fixed, spacing, alignment, polish, matching what's already decided) → nothing to write. The artifact's version history is the record. Screen → `✅ Approved`.
   - **Yes** (a new element, layout pattern or component, a rule for many screens, or a CR) → write the changelog line(s) (`project-changelog` §1; a CR: §3.3), show them, and let the user review them.
6. **Changelog agreed, then the docs:** the screen's "Content shown", the component/rule in `design-system.md`, or the CR's spec changes (`project-changelog` §3.4). Screen → `✅ Approved`, History row.
7. Tasks exist for the screen (`05-delivery/tasks/`) and the change alters what must be built → the task → `Needs update`; re-plan it with `project-tasks`.
8. Offer one commit when files changed: `SCR-001 UI fix: <what>` (or `CR-NNN: <title>`).
