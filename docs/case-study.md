# Case study: reorganizing an AI workspace

*A portfolio piece showing how I design, distribute and use an AI workflow.*

## Problem

An AI workspace grows by accident. Over a few months it had 29 projects with inconsistent names, several overlapping purposes, unnamed or mislabeled projects, and no clear link between each project, its notes folder and its files. Rules, skills and safety limits lived in my head, not in the projects.

## Goal

Every project should have a home, the right documents, the right skills, an assistant role, restrictions and an SOP, and I should be able to review and revise the whole system whenever I want.

## Approach

1. **Audit before judging.** I read each project's page, not just its name. Names misled me at least once: a project I assumed was about one topic was really a general-purpose template. Lesson: read first, classify second.
2. **Fixed vocabulary.** Ten categories and one naming pattern, `Category – Topic`, so the sidebar sorts itself and anyone can guess where a project belongs.
3. **Merge before multiply.** Five duplicates were flagged `Merge –`, one unknown was parked as `TBD –`. Nothing was deleted.
4. **Charter per project.** Seven fields (role, Obsidian location, documents, skills, instructions, restrictions, SOP) in one spreadsheet, so the portfolio of projects is reviewable at a glance.
5. **Additive migration.** Add folders and rules; move nothing. AI drafts into an Inbox; a human adds links and writes the "my thoughts" part.
6. **Skills in layers.** Global, domain and external, with a vetting checklist for third-party skills.

## Decisions and trade-offs

| Decision | Why | Trade-off |
| --- | --- | --- |
| Map PARA onto existing folder names | Keeps links and habits intact | The tree is less "pure" than a fresh PARA |
| English `Category – Topic` names | Portable, sortable, shareable | Loses some native-language nuance |
| Skills chosen via project instructions | Skills are account-wide in Claude.ai | Preference is advisory, not enforced |
| Merges marked, not executed | Chats and files must be moved by hand first | Takes longer, avoids data loss |

## Results

- 29 projects audited; 28 renamed to a consistent pattern, 1 new project created for a missing area.
- 5 merges identified, which takes 29 down to 24 plus the new one.
- A charter for every project, kept in a single reviewable table.
- A reusable skill (`project-os`) that repeats the audit, and a monthly review checklist.

## What this shows

- Systems thinking applied to personal and team knowledge work.
- Safety-by-default design: confirmation before sending or paying, no personal data in shared files, archive instead of delete.
- Documentation as a product: templates, checklists, and a revision log so the method can improve.

## What I would do next

- Link each project to its local folder and finish the chat audit.
- Add a small script that checks the three-way name match (project, notes folder, local folder).
- Collect feedback from other users and fold it into `CHANGELOG.md`.
