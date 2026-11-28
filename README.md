# skills

Claude Code skills for running software projects from a rough idea to a reviewed, traceable spec, and later through building and delivering it.

The repo is a [Claude Code plugin marketplace](https://docs.claude.com/en/docs/claude-code/plugins). Each folder in `plugins/` is a plugin you can install on its own.

| Plugin | What it does |
|--------|--------------|
| [`project-docs`](plugins/project-docs) | Interviews you about a new project, generates a full module-based spec with stable IDs, then runs the review loop: open questions, approvals, audits and client change requests. |

## Install

In Claude Code:

```
/plugin marketplace add brijeshmarch16/skills
/plugin install project-docs@brijeshmarch16-skills
```

Restart Claude Code (or run `/reload-plugins`) and the skills are available as `project-docs:project-kickoff`, `project-docs:project-docs-review` and `project-docs:project-docs-system`.

To update later:

```
/plugin marketplace update brijeshmarch16-skills
```

## project-docs

A markdown documentation system for planning software projects **before and during system design**. It scales from small apps to 50+ screens. Every item has a permanent ID and links to the items it affects, and every client request and change is recorded.

### The three skills

| Skill | Use when | What happens |
|-------|----------|--------------|
| `project-kickoff` | You say "new project" or explain an idea | **Intake:** captures your explanation verbatim, asks rounds of 3–5 questions, writes a one-page `understanding.md` for you to confirm. **Generate:** builds the full draft spec with assumptions and open questions marked. |
| `project-docs-review` | You continue working on the docs | Modes: answer open questions, review a module, approve, audit for gaps, show status, improve the docs system from feedback. |
| `project-docs-system` | Loaded by the other two | The core rules: folder structure, ID scheme, statuses, templates, change-request process, audit checklist. |

### What it generates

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

### Principles

- **Everything has an ID.** For example `M-06` module, `F-06-03` feature, `BR-06-02` rule, `AC-F-06-03-01` acceptance criterion, `SCR-101` screen and `Q-031` open question. IDs are never reused. Removed items become `Deprecated`.
- **Nothing is invented.** If something is unknown it's marked `TBD`. If it's a guess it's marked `Assumption`. Either way it gets an open question with suggested answers.
- **Approved items are protected.** Changing them requires a change request with an impact analysis.
- **Progress lives in files, not chat.** Any new session can continue from `docs/` alone.
- **The system improves itself.** Friction you hit is logged as `SF-` feedback, and "improve the docs system" turns that feedback into skill edits.

### Typical session

```
> I want to build a quotation app for traders…        → project-kickoff (intake → generate)
> ask me open questions                                → project-docs-review, Questions mode
> review M-03                                          → Review mode
> approve M-03                                         → Approve mode
> the client wants GST on the PDF now                  → change request CR-001 + impact analysis
> where are we?                                        → Status mode
```

## Developing these skills

To edit the skills and try them on a real project without pushing each time, add your local clone as the marketplace:

```
/plugin marketplace add ~/path/to/skills
/plugin install project-docs@brijeshmarch16-skills
```

Edit `plugins/project-docs/skills/*/SKILL.md`, then run `/reload-plugins`. Commit and push when a change has proven itself.

## Roadmap

- `docs-lint`: scripted quality gates (spec consistency, ready-to-build checks)
- Build skill: one approved feature → tests named after its AC IDs → implementation → `Verified`
