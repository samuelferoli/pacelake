# Project brief

**Owner:** Samuel Fernandes  
**Status:** active; platform changed on 2026-12-03 (ADR 0001)  
**Last updated:** 2026-12-03

## Problem

Training and wellness data are spread across device apps and dashboards that are hard to analyze together. The owner wants clear, trustworthy answers about his own training, sleep and recovery.

The learning objective is a complete data engineering lifecycle on real recurring data: ingestion, raw retention, medallion processing, dimensional modeling, quality checks, orchestration, CI/CD and consumption, with reproducible code and operational evidence.

## Intended outcome

A scheduled pipeline on Databricks Free Edition that collects Intervals.icu activities and wellness, models them in bronze, silver and gold Delta tables, and feeds a dashboard. The pipeline is the main engineering focus.

## Requirements

| ID | Requirement | Status |
| --- | --- | --- |
| R01 | Collect activity and wellness data from Intervals.icu repeatedly. | Active |
| R02 | Use a lakehouse approach with bronze, silver and gold layers. | Active |
| R03 | Prepare dimensional analytical data and training metrics in gold. | Active |
| R04 | Use PostgreSQL for structured application data. | Deferred with the application |
| R05 | Build a Django application usable on desktop and mobile. | Deferred |
| R06 | Allow manual entry of exercises, sets, repetitions, loads and goals. | Deferred |
| R07 | Operate without relying on the owner's computer being online. | Active (scheduled job) |
| R08 | Prefer a free or very low-cost stack, within 20 BRL per month (D16). | Active; current plan costs nothing |
| R09 | Use English for development and documentation. | Active |
| R10 | Preserve human ownership of reasoning and decisions; AI assists. | Active |
| R11 | Rerunning ingestion or processing must not create duplicate business records. | Active (added 2026-12-03) |
| R12 | Every table must be rebuildable from raw files or from the source API. | Active (added 2026-12-03) |

Samuel confirmed R01-R10 on 2026-10-28 and changed their status on 2026-12-03 with the platform decision. R11 and R12 restate success criteria accepted on 2026-10-28.

## First release topics

Chosen on 2026-10-28; concrete questions and formulas are open (Q01, Q08):

- Sleep analysis.
- Run metrics.
- Gym frequency. Gym sessions arrive from the watch as `WeightTraining` activities.

## Boundaries

- One user, one Databricks Free Edition workspace.
- No web application, manual records or PostgreSQL in the current delivery.
- No webhooks or streaming.
- No claim that the data volume needs distributed processing. Spark and Delta are chosen for learning and to demonstrate lakehouse engineering.
- LLM features are a later idea (D13).

## Success criteria

Accepted on 2026-10-28; still valid:

- Newly available source data reaches analytical outputs through a repeatable workflow.
- Repeating a run does not create duplicate business records.
- Existing records can be updated and raw data can be reprocessed.
- Missing measurements remain distinguishable from zero.
- Failures and data freshness are observable.
- Samuel can explain the design, transformations and operational decisions.
- The public repository demonstrates the work without exposing private data.
