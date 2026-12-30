# naomi-shares

Things I share in public. By [@naotouto7](https://x.com/naotouto7).

## pm-skills

Four skills for product managers who work with AI agents. They are the practices I use to decide where my attention goes once building is cheap.

| Skill | What it does |
|---|---|
| `distill-my-taste` | Turns your review judgment into rules an agent can apply: principles, a kill list, tie-breakers. Tests them against your past calls. |
| `map-who-decides` | Maps the steps your work goes through and marks who has to decide at each one. |
| `decision-lanes` | Sorts a decision into one of four lanes by cost to undo and who it touches. |
| `qa-checklist-from-code` | Writes a QA checklist from what the code really does, checked against the spec. |

### Install in Claude

1. Download [`pm-skills.plugin`](https://github.com/candicehou07/naomi-shares/raw/main/pm-skills.plugin).
2. In Claude, open Plugins, choose Add, then Upload plugin, and pick the file.
3. Turn the plugin on.

### Install in Claude Code

```
/plugin install pm-skills --marketplace candicehou07/naomi-shares
```

### One skill only

Zip its folder under [`pm-skills/skills`](pm-skills/skills) and upload that zip in Claude the same way as the plugin.

Only add plugins from sources you trust. Each skill here is a plain text file you can read first.

### Use

Describe the task, or type `/` and pick a skill:

- "Distill my taste from these 20 review comments."
- "Map who decides for the last feature we shipped."
- "Which lane is this: turn the new onboarding on for everyone?"
- "Write the QA checklist for this pull request."
