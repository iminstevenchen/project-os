# 0001: Additive migration

Date: 2026-11-30
Status: accepted

## Context
Reorganizing projects and notes can break links, lose chats, or overwrite instructions that already work.

## Decision
Migrate additively: rename (reversible), add folders and rules, mark merges with a prefix. Move, merge, archive or delete only after a human confirms and the contents have been moved by hand.

## Consequences
- Slower, but nothing is lost.
- Existing links and habits keep working during the migration.
- Merges stay visible as `Merge –` until finished.
