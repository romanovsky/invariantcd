## LinkedIn Post Summary

Since everyone on LinkedIn is apparently required to post about AI this year, here is my contribution.

Back when I worked on the CI/CD system at Amazon Search, our goal was to take human-written code and ship it through automated tests and safety checks. It taught me that reliable delivery comes from strong verification and controlled rollouts, not heroic manual releases.

What if we take the next step: moving from fixed, periodic releases of human-written code to continuous AI-generated software?

Many interesting ideas are floating around separately: AI coding agents, formal verification (like Lean 4), domain ontologies, automated patching, and continuous A/B testing. I wanted to see what happens if you pull them together into one coherent, practical architecture I am calling InvariantCD.

Instead of maintaining static codebases across release cycles, the pipeline continuously regenerates the software from three inputs:

1. Formal project specs for what the system must guarantee. Proving everything is slow, so this is tiered: formal verification (like Lean 4) for critical invariants, target-language verification for service logic, and empirical checks for the rest.
2. A thin world ontology describing the entities, APIs, and constraints the system interacts with. Hand-maintained ontologies rot, so it is auto-harvested from schemas, configs, and live traffic, with AI proposing diffs when things drift.
3. External events like upstream dependency updates, security advisories, and protocol changes that trigger targeted regeneration automatically.

In this model, software engineers shift away from writing and maintaining implementation code toward authoring and governing specs, invariants, domain ontology, and rollout risk policies.

The hardest part of continuous AI generation is keeping it stable so it does not fall into a regressive loop. Two rules matter here. First, draw a hard governance line: AI can regenerate code and run rollouts autonomously, but changes to specs, ontology, or critical signals require human review. Second, borrow from mature CI/CD: every generated build goes through historical replay, shadow traffic, and gradual A/B rollout evaluated against those signals, with automatic rollback and quarantine on regression.

Building this for everything at once is unrealistic. To stay grounded, the plan is to start on a bounded domain, like an API gateway for a simple ad campaign management system, where auth rules, rate limits, budget caps, and rollout metrics are clear and easy to test.

Full high-level overview on GitHub: https://github.com/romanovsky/invariantcd/blob/main/docs/High-level-overview.md

Curious what others who have worked on large-scale CI/CD, formal methods, or AI-assisted systems think. I would love your feedback on the idea and where you see it breaking down first. Also, if you have links to good reads, papers, or projects on related topics, please share them in the comments.