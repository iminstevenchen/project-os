# Project OS

A small, opinionated method for organizing AI projects, notes and skills, so that **every project has a home, the right documents, the right skills, an agent role, restrictions and an SOP.**

Built around Claude projects + an Obsidian vault + local folders. The ideas carry over to any AI assistant and any notes app.

[繁體中文說明](README.zh-TW.md)

## Portfolio

This repository is also my portfolio piece on **how I design, distribute and use an AI workflow.** Start with [`docs/case-study.md`](docs/case-study.md) for the story, then [`docs/workflow.md`](docs/workflow.md) for the system. It shows systems thinking, safety-by-default design, and documentation treated as a product.

Author: [@iminstevenchen](https://github.com/iminstevenchen)

## The five rules

1. **One project, one home.** A Claude project, its Obsidian folder and its local folder share the same name.
2. **Name by `Category – Topic`.** Pick categories from a short fixed list (Academics, Teaching, Research, Internship, Builds, Career, Finance, Design, Life, Tools). Sidebars then sort themselves.
3. **Merge before you multiply.** One purpose per project. Mark duplicates `Merge –`, park unknowns as `TBD –`, decide later.
4. **Every project has a charter.** Seven fields: role, Obsidian location, documents, skills, instructions, restrictions, SOP.
5. **Additive migration, human decides.** AI drafts and files into an Inbox; you add the links and write the "my thoughts" part. Archive, never delete.

## What is in this repo

| Path | What it is |
| --- | --- |
| `docs/folder-design.md` | A PARA-lite vault layout that keeps your existing folder names |
| `docs/skills-layers.md` | Three layers of skills, plus a checklist for vetting third-party skills |
| `docs/project-charter.md` | The seven-field charter and sensible default restrictions |
| `docs/migration-checklist.md` | A safe, non-destructive order of work |
| `templates/CLAUDE.md` | Rules file for the root of your vault |
| `templates/project-instructions.md` | Paste-ready project instructions |
| `docs/case-study.md` | Portfolio case study: problem, approach, decisions, results |
| `docs/workflow.md` | Design, distribute, utilize (with a diagram) |
| `docs/patterns-from-top-skills.md` | Ideas borrowed from popular skill repos, with credit |
| `docs/decisions/` | Short decision records |
| `templates/MASTER.md` | Global rules that charters override |
| `skills/project-os/SKILL.md` | A skill that runs the whole method for you |
| `examples/example-charters.csv` | Generic example charters |
| `REVIEW.md` | Monthly review checklist and revision log |

## Quick start

1. Read `docs/migration-checklist.md` and back up your vault.
2. List your projects, then classify them with the category list above.
3. Rename projects (this is reversible), mark merges, then fill one charter per project using `docs/project-charter.md`.
4. Copy `templates/CLAUDE.md` to your vault root and edit it.
5. Optional: install `skills/project-os` so your assistant can repeat the audit.

## Safety defaults

- Nothing is sent, posted or paid for without your explicit confirmation.
- No account numbers, IDs or real personal data inside project files.
- Third-party skills are read in full before they are installed.
- Files are moved to `Archive/`, not deleted.

## References and inspiration

- [anthropics/skills](https://github.com/anthropics/skills): the official Agent Skills examples and spec.
- [heyitsnoah/claudesidian](https://github.com/heyitsnoah/claudesidian): a Claude Code + Obsidian starter using PARA.
- [mattpocock/skills](https://github.com/mattpocock/skills), [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), [Leonxlnx/taste-skill](https://github.com/leonxlnx/taste-skill): popular skill repos whose patterns informed this one. See `docs/patterns-from-top-skills.md`.

I read their READMEs and listings, not every source file. Star counts change often, so check them yourself.

## Contributing

Issues and pull requests are welcome. Keep examples generic and free of personal data. Record changes in `CHANGELOG.md`.

## License

MIT, see `LICENSE`.
