# Local Multi-Agent AI Workspace â€” Architecture Showcase

> **Note:** Built for a single Windows workstation. This repository documents the architecture, trade-offs, and verification results without private configs, credentials, or local filesystem paths.

## Why I Built This

Switching between multiple desktop coding agents usually causes two problems:
1. Rules and project context drift out of sync across tools.
2. Duplicate skill folders waste disk space and create conflicting instructions.

Instead of chasing a new model every week, I built one local source of truth that keeps rules, skills, and health checks aligned across **9 desktop agents**.

## Architecture Overview

```mermaid
flowchart LR
    T["Master Rules Template"] --> S["sync_skills.py"]
    M["50 Master Skills"] --> S
    S -->|"compiled instructions"| A["9 Desktop Agents"]
    S -->|"OS directory junctions (0 MB copy)"| A
    H["Local Hub & Monitor"] -->|"30-min checks"| A
    H -->|"read-only context"| A
```

## Key Design Decisions

| Area | Approach | Why |
|---|---|---|
| **Single Source of Truth** | One master rules template compiled per agent | Eliminates "two rules that disagree" |
| **Skill Sharing** | Windows directory junctions (`mklink /J`) | Zero file duplication; edit once, active everywhere |
| **Deterministic vs. AI** | Scripts for schedules, lookups, and routing; LLM only for synthesis | Cheaper, faster, predictable |
| **Security & Least Privilege** | Read-only DB queries, scoped keys, local health checks | Limits blast radius of agent mistakes |
| **On-Demand Lifecycle** | Per-service start/stop toggles instead of idle daemons | Keeps RAM and VRAM free on a 4 GB laptop GPU |

## Verified Results

- **9/9 parity pass** across all configured desktop agents (skills, instruction size, and core MCPs)
- **50 Master Skills** synced with **0 duplicate copies**
- **37/37 functional checks** passing via scheduled health monitor
- **Pre-publish audit** (`pii-check`) enforcing secret, git-history, and screenshot checks before sharing


## Visuals (Sanitized)

![Agent Bridge Overview](assets/agent-bridge-cover.png)

![9/9 Parity Check Output](assets/parity-pass-sanitized.png)

## Case Studies

- [Rule, Model, and Security Audit](case-studies/rule-and-model-audit.md) â€” catching silent contradictions and stale docs across 9 agents.
- [Local CUDA Lecture Transcription Pipeline](case-studies/local-lecture-pipeline.md) â€” running speech-to-text and transcript cleanup offline on a 4 GB GPU.

## Author

**Muhammad Sultan Hafidz Herawan** â€” Information Systems Undergraduate, Universitas Dian Nuswantoro (UDINUS), Semarang.  
Portfolio: [e6nola.github.io/portfolio](https://e6nola.github.io/portfolio/)

