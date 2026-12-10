# skills

Engineering skills that help you plan a software project from idea to production.
## Install

```
claude plugin marketplace add brijeshmarch16/skills
claude plugin install brijeshmarch16-skills@brijeshmarch16
```

To update later, refresh the marketplace, then update the plugin and restart Claude Code:

```
claude plugin marketplace update brijeshmarch16
claude plugin update brijeshmarch16-skills@brijeshmarch16
```

If you installed with `--scope project`, add that flag to the update command and run it from the folder where you installed it.

## Skills

```
kickoff → docs-review → ui-design → tasks
```

| Skill | Use it to |
|-------|-----------|
| `project-kickoff` | Explain a new idea and get a first draft of the spec |
| `project-docs-review` | Answer open questions, pick the stack, review and approve the spec |
| `project-ui-design` | Set up the design system, design each screen, fix designs |
| `project-tasks` | Split the approved spec and designs into build tasks |
| `project-changelog` | Record a change request and apply it to the spec and designs |

`project-docs-system` holds the shared rules and templates. The other skills load it for you.

## What you get

A `/docs` folder in your repo. It is plain markdown, so any session can pick up where the last one stopped.

```
docs/
  open-questions.md          every unanswered question, one list
  CHANGELOG.md               every change to the spec, newest first
  00-project/                problem, users, scope, constraints, glossary
  01-data/entities/          one file per table
  02-modules/M-01-auth/
    flows.md                 step-by-step user flows
    rules.md                 business rules
    screens/SCR-01-001.md    one file per screen, with its acceptance criteria
  03-design/                 design system
  04-decisions/              ADR-001 stack, ADR-002 auth, one reason per tool
  06-change-requests/        client requests, in their own words
```

Every item has a permanent ID (feature, rule, screen, question, change request) and links to what it affects. Nothing is guessed: an unknown becomes an open question, and an approved item changes only through a change request.

## Develop locally

```
/plugin marketplace add ~/path/to/skills
/plugin install brijeshmarch16-skills@brijeshmarch16
```

Edit `skills/*/SKILL.md`, then run `/reload-plugins`.
