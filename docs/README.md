# Documentation guide

These documents record the project's decisions and plan. They were first written on 2026-10-26, reviewed on 2026-10-28 (Phase 0), and rewritten on **2026-12-03** when the platform moved from an Azure-based design to Databricks Free Edition ([ADR 0001](adr/0001-databricks-free-edition.md)).

## Reading order

| Order | Document | Purpose |
| --- | --- | --- |
| 1 | [Project overview](project-overview.md) | One-page summary and current stack. |
| 2 | [Project brief](project-brief.md) | Problem, requirements, boundaries and success criteria. |
| 3 | [Architecture](architecture.md) | Components, data flow and platform constraints. |
| 4 | [Data sources](data-sources.md) | What the Intervals.icu API provides and what has been observed. |
| 5 | [Data model](data-model.md) | Proposed grains, tables and rules. |
| 6 | [Decisions](decisions.md) | Decision register and open questions. |
| 7 | [ADRs](adr/) | Longer records for substantial decisions. |
| 8 | [Feasibility](feasibility.md) | Checks that prove each platform piece. |
| 9 | [Roadmap](roadmap.md) | Delivery stages, matching GitHub milestones. |

Also read [CONTRIBUTING](CONTRIBUTING.md) and [AGENTS](AGENTS.md) for the development and learning workflow.

## Status vocabulary

- **Accepted:** decided by Samuel.
- **Proposed:** a suggestion awaiting Samuel's decision.
- **Conditional:** acceptable only if named checks pass.
- **Observed:** behavior seen in the owner's account; not a universal guarantee.
- **Open:** unresolved.
- **Deferred:** part of the vision, outside the current delivery.
- **Superseded:** replaced by a later decision; kept for history.

## Review boundaries

The documents do not yet fix metric formulas, final tables, the lookback window or the job schedule. Provider features and limits change; re-check the linked official documentation before implementation.
