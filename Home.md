> Generated from docs/home.md at 60334f4. Edit the repository file, not the wiki.

# Strategic Herding of IT Tasks

SHIT is a portable, provider-neutral set of roles, packs and habits for working with AI assistants, with a small `shit` command that records the work and enforces the task lifecycle. These pages are generated from the `docs/` folder of the repository; edit the files there.

## Read in this order

- [Design principles](Design-principles): weigh confidentiality, integrity and availability in every change.
- [Roadmap](Roadmap): the MVP definition and measured targets.
- [How it works](How-it-works): follow a task from creation through review and closure.
- [Records](Records): add evidence, reports, reviews and decisions, including review tool labels.
- [Getting started](Getting-started): install the command and the role files.
- [Team testing](Team-testing): run a small coworker pilot and report feedback.
- [Doctor](Doctor): check local readiness without writing.
- [Command reference](Commands): every `shit` command.
- [External launcher](Launcher): run an exported plan.
- [Configuration](Config): every setting, its default and its effect.
- [FAQ](Faq): common questions and errors.
- [Task lifecycle](Lifecycle): states and the legal moves between them.
- [Exit codes](Exit-codes): what each code means.
- [Multi-framework review](Multi-framework-review) explains which frameworks apply to a change and how to document coverage.
- [Threat model](Threat-model): boundaries and residual risks.
- [Podman isolation](Podman-isolation): Tier-2 rootless Podman worker isolation policy and standalone launcher.
- [Podman worker threat model](Podman-threat-model): living OWASP Threat Dragon v2 threat model (`P01`-`P14`) with CIA, STRIDE, MITRE ATT&CK, and MITRE ATLAS traceability.
- [Podman Stage 2 architecture](Podman-stage2-architecture): portable implementation specification for Phases 2B-2D (hardened OCI image, configurable host auth/egress proxy, opt-in launcher wiring, and rollback contract).
- [Pre-PR review gate](Review-gate): enforce adversarial review evidence before PR creation.
- [Pre-clone guard](Clone-guard) explains how to configure trusted hosts, repository owners and a scanner.

The optional [pace guard](Pace-guard) provides advisory dispatch warnings.

[Multi-pool load balancing](Pool-balance) uses weekly usage and five-hour headroom to recommend a worker pool.

- [Approval tier record](Approval)
