# Project charter

One charter per project. It answers: what is this, where does it live, what may the assistant do, and how do we work?

## Seven fields

| Field | Question it answers |
| --- | --- |
| Role | What job does the assistant do here? (study partner, grader, analyst, editor) |
| Obsidian location | Where do notes for this project live? |
| Documents | Which files should be attached as context? |
| Skills | Which skills should be preferred? |
| Instructions | The few rules that shape every answer |
| Restrictions | What must never happen? |
| SOP | The usual steps, in order |

## Default restrictions (copy, then trim)

- Never send, post, publish or pay without explicit confirmation.
- No account numbers, IDs or secrets in files or chats.
- No fabricated facts or numbers; say when data is missing.
- Do not write inside the human's "My thoughts" blocks.
- Ask before adding dependencies or deleting anything.

## Example

```
Project: Research – Topic A
Role: Research analyst
Obsidian: Projects/Topic-A
Documents: proposal, meeting notes, key papers
Skills: deep-research
Instructions: Separate fact, estimate and judgment; cite sources with dates.
Restrictions: No sensitive data in chats.
SOP: 1 Clarify the question  2 Search  3 Synthesize  4 Save to Obsidian  5 List open questions
```

A CSV with the same columns lives in `examples/example-charters.csv`, so you can keep the whole portfolio in one spreadsheet.

## Master plus overrides

Put global rules once in `templates/MASTER.md`. Each charter then lists only what it overrides, for example "Override: may draft emails but never send." This keeps charters short and stops rules drifting apart.

## Optional dials

Three numbers from 1 to 10 at the top of a charter tune behavior without rewriting it: **Autonomy** (1 ask first, 10 act then report), **Verbosity**, **Formality**.

## End every SOP with a self-check

The last step is always: check the output against the restrictions and the pre-delivery checklist before handing it over.
