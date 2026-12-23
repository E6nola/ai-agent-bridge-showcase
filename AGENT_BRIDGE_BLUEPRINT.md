# Agent Bridge — Public Architecture Blueprint

> **Public Edition:** Generalized, vendor-agnostic reference architecture for orchestrating multiple AI coding agents from a single local workstation. All personal paths, internal ports, service names, and credential references have been removed.

---

## 1. The Problem

Running multiple desktop and CLI coding agents side by side creates three predictable failure modes:

1. **Rule and skill drift:** Copies of instructions go stale, creating rules that silently contradict each other.
2. **Tool and model bloat:** Exposing every raw tool definition or unscoped model list wastes context tokens and increases failure risk.
3. **Uncontrolled side effects:** Without least-privilege boundaries and pre-publish checks, agents can leak local paths, internal URLs, or stale artifacts.

## 2. Core Principles

| Principle | Implementation |
|---|---|
| **Single Source of Truth (SSoT)** | Maintain one compact master rules template and one canonical skills directory. Compile rules and link skills (OS directory junctions/symlinks) with **0 MB duplication**. |
| **Deterministic Before AI** | Handle scheduling, routing, lookups, and file organization with plain scripts. Reserve LLM calls for reasoning and synthesis. |
| **Scoped Access (Least Privilege)** | Separate API keys per workflow, enforce read-only database access for inspection, and never store literal secrets inside markdown instructions. |
| **Automated Verification** | Run a lightweight parity check after every sync to verify skills, instruction sizes, and core tool bindings across all configured agents. |
| **On-Demand Lifecycle** | Start optional services only when needed; use OS task schedulers for periodic health checks so idle memory stays near zero. |
| **Pre-Publish Gate (pii-check)** | Audit tracked files, git history, agent artifacts, and screenshots before pushing to public repos or posting on social media. |

## 3. Generalized 7-Layer Architecture

`mermaid
flowchart TB
    L1["L1 · Lifecycle & On-Demand Toggles"]
    L2["L2 · Desktop & CLI Coding Agents (9)"]
    L3["L3 · Optional Local Orchestrator"]
    L4["L4 · Scoped Model Proxy (Allow-listed Routes)"]
    L5["L5 · Shared Capability Bus (MCPs + Context Compression)"]
    L6["L6 · Knowledge Vault & Sync Layer"]
    L7["L7 · Security Perimeter (OAuth, Read-Only Guards, PII Checks)"]

    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
`

## 4. Directory Layout (Generic Template)

`	ext
<BRIDGE_ROOT>/
├── rules/
│   ├── core_template.md        # Compiled into each agent's instruction file
│   └── domain_rules/           # Topic-specific guardrails loaded on demand
├── master_skills/              # 50 canonical skill folders (linked via OS junctions)
├── scripts/
│   ├── sync_skills.py          # Compiles rules, links junctions, checks parity
│   └── health_check.py         # Periodic functional verification
└── docs/
    └── architecture.md         # Sanitized public reference
`

## 5. Verification Checklist

- **Parity check:** Confirm all configured agents pass skills, instruction size, and core MCP checks (9/9 PASS).
- **Functional monitor:** Verify active integrations cleanly via scheduled OS checks (37/37 PASS in the reference setup).
- **Pre-publish scan (pii-check):**
  - Zero literal API keys, tokens, or private keys in working tree or git history.
  - Zero local absolute paths, private IPs, or active tunnel URLs.
  - Zero third-party PII or internal portal references.
  - Visual review of every screenshot before uploading publicly.

---

*Published as an architecture reference — safe to share on GitHub, X, and Threads.*
