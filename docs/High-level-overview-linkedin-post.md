## LinkedIn Post Summary

Back when I worked on the CI/CD system at Amazon Search, our goal was to take code written by humans and roll it out automatically through layers of automated tests and safety checks. It worked well, and it taught me that reliable delivery comes from strong verification and controlled rollouts, not heroic manual releases.

Lately there are a lot of interesting ideas floating around in software engineering: AI coding agents, formal verification with tools like Lean 4, domain ontologies, automated patching, and continuous A/B testing. Most of the time people talk about them separately. I wanted to see what happens if you pull them together into one coherent, practical architecture for a new project.

The core idea (I am calling it InvariantCD) is simple: instead of humans writing and maintaining code for periodic releases, the pipeline continuously generates and updates the software from three inputs:

1. Formal project specs for what the system must guarantee. Writing proofs for everything is slow, so this has to be tiered: formal verification (like Lean 4) for critical invariants, target-language verification for service logic, and empirical checks for the rest.
2. A thin world ontology describing the entities, APIs, and constraints the system interacts with. Hand-maintained ontologies usually rot, so it needs to be auto-harvested from schemas, configs, and live traffic, with AI proposing diffs when things drift.
3. External events like upstream dependency updates, security advisories, and protocol changes that trigger targeted regeneration automatically.

The hardest part of an autonomous pipeline is keeping it stable so it does not fall into a regressive loop. Two rules matter a lot here. First, draw a hard governance line: AI can regenerate code and run rollouts on its own, but changes to specs, ontology, or health metrics still go through human review. Second, borrow from mature CI/CD: every generated build goes through historical traffic replay, shadow traffic, and gradual A/B rollout evaluated against critical signals defined in the specs and ontology, with automatic rollback and quarantine if anything regresses.

Trying to build this for everything at once would be unrealistic. To keep it grounded, the plan is to start small on a bounded domain, like an API gateway for a simple ad campaign management system, where auth rules, rate limits, budget caps, and rollout metrics are clear and easy to test.

Full high-level overview on GitHub: https://github.com/romanovsky/invariantcd/blob/main/docs/High-level-overview.md

Curious what others who have worked on large-scale CI/CD, formal methods, or AI-assisted systems think. I would love your feedback on the idea and where you see it breaking down first. Also, if you have links to good reads, papers, or projects on related topics, please share them in the comments.