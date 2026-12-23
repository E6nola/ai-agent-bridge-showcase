# Case Study: Rule, Model, and Security Audit

## Context

When multiple agents share a workspace for months, instructions quietly diverge. New policies are appended while old ones remain in skill descriptions or templates.

## What the Audit Caught

| # | Issue Found | Fix Applied |
|---|---|---|
| 1 | Global rule template contradicted a dedicated identity skill on naming in chat vs. academic docs | Aligned the master template so both agree on strict separation |
| 2 | Gateway skill doc listed outdated combo counts and a retired default model | Reconciled documentation against live read-only SQLite state |
| 3 | A hardcoded local API key existed inside a markdown skill doc | Removed the literal value and replaced it with a safe config reference |
| 4 | Lecture transcription skill frontmatter disagreed with both its body and the actual Python script | Verified the installed model on disk and updated docs + CLI help text |
| 5 | Design override skill could clash with the locked default UI system | Added an explicit scope guard limiting overrides to explicit user requests |

## Takeaway

Bad output is not always a model problem. Inspecting the exact instructions, live state, and source files an agent reads solves most recurring errors permanently.
