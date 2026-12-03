# Pacelake

A personal training and wellness data pipeline: Intervals.icu activities and wellness, processed with PySpark into a Delta medallion lakehouse on Databricks Free Edition, and served through a dashboard.

**Status:** platform selected and source access verified from Databricks (2026-12-03). Pipeline code has not been written yet.

**Project owner:** Samuel Fernandes. English is the working language.

## Purpose

Make training and wellness data easier to understand while learning to build and operate a complete data lifecycle: ingestion, raw retention, processing, quality checks, dimensional modeling, orchestration, CI/CD and consumption.

## Stack

| Responsibility | Choice | Status |
| --- | --- | --- |
| Source | Intervals.icu API (data from Zepp), personal API key | Verified, including from Databricks (F10) |
| Platform | Databricks Free Edition, serverless | Accepted (D20) |
| Ingestion | Python, scheduled batch with lookback window | Accepted (D21); window size open (Q17) |
| Raw storage | Unity Catalog managed volume, append-only JSON | Accepted (D17, D18) |
| Processing | PySpark (bronze, silver), Spark SQL (gold), Delta Lake | Accepted (D14, D22) |
| Data model | Activity and daily grains, dimensional gold | Proposed ([data model](data-model.md)) |
| Orchestration | Databricks Job, daily | Accepted direction; schedule open (Q18) |
| Secrets | Databricks secret scope | Proposed (D25) |
| CI/CD | GitHub Actions and Databricks Asset Bundles | Proposed (D26) |
| Dashboard | Databricks AI/BI dashboard | Proposed (D27) |
| Cost | Zero; ceiling 20 BRL per month | Accepted (D16) |

## What has been verified

- Historical and new Zepp activities reach Intervals.icu.
- The activities and wellness endpoints return real records.
- A Databricks Free Edition serverless notebook can call the Intervals.icu API (2026-12-03).

## Documentation

Start with the [documentation guide](README.md).

- [Project brief](project-brief.md)
- [Architecture](architecture.md)
- [Data sources](data-sources.md)
- [Data model (proposal)](data-model.md)
- [Decisions and open questions](decisions.md)
- [ADR 0001: Databricks Free Edition](adr/0001-databricks-free-edition.md)
- [Feasibility checks](feasibility.md)
- [Delivery stages](roadmap.md)
- [Contribution and learning workflow](CONTRIBUTING.md)
- [Instructions for AI assistants](AGENTS.md)

## Development status

No runnable code yet. Setup instructions will be added as each component becomes runnable and verified.

Next steps: the Stage 1 feasibility checks (secret scope, volume, MERGE, scheduled job) and the Stage 2 data model decisions, in parallel.

## Public portfolio and private data

The repository explains the architecture, decisions, code and verification evidence. Real health data, credentials and exports stay private. Examples and tests use clearly labeled synthetic data.

## License

Not selected yet (Q11).
