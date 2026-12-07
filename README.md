# InvariantCD

**Continuous, verifiable software synthesis from formal specifications, a thin world ontology, and external events.**

> **Status:** Early design & architecture exploration. See the [High-Level Overview](docs/High-level-overview.md) for the full design document.

## Overview

Traditional CI/CD automates the testing and rollout of human-written source code. **InvariantCD** explores what happens when implementation code becomes a continuously regenerated artifact synthesized from three living sources of truth:

1. **Formal Project Specifications** — Tiered verification combining formal proofs (e.g., Lean 4) for critical invariants, target-language verifiers (e.g., Verus/Kani, Dafny) for service logic, and empirical checks for everything else.
2. **Thin World Ontology** — An executable, auto-harvested model of domain entities, external API semantics, and policy constraints derived from OpenAPI/Protobuf schemas, configs, and live traffic traces, with AI proposing structured diffs when drift occurs.
3. **External Event Streams** — Upstream dependency updates, security advisories (CVEs), protocol changes, and runtime counterexamples treated as first-class triggers for targeted regeneration.

## Core Design Principles

- **Two-Zone Governance Boundary:** AI agents autonomously synthesize code, run verifiers, and execute rollouts against an approved, versioned Spec + Ontology. Mutations to specs, ontology, or critical health signals remain human-gated (PR-style review).
- **Stability-Gated Gradual Rollout:** Every synthesized candidate passes historical traffic replay, shadow traffic, and gradual A/B rollout evaluated against spec- and ontology-defined critical signals, with automatic rollback, quarantine, and counterexample memory on regression.
- **Closing the Refinement Gap:** Critical invariants are either compiled directly from Lean 4 (via C/Wasm FFI) or verified directly in the target language so deployed artifacts carry machine-checked guarantees.

## Architecture

```mermaid
flowchart TD
    subgraph Sources["Sources of Truth (Human-Gated Mutations)"]
        S["1. Formal Specs (Tiered: Lean 4 + Contracts)"]
        O["2. Thin World Ontology (Auto-Harvested)"]
    end

    E["3. External Events (Deps, CVEs, Standards)"]

    S --> Syn["AI Synthesis Engine"]
    O --> Syn
    E --> Syn

    Syn --> Ver["Tiered Verification Gate (Lean 4, Target-Lang Verifiers, Security)"]
    Ver --> Roll["Staged Rollout & A/B (Replay, Shadow, Canary vs. Critical Signals)"]

    Roll -->|Pass| Prom["Promote to Baseline"]
    Roll -->|Regress| RB["Auto-Rollback & Quarantine"]

    Prom -.->|"Long-Horizon State Monitors"| E
    RB -.->|"Counterexamples (Auto)"| Syn
    RB -.->|"Spec & Ontology Diff Proposals (Human-Gated)"| Sources
```

## Initial Pilot Scope

Rather than building a general-purpose autonomous synthesis platform all at once, the initial pilot targets a **bounded domain**: an **API gateway for a simple ad campaign management system**. This provides crisp invariants (authentication, rate limiting, campaign budget caps), a compact ontology (advertisers, campaigns, budgets, upstream APIs), realistic external events, and measurable A/B critical signals.

## Repository Contents

- [`docs/High-level-overview.md`](docs/High-level-overview.md) — Detailed architecture, tiered formalization, governance boundary, and rollout stability design.
- [`docs/High-level-overview-linkedin-post.md`](docs/High-level-overview-linkedin-post.md) — Short summary post introducing the concept.

## Feedback & Discussion

This project is in its early design phase. Feedback, critiques (especially around where this approach breaks down first), and pointers to related papers or projects are very welcome via GitHub Issues or Discussions.
