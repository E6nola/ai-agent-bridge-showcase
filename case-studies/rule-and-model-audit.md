# Case Study: Agent Bridge Rule & Security Audit

## Context

When 9 desktop coding agents share a workspace over time, instructions quietly drift. New policies get added while older rules remain in skill docs or templates.

## What the Audit Caught

| # | Issue Found | Fix Applied |
|---|---|---|
| 1 | Global rule template contradicted a dedicated identity skill on naming in chat vs. formal docs | Aligned the master template so both agree on strict separation |
| 2 | Gateway skill doc listed outdated combo counts and a retired default model | Reconciled documentation against live read-only SQLite state |
| 3 | A hardcoded local API key existed inside a markdown skill doc | Removed the literal value and replaced it with a safe config reference |
| 4 | Design override skill could clash with the locked default UI system | Added an explicit scope guard limiting overrides to explicit user requests |

## Takeaway

Bad output is not always a model problem. Inspecting the exact instructions, live state, and permissions an agent reads fixes most recurring errors permanently.
