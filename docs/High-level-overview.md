# InvariantCD: High-Level Overview

## Background & Motivation

Previously, I worked on the CI/CD system at Amazon Search. It automated the rollout of human-authored changes through a sequence of automated testing stages, safety checks, and progressive deployment gates. That experience showed how far automation can take software delivery when verification and rollout guardrails are treated as first-class infrastructure.

Today, software engineering discourse is full of promising but fragmented ideas: AI coding agents, formal verification (Lean 4), domain ontologies, continuous security patching, and automated experimentation. **InvariantCD** is an attempt to combine these pieces into one consistent, practical vision that can actually be adopted for a new project.

## Vision: From Periodic Releases to Continuous Software Synthesis

Traditional software engineering treats **human-written source code** as the primary asset. Teams manually translate intent into imperative code, wire together third-party libraries, write tests after the fact, and ship periodic releases, spending most of their effort reacting to requirement drift, dependency churn, and security incidents.

In an **AI-first world**, implementation code becomes a disposable, compiled artifact. **InvariantCD** envisions a development pipeline that operates as a **continuous, verifiable software synthesizer**, generating and adapting production systems from three living sources of truth:

1. **Formal Project Specifications (e.g., Lean 4)** — *what* the system must do and mathematically guarantee.
2. **World Ontology** — *what* the system interacts with and how its surrounding domain behaves.
3. **External Event Streams** — *what* is changing in the outside environment (dependencies, threats, standards, runtime reality).

Rather than shipping static versions on a human release cadence, changes in these inputs trigger targeted re-synthesis, formal and target-language verification, and **stability-gated gradual rollout**, allowing software to evolve continuously without regressing.

> **Practical Scope & Starting Point:** Building a general-purpose autonomous synthesis platform all at once is impractical. For practical reasons, we will start small and validate the end-to-end InvariantCD loop on a **bounded domain**, such as an **API gateway for a simple ad campaign management system**. This domain offers crisp, high-value invariants (authentication, rate limiting, campaign budget caps), a compact ontology (advertisers, campaigns, budgets, upstream ad-serving APIs), realistic external events (dependency/CVE updates, upstream schema shifts), and clear A/B critical signals (latency, error rate, policy enforcement accuracy).

---

## Current Paradigm vs. AI-First Destination

| Dimension | Current Paradigm (Human-First) | Destination Paradigm (AI-First / InvariantCD) |
| :--- | :--- | :--- |
| **Primary Artifact** | Imperative source code | Formal specifications + Thin world ontology |
| **Update Cadence** | Periodic, human-driven releases | Continuous, event-driven regeneration |
| **Role of AI** | Copilot / code-completion assistant | Autonomous synthesizer, proof-search & diff-proposal engine |
| **Role of Humans** | Writing, reviewing, and maintaining code | Governing specs, ontology, invariants, and risk policy |
| **Correctness Model** | Heuristic tests & manual code review | Tiered formal + target-language verification |
| **External Changes** | Manual triage (Dependabot PRs, CVE scrambles) | First-class pipeline triggers with automated adaptation |
| **Stability & Rollout** | Ad-hoc deploys, manual monitoring, reactive hotfixes | A/B-tested gradual rollout gated by spec-defined critical signals |

---

## The Three Sources of Truth

### 1. Formal Project Specifications (Tiered Formalization & Target Verification)

Natural language requirements are ambiguous, and conventional code entangles *intent* with *implementation mechanics*. A formal specification separates the two by encoding **behavioral contracts, state transitions, invariants, and safety/liveness properties** in a machine-checkable form.

#### Tiered Formalization
Writing full formal proofs for every line of software would create a specification bottleneck. InvariantCD uses **tiered formalization** to concentrate formal rigor where it yields maximum leverage:

* **Tier 1 — Formally Verified Core (e.g., Lean 4):** High-stakes state machines, authorization/policy logic, financial or budget invariants, and safety/security guarantees. Lean 4 combines dependent type theory, theorem proving, and executable code, letting the Lean kernel serve as a zero-trust referee for AI-generated proofs and logic.
* **Tier 2 — Target-Language & Contract Verification:** Service logic, adapters, and infrastructure bindings verified directly in the target language using refinement/type checkers, SMT-backed verifiers (e.g., Verus/Kani for Rust, Dafny), contract assertions, and property-based tests.
* **Tier 3 — Empirical & Signal-Gated Components:** Glue code, UI, and heuristic or performance optimizations where full formalization is impractical, governed instead by differential testing and A/B critical signals.

#### Closing the Refinement Gap
Proving a property in an abstract Lean 4 model does not automatically guarantee that separately generated Rust, Go, or TypeScript code matches that model. InvariantCD closes this refinement gap in two ways:
* **Direct Compilation:** Compiling verified Lean 4 cores directly into the target runtime (e.g., via C/Wasm FFI) for critical decision paths.
* **Target-Language Verification:** Verifying generated production code directly in its native language (via Rust/C/JVM verifiers, SMT equivalence checking, and static analysis) so the deployed artifact itself—not just an abstract spec—carries machine-checked guarantees.

#### What Lives in the Spec
* Core domain state machines, invariants, and access-control/security rules.
* Interface contracts, error semantics, and non-functional budgets (latency, throughput, resource ceilings).
* **Critical Signals:** Explicit definitions of the runtime health and business metrics that must never degrade during rollout.

---

### 2. World Ontology (Thin, Executable, and Auto-Harvested)

Software never runs in a vacuum—it interacts with users, APIs, databases, hardware, regulations, and business concepts. Historically, heavyweight enterprise ontologies (e.g., hand-authored Semantic Web/OWL hierarchies) collapsed under their own maintenance weight because the real world shifts faster than humans can model it.

InvariantCD avoids this trap by keeping the **World Ontology thin, executable, and largely auto-harvested**:

* **Derived from Ground Truth:** Rather than hand-modeling the universe, the ontology is continuously harvested and synchronized from existing machine-readable artifacts—OpenAPI/Protobuf definitions, database schemas, IAM/policy configs, and observed production traffic traces.
* **AI-Proposed Drift Diffs:** When external APIs, schemas, or traffic patterns diverge from the current ontology, AI agents detect the drift and **propose structured ontology diffs** for review rather than relying on manual discovery.
* **What the Ontology Captures:**
  * **Domain Entities & Relationships:** Canonical definitions of actors, resources, and semantic constraints (e.g., advertiser, campaign, budget ceiling, quota).
  * **External Interface Semantics:** Operational behavior beyond syntax—idempotency, rate limits, consistency guarantees, retry rules, and known failure modes of upstream services.
  * **Regulatory & Policy Constraints:** Compliance and organizational rules modeled once as domain constraints rather than scattered across conditional branches.
  * **Domain-Level Critical Signals:** Baseline expectations about external interactions (partner error budgets, spend/conversion bounds, anomaly thresholds) used to evaluate rollouts.

Separating *how the world behaves* (Ontology) from *what our software guarantees* (Spec) allows environmental changes to propagate cleanly into regenerated components.

---

### 3. External Events

In traditional pipelines, external shifts arrive as interruptions that accumulate as technical debt. In InvariantCD, **external events are first-class pipeline inputs**:

* **Upstream Dependency Updates:** Library releases, runtime upgrades, deprecations, and breaking changes trigger automated impact analysis and adapter/call-site re-synthesis.
* **Security Threats & Advisories:** Disclosed CVEs, supply-chain alerts, and emerging exploit patterns trigger immediate re-synthesis with patched dependencies or mitigations, re-verified against security invariants.
* **New Standards & Protocols:** Updated RFCs, compliance mandates, and platform policy changes flow through reviewed ontology/spec updates into regenerated, compliant implementations.
* **Runtime Telemetry & Counterexamples:** Production anomalies, edge-case failures, and A/B regressions feed back as concrete counterexamples to harden future synthesis and propose spec/ontology refinements.

---

## Governance Boundary: Protecting the Source of Truth

Closing the loop from runtime telemetry and external events carries a critical risk: **self-poisoning truth**. If noisy metrics, adversarial traffic, or a flaky upstream service could automatically rewrite specs or relax invariants, the system would silently degrade its own guarantees.

InvariantCD enforces a strict **two-zone governance boundary**:

* **Autonomous Zone (No Human Bottleneck):**
  * Re-synthesizing code, adapters, tests, and infrastructure against an *approved, versioned* Spec + Ontology.
  * Running formal proof checks, target-language verification, simulations, and security scans.
  * Executing shadow replay, canary/A/B rollouts, and automatic rollbacks on critical-signal regressions.
* **Human-Gated Zone (PR-Style Review & Approval):**
  * Any mutation to the **Formal Spec**, **World Ontology**, or **Critical Signal definitions**.
  * Telemetry, drift detectors, and external-event monitors may *propose* structured diffs to these sources of truth, but never auto-commit them.

---

## System Stability: Preventing Regressive Feedback Loops

An autonomous, continuously regenerating system can easily become unstable—oscillating between broken candidates, overfitting to noisy telemetry, or fixing an upstream dependency break while silently regressing an unformalized behavior.

Formal proofs alone cannot prevent this because real-world production includes unformalized dimensions (hardware quirks, third-party latency, emergent load, user behavior). InvariantCD enforces stability through a **multi-layered, experiment-driven rollout ratchet**:

### 1. Gradual Rollout & Controlled A/B Testing
Synthesized candidates never replace 100% of production at once. Every build progresses through staged exposure:
* **Historical Traffic Replay:** Before touching live traffic, candidates are replayed against curated production corpora—including past incidents and edge cases.
* **Shadow / Dark Traffic:** Live requests are mirrored to the candidate with external side effects suppressed, comparing outputs, latency, and resource profiles against the incumbent baseline.
* **Canary & A/B Cohorts:** A small, statistically representative slice of live traffic is routed to the candidate alongside the incumbent control group, expanding gradually (e.g., 1% → 5% → 25% → 100%) only as statistical confidence grows.

### 2. Spec- & Ontology-Defined Critical Signals
Critical guardrails are declared directly in the Formal Specs and World Ontology—not bolted on as ad-hoc dashboards:
* **Safety & Correctness Signals:** Invariant violations, error rates, policy-enforcement accuracy, and security alerts.
* **Performance & Resource Signals:** Tail latency (p95/p99), CPU/memory saturation, and cost-per-request ceilings.
* **Domain & Business Signals:** Ontology-defined health indicators (e.g., budget-cap adherence, upstream API contract compliance, conversion/delivery rates).

During A/B testing, the candidate is continuously evaluated against the incumbent across *all* critical signals. Any statistically significant regression triggers an **automatic rollback** to the last known-good baseline.

### 3. Covering A/B Blind Spots
A/B testing excels at catching statistical regressions, but cannot reliably detect rare, high-severity failures (security exploits, slow data corruption, long-tail compliance violations) within short experiment windows. InvariantCD pairs A/B testing with:
* **Formal Invariants (Pre-Rollout):** Security and safety properties that must *never* fail, even once, are enforced by Tier 1/Tier 2 verifiers before deployment.
* **Long-Horizon Invariant Monitors (Post-Rollout):** Continuous background audits over persistent state (e.g., budget/ledger conservation, referential integrity, access-log audits) catch slow-burn anomalies that short A/B windows miss.

### 4. Stateful Rollbacks & Side-Effect Isolation
Instant rollback is trivial for stateless services but dangerous when candidates mutate persistent state or trigger external actions. InvariantCD enforces **state compatibility as a pipeline constraint**:
* **Expand-and-Contract Migrations:** Schema and state changes must be backward-compatible across incumbent and candidate versions, tracked explicitly in the versioned ontology.
* **Side-Effect Isolation Layer:** External actions (billing, notifications, third-party mutations) pass through idempotent, interceptable boundaries so shadow runs suppress side effects and canary rollbacks never leave corrupted external state.

### 5. Anti-Oscillation & Convergence Controls
* **Monotonic Promotion:** A candidate promotes only if it passes formal/target verification *and* shows non-regression across all critical signals.
* **Quarantine & Counterexample Memory:** Failed candidates and their triggering telemetry are recorded so the synthesizer does not repeat the same failure mode.
* **Circuit Breakers & Cooldowns:** Repeated rollbacks or conflicting signals automatically pause autonomous regeneration for the affected component and escalate to human operators.

---

## The Synthesis, Verification & Stabilization Pipeline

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

1. **Change Detection & Impact Scoping:** A Spec/Ontology diff or External Event triggers the pipeline and scopes impacted modules, invariants, and signals.
2. **AI Synthesis:** Agents generate target artifacts (code, adapters, migrations, infra) conditioned on the approved Spec, Ontology, and runtime constraints.
3. **Tiered Verification Gate:**
   * *Tier 1 (Formal Core):* Lean 4 proof checking (and direct FFI compilation where applicable).
   * *Tier 2 (Target Language):* Native-language verifiers, type/refinement checks, SMT equivalence checks, property tests, and SBOM/security scanning.
4. **Staged Rollout & A/B Evaluation:** Verified candidates pass historical replay, shadow traffic, and controlled A/B cohorts scored continuously against spec- and ontology-defined critical signals, backed by long-horizon state monitors.
5. **Monotonic Promotion or Rollback:** Passing candidates become the new baseline; regressing candidates roll back cleanly, enter quarantine, and emit counterexamples (or human-gated Spec/Ontology diff proposals).

---

## Open Questions & Next Steps

* **Pilot Architecture (Ad Campaign API Gateway):** Define the concrete Tier 1 Lean 4 invariants (e.g., authz, rate-limit, budget-cap enforcement), the auto-harvested ontology format, and the critical signals for the initial pilot.
* **Lean 4 ↔ Target-Language Tooling:** Benchmark direct Lean 4 compilation (C/Wasm FFI) versus target-language verification (e.g., Rust + Verus/Kani) for gateway-latency workloads.
* **Statistical Rigor on Low-Traffic Cohorts:** Choose sequential testing / Bayesian A/B methods that detect critical-signal regressions quickly without excessive false-positive rollbacks.
* **Synthesis Economics:** Measure token/compute cost and turnaround latency for incremental regeneration versus periodic clean-slate synthesis.