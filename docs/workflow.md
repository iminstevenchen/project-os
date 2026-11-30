# Workflow: design, distribute, utilize

```mermaid
flowchart LR
  A[Audit projects] --> B[Classify and name]
  B --> C[Write charters]
  C --> D{Distribute}
  D --> E[Project instructions]
  D --> F[Notes vault: CLAUDE.md, Inbox, folders]
  D --> G[Skills library]
  D --> H[This repo: public method]
  E --> I[Utilize: daily loop]
  F --> I
  G --> I
  I --> J[Monthly review]
  J --> A
```

## Design

Audit, classify, merge, then write a seven-field charter per project. See `project-charter.md`.

## Distribute

Each artifact goes to one place and has one owner:

| Artifact | Lives in | Owner |
| --- | --- | --- |
| Role, rules, SOP | Project instructions | Human reviews, assistant drafts |
| Notes and conventions | Vault (`CLAUDE.md`, folders) | Human |
| Skills | Skills folder / Git | Human vets, assistant drafts |
| The method itself | This repository | Human |

## Utilize

**Daily loop:** ask in the right project, get a draft, let it land in `00 Inbox/`, add links and your own thoughts, then file it.

**Monthly loop:** run `REVIEW.md`, update the charters and record the change in the revision log.

**Reference rule:** when designing a new project, skill or folder, start from this repository first, then deviate only with a reason you can write down.
