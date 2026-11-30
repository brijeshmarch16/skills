# skills

Engineering skills that help you plan a software project from idea to production.
## Install

```
claude plugin marketplace add brijeshmarch16/skills
claude plugin install brijeshmarch16-skills@brijeshmarch16
```

To update later: `claude plugin marketplace update brijeshmarch16`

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

## Develop locally

```
/plugin marketplace add ~/path/to/skills
/plugin install brijeshmarch16-skills@brijeshmarch16
```

Edit `skills/*/SKILL.md`, then run `/reload-plugins`.
