# pm-skills

Four skills for product managers who work with AI agents.

| Skill | What it does |
|---|---|
| `distill-my-taste` | Turns your review judgment into rules an agent can apply: principles, a kill list, tie-breakers. Tests them against your past calls. |
| `map-who-decides` | Maps the steps your work goes through and marks who has to decide at each one. |
| `decision-lanes` | Sorts a decision into one of four lanes by cost to undo and who it touches. |
| `qa-checklist-from-code` | Writes a QA checklist from what the code really does, checked against the spec. |

## Install

In Claude: download `pm-skills.plugin` from the repository root, open Plugins, choose Add, then Upload plugin.

In Claude Code:

```
/plugin install pm-skills --marketplace candicehou07/naomi-shares
```

## Use

After you add the plugin, describe the task or type `/` and pick a skill. For example:

- "Distill my taste from these 20 review comments."
- "Map who decides for the last feature we shipped."
- "Which lane is this: turn the new onboarding on for everyone?"
- "Write the QA checklist for this pull request."

The skills need no connectors. They work from what you paste or attach, and from tools you already have connected if you point to them.
