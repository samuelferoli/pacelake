# Delivery stages

**Status:** Stage order accepted with the platform change on 2026-12-03; no dates committed.  
**Last updated:** 2026-12-03

**Progress:** Stage 0 completed on 2026-10-28. The platform changed on 2026-12-03 (ADR 0001). F10 passed. Stage 1 and Stage 2 can run in parallel.

Each stage is a GitHub milestone. Issues carry the details.

| Stage | Objective | Completion evidence |
| --- | --- | --- |
| 0. Review the foundation | Confirm purpose, scope and ownership | Done 2026-10-28 |
| 1. Verify the Free Edition path | Prove each platform piece with synthetic data (F07, F11-F16) | Checks recorded as passed, or alternatives accepted |
| 2. Define the first data product | Choose questions, grains, keys, units and formulas (Q01, Q08, Q16, Q17, Q19) | Samuel-approved [data model](data-model.md) with missing-value rules |
| 3. Ingest to landing | Collect activities and wellness into the landing volume, incremental and backfill (F17) | Repeatable runs; raw files per response; rate limits honored |
| 4. Bronze and silver | Parse, type, deduplicate and validate | Rerunning the same window leaves row counts unchanged; quality checks pass |
| 5. Gold and dashboard | Dimensional model, metrics and dashboard | Dashboard answers the Q01 questions from gold |
| 6. Dependable operation | Scheduled job, CI/CD, failure visibility, recovery | Daily unattended runs; tests on every push; documented rebuild from the API |
| 7. Portfolio evidence | Make the work understandable and reproducible | README with diagram, decisions, synthetic fixtures, demo media, honest limitations |
| Later | Application, manual records, Azure migration, LLM | Separate accepted scope |

## Learning before automation

For each stage Samuel should be able to explain what problem it solves, why the mechanism fits, what inputs and outputs represent, how correctness is checked, and what failure looks like.

Build the first slice manually in notebooks to understand it, then move the logic into tested modules and automate it.

## Not scheduled

- Django application, manual workout records, PostgreSQL (deferred D05, D07, D11).
- Webhooks and streaming.
- Activity streams (second-by-second data).
- Azure Databricks and ADLS Gen2 migration.
- LLM features (D13).

## Handoff for an implementation task

Read the decision register and the relevant issue first. Agree on the observable result, keep the change small, avoid unnecessary dependencies, and report files changed, checks actually performed, risks and open decisions.
