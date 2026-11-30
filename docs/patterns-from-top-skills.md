# Patterns borrowed from popular skill repos

I read the public READMEs and listings of these repos and kept the **ideas**, not the text. Nothing here is copied; all wording is my own. Check each repo's license before reusing anything from it.

Sources: [anthropics/skills](https://github.com/anthropics/skills), [mattpocock/skills](https://github.com/mattpocock/skills), [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), [Leonxlnx/taste-skill](https://github.com/leonxlnx/taste-skill).

| Pattern | Seen in | How Project OS uses it |
| --- | --- | --- |
| One folder per skill, with a `SKILL.md` (YAML frontmatter + instructions) | anthropics/skills | `skills/project-os/` follows the same shape |
| Small, composable skills you copy and make your own | mattpocock/skills | Skills stay small; you own and edit your copies |
| Grouped by category, not one flat pile | mattpocock/skills | Same fixed categories for projects and skills |
| Choose one install style (read-only plugin or editable copy), never both, or you get every skill twice | mattpocock/skills | `docs/skills-layers.md`: pick one source per skill |
| A setup step that configures the skills for a given repo | mattpocock/skills | `project-os` begins with a short audit, then writes charters |
| Interview until decisions are resolved | mattpocock/skills | Ask at most two clarifying questions, then act on stated assumptions |
| Record design decisions as short notes | mattpocock/skills | `docs/decisions/` holds ADR-style notes |
| Master file plus per-page overrides | ui-ux-pro-max-skill | `templates/MASTER.md` holds global rules; each project charter overrides only what differs |
| Keep `SKILL.md` short; move big tables and checklists into referenced files | ui-ux-pro-max-skill (review feedback) | `skills/project-os/references/` |
| A pre-delivery checklist | ui-ux-pro-max-skill | `references/pre-delivery-checklist.md` |
| A "judgment layer": check your own output against principles before shipping | taste-skill family | Every SOP ends with a self-check step |
| A few numeric dials at the top of a skill | taste-skill | Optional charter dials (see `project-charter.md`) |
| Anti-slop rules: no placeholders, no half-finished output | taste-skill | Default restriction: deliver complete output or say what is missing |
| Keep the previous version available when you rewrite a skill | taste-skill (v1 kept next to v2) | Version note in `CHANGELOG.md`; never overwrite without a diff |

## What I deliberately did not take

- Large bundled databases or scripts. Project OS stays plain Markdown so it is easy to read and audit.
- Anything that installs files you have not reviewed.
