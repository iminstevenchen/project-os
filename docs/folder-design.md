# Folder design (PARA-lite)

Goal: every project has exactly one home in your notes, without renaming what you already have.

## Principle

Map PARA (Projects, Areas, Resources, Archive) **onto your existing folder names** instead of renaming them. Renaming breaks links and habits; mapping costs nothing.

## Suggested vault layout

```
vault/
├─ CLAUDE.md          rules the assistant reads first
├─ 00 Inbox/          AI drafts waiting for your links and thoughts
├─ <Personal area>/   Background, Health, Schedule, Self-improvement
├─ <School area>/     one folder per course, plus TA/ and Lab/
├─ Projects/          one subfolder per active project
├─ Career/            Job-Search, Networking, Company-Research, Portfolio
├─ Finance/           investing notes, bookkeeping notes
├─ Resources/         Skills, Technical notes, Guidelines
└─ Archive/           finished or paused work
```

Keep the tree shallow. Deep nesting costs the assistant tokens on path lookup and makes notes harder for you to find.

## Three-way mapping

| Claude project | Obsidian folder | Local folder |
| --- | --- | --- |
| Academics – Course Notes | School area / course | School documents folder |
| Research – Topic | Projects/Topic | Lab or project folder |
| Career – Job Search | Career/Job-Search | Job documents folder |

Write the Obsidian path at the top of each project's instructions so the assistant never has to guess.

## Note conventions

- Frontmatter: `tags`, `created`, `updated`.
- File names: `YYYY-MM-DD title` for dated notes, plain titles for evergreen notes.
- A clearly marked "My thoughts" block that only the human writes in.
- AI output lands in `00 Inbox/` first.
