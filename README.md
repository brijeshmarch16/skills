# skills

Claude Code skills that help you plan a software project. You explain your idea, and Claude turns it into a clear spec you can review, approve and change over time.

All the skills come in one Claude Code plugin called `brijeshmarch16-skills`. The skills are grouped in folders by topic. Right now there is one topic, [`planning`](skills/planning).

You tell Claude about the app you want to build. Claude asks you some questions, then writes the plan for the app: what it does, who uses it, and what each screen shows.

After that, you go through the plan with Claude one part at a time. You answer the questions Claude still has and fix anything that is wrong. When a part looks right, you approve it.

If your client asks for a change later, Claude writes it down first and shows you which parts of the plan it affects. Nothing changes until you say yes.

## Install

Run this in Claude Code:

```
/plugin install brijeshmarch16-skills --marketplace brijeshmarch16/skills
```

On an older Claude Code, use two steps instead:

```
/plugin marketplace add brijeshmarch16/skills
/plugin install brijeshmarch16-skills@brijeshmarch16
```

Then restart Claude Code or run `/reload-plugins`. You get these skills:

- `brijeshmarch16-skills:project-kickoff`
- `brijeshmarch16-skills:project-docs-review`
- `brijeshmarch16-skills:project-docs-system`

To get the latest version later:

```
/plugin marketplace update brijeshmarch16
```

## Planning skills

These skills keep your project plan in markdown files inside a `docs/` folder. Use it before you start building and while you build. It works for a small app and for a big one with 50 or more screens.

Each item in the plan has its own ID, and items point to each other by ID. Every client request and every change is written down.

### The three skills

| Skill | When to use it | What it does |
|-------|----------------|--------------|
| `project-kickoff` | You start a new project or explain a new idea | First it saves your words as you wrote them and asks a few questions at a time. Then it writes a one-page summary for you to check. After you agree, it writes the full first draft of the spec and lists what is still unclear. |
| `project-docs-review` | You come back to work on the docs | It asks open questions, reviews one module at a time, approves parts you are happy with, checks for gaps, shows where things stand, and updates the skills from your feedback. |
| `project-docs-system` | The other two load it for you | It holds the rules: folder layout, IDs, statuses, templates, the change request process and the gap checklist. |

### What it creates

```
docs/
  README.md              index, doc status, next steps
  CHANGELOG.md           every change, newest first
  open-questions.md      single register of all open questions
  _intake/               verbatim intake sessions + files the client sent
  _meta/                 feedback for improving the docs system itself
  00-project/            problem, users & roles, scope, constraints, integrations, glossary
  01-data/               data model + one file per entity
  02-modules/M-NN-*/     per module: features, flows, rules, acceptance criteria, screens
  03-design/             screen inventory, navigation map, shared components
  04-decisions/          ADRs
  05-delivery/           roadmap, release checklist
  06-change-requests/    CR log + one file per client request
```

### How it works

Every item has an ID. For example, `M-06` is a module, `F-06-03` a feature, `BR-06-02` a business rule, `AC-F-06-03-01` an acceptance test, `SCR-101` a screen and `Q-031` an open question. An ID is never used twice. If you remove an item, it is marked `Deprecated` instead of being deleted.

Claude does not guess. If it doesn't know something, it writes `TBD`. If it makes a guess, it marks it `Assumption`. Both get an open question with suggested answers for you to pick from.

Once you approve a part, Claude can't change it quietly. A change needs a change request that lists everything it affects.

All progress is saved in the files. You can close the chat and continue in a new session from `docs/` alone.

The skills learn from use. When something in the process is missing or annoying, Claude writes it down as feedback. Later, you can ask it to "improve the docs system" and it turns that feedback into edits to the skills.

### Example session

```
> I want to build a quotation app for traders…        → project-kickoff (intake → generate)
> ask me open questions                                → project-docs-review, Questions mode
> review M-03                                          → Review mode
> approve M-03                                         → Approve mode
> the client wants GST on the PDF now                  → change request CR-001 + impact analysis
> where are we?                                        → Status mode
```

## Working on these skills

If you want to change the skills and try them on a real project without pushing every time, add your local copy as the marketplace:

```
/plugin marketplace add ~/path/to/skills
/plugin install brijeshmarch16-skills@brijeshmarch16
```

Edit `skills/planning/*/SKILL.md`, then run `/reload-plugins`. Commit and push once a change works well.

## Planned

- `docs-lint`: a script that checks the docs for broken IDs and missing tests, and tells you which features are ready to build.
- A build skill: takes one approved feature, writes tests named after its acceptance test IDs, builds it, and marks it `Verified`.
