# Project Charter: Adeptus Necroneerium

## Purpose

Adeptus Necroneerium is an experiment in hierarchical, draft-guided coding. It asks whether Codex can complete substantial software requests with higher quality and reasonable total token cost by shaping code at progressively finer resolution before implementation and reviewing failures backward at the lowest responsible level.

The target is not maximum speed. The target is fewer user corrections, less rework, better architecture, stronger verification, and honest completion claims.

## Scope

The project provides an opt-in Codex plugin and skill, invoked directly by the Emperor or explicitly delegated by commissioned Thirdus. It is not a council, debate framework, roleplay system, or mandatory multi-agent runtime.

Codex is always the orchestrator. Named roles describe responsibility:

- one Lich for the complete strategic project draft and strategic-resolution code;
- multiple Vampire scopes for coherent tactical subsystems and executable contract skeletons;
- multiple Skeleton assignments within each Vampire scope;
- Shade review at implementation, subsystem, phase, and project resolution.

## Core commitments

- Working code over comprehensive agent artifacts.
- One Lich sees the complete request, including all phases.
- Broad work is decomposed rather than mistaken for a blocker.
- Strategic and tactical outputs are revisable drafts, not decrees.
- Lower responsibilities may improve drafts without routine approval and must propagate material consequences.
- User requirements and explicit acceptance gates outrank internal drafts.
- Codex advances known ready work without unnecessary parent callbacks.
- A local or phase PASS is not project PASS while requested work remains.
- Shade verifies real boundaries, routes failures backward, and may recall retired Vampires.
- Vampires map binding criteria to executable tests or exact verification targets before implementation.
- Cross-interface state, read-only behavior, and background-work lifetime receive interaction-level checks.
- Shade independently marks binding items verified, failed, or unverified; failed or unverified items prohibit PASS.
- Critical findings have stable identities and isolated two-retry budgets.
- Quality and total token efficiency outrank speed and maximum concurrency.
- The skill remains opt-in: it never self-invokes from complexity, and Thirdus may delegate it only within an Emperor-commissioned objective.

## Structural model

The responsibility model is a tree: one Lich, many Vampires, and many Skeleton assignments under each Vampire. The implementation model may be a dependency DAG. Codex maintains both the hierarchy and dependency state.

The Lich drafts complete breadth and makes the codebase take strategic shape without predicting private details. Vampires add subsystem depth by writing executable contracts and skeletons just before implementation. Skeletons complete cohesive units. Shade evaluates each resolution against direct evidence and binding user outcomes.

## Draft governance

Drafts are strong defaults intended to save downstream reasoning. They are useful only when they materially guide implementation.

Lower responsibilities may revise them when code or tests reveal better information. No approval ceremony is required. The change must be explicit enough for Codex to update affected contracts, tests, dependencies, passed-state invalidation, and review coverage.

Normal draft evolution does not consume a retry. A critical Shade rejection does.

## Recall and repair

A Vampire becomes inactive after its integrated subsystem passes. Shade may recall it for a verified tactical or integration defect. Lich may require recall after a strategic revision. Codex reestablishes only the necessary context and preserves scope identity, retry history, unaffected siblings, and prior evidence.

Repairs rerun from the lowest responsible level through affected descendants only. Rejection after retry 2 for the same stable finding terminates the project.

## Cost philosophy

The hierarchy may spend more tokens initially than direct coding only when that investment reasonably prevents later drift, rework, missed acceptance criteria, false claims, or user reprompting.

Cost savings must come from reducing waste—not truncating code, tests, or necessary verification. Avoid repeated specification restatement, tiny agent assignments, full-context reloads, narrative handoffs, and broad reruns of unaffected work.

## Evaluation

Compare Adeptus Necroneerium against plain Codex and useful ablations on realistic multi-stage tasks. Measure:

- acceptance coverage and functional correctness;
- preservation of existing behavior;
- architecture and evolvability;
- review honesty and false PASS rate;
- documentation and cleanup accuracy;
- user interventions and reprompts;
- rework and backward-routing cost;
- total token use relative to accepted functionality.

If the hierarchy cannot demonstrate practical value, simplify or abandon it.
