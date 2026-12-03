# Architecture

**Status:** Accepted platform direction (D20-D23, 2026-12-03). Components below are planned; only Intervals.icu access from Free Edition has been verified (F10).  
**Last updated:** 2026-12-03

## Overview

```mermaid
flowchart TD
    I["Intervals.icu REST API"] -->|"task 1: ingest (Python)"| L["Volume landing: raw JSON, append-only"]
    L -->|"task 2: PySpark"| B["bronze: raw records + ingestion metadata"]
    B -->|"task 3: PySpark MERGE"| S["silver: activities, wellness_daily"]
    S -->|"task 4: Spark SQL"| G["gold: dimensions, facts, weekly aggregates"]
    G --> D["Dashboard"]
    S --> D
    R["GitHub repository"] -->|"Asset Bundle deploy (GitHub Actions)"| J["Databricks Job (daily schedule)"]
    J -.->|runs| L
```

Everything except the source and the repository runs in one Databricks Free Edition workspace.

## Responsibilities

| Component | Responsibility | Choice | Status |
| --- | --- | --- | --- |
| Source | Activities and daily wellness recorded by Zepp | Intervals.icu API, personal API key, HTTP Basic auth | Reads verified, including from Free Edition (F10) |
| Ingestion | Request a date window, retry on errors and rate limits, write each response as a file | Python with `requests` in a job task | Planned |
| Raw storage | Keep responses exactly as received | Unity Catalog managed volume | Planned (F12) |
| Bronze | Parse responses into rows, keep all fields, add ingestion metadata | PySpark, managed Delta tables | Planned |
| Silver | Typed, deduplicated, unit-standardized records | PySpark with Delta MERGE | Planned (F13) |
| Gold | Dimensional model and metrics | Spark SQL, managed Delta tables | Planned; model in [data model](data-model.md) |
| Orchestration | Run the four tasks in order once a day | Databricks Job, serverless | Planned (F14) |
| Secrets | Store the API key | Workspace secret scope (D25) | Proposed (F11) |
| CI/CD | Test on push, deploy the job definition | GitHub Actions and a Databricks Asset Bundle (D26) | Proposed (F15) |
| Consumption | Show metrics and trends | AI/BI dashboard on the free SQL warehouse (D27) | Proposed (F16) |

## Unity Catalog layout

Free Edition provides one metastore. Names below are proposals and come from configuration (D28).

```
<catalog>
├── landing   (schema) → volume: raw
├── bronze    (schema)
├── silver    (schema)
└── gold      (schema)
```

## Incremental processing

Each run requests a lookback window of recent days rather than only "new" records, because activities can be edited or reanalyzed after upload. Silver MERGEs by natural key, so rerunning the same window does not create duplicates (D24). A full backfill uses the same code with a wider window. Because landing is append-only, silver and gold can be rebuilt from landing at any time.

## Platform constraints

- **Serverless only.** Only Spark Connect APIs are supported: no RDD API, no `sparkContext`, and no `cache()` or `persist()`. Python and SQL only.
- **Restricted outbound internet.** Only trusted domains are reachable. `intervals.icu` was reachable on 2026-12-03 (F10); re-check if ingestion starts failing with connection errors.
- **Quotas.** A limited number of concurrent job tasks and one small SQL warehouse. The workload is far below these limits.
- **No custom storage.** Data stays in Databricks-managed storage; ADLS Gen2 is not available in this edition.
- **No SLA; inactive accounts may be deleted.** The repository and the source API are the recovery path (Q10).

## Intervals.icu API constraints

- Authentication: HTTP Basic with the literal username `API_KEY` and the personal key as password. Athlete `0` means the key owner.
- Rate limits apply per rolling 15-minute window and per day (reset at midnight UTC), reported in `X-RateLimit-*` headers. Over-limit requests receive HTTP 429 with `Retry-After`. Ingestion must honor `Retry-After` and use backoff.
- Request date windows (`oldest`, `newest`) rather than single records to keep the number of calls low.

## Source control and configuration

Ingestion, transformations, SQL, tests, job definition and bundle configuration live in this repository. Transformation logic lives in importable Python modules so it can be unit-tested outside Databricks; notebooks, if used, are thin entry points.

Runtime data and secrets never enter Git.

## Future evolution

- **Azure Databricks with ADLS Gen2:** change catalog and storage configuration (D28).
- **Personal application:** Django and PostgreSQL for manual workout records (D05, D07), reading published gold outputs.
- **Webhooks:** the approved Intervals.icu OAuth app could trigger ingestion when freshness matters more.

## References

- [Databricks Free Edition limitations](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations)
- [Serverless compute limitations](https://docs.databricks.com/aws/en/compute/serverless/limitations)
- [Medallion architecture](https://docs.databricks.com/aws/en/lakehouse/medallion)
- [Intervals.icu API access](https://forum.intervals.icu/t/api-access-to-intervals-icu/609)
