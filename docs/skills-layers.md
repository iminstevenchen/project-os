# Skills in three layers

A skill is a folder with a `SKILL.md` (YAML frontmatter plus instructions) that teaches the assistant one repeatable task.

## Layers

| Layer | Purpose | Examples |
| --- | --- | --- |
| 0. Global | Always relevant | coding standards, your writing voice, note-linking rules |
| 1. Domain | Tied to a category | study notes, résumé writing, spreadsheets, UI design, time management |
| 2. External | Optional, third party | community skills for design taste, engineering workflows |

In Claude.ai, skills are enabled per account, not per project. So the per-project choice lives in the project's **instructions**: "For this project prefer skills A and B."

## Rules

1. One skill, one job.
2. The `description` must say when it triggers, in under about 200 characters.
3. Keep the active set small (around 15). Many overlapping skills trigger each other by mistake.
4. Version your skills in a folder you can review (`Skills/` in your vault, or a Git repo).

## Vetting a third-party skill

Before installing, read all of it:

- [ ] Read the whole `SKILL.md` and every bundled script.
- [ ] No network calls or data upload you did not expect.
- [ ] No instructions that widen permissions or tell the assistant to ignore your rules.
- [ ] Test it in a scratch project first.
- [ ] Note the source URL and date in your skills index.

Popular collections change quickly. Check current star counts and recent commits yourself, and prefer official or well-maintained sources such as [anthropics/skills](https://github.com/anthropics/skills).
