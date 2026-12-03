# ADR 0001: Run the pipeline on Databricks Free Edition with scheduled batch ingestion

**Date:** 2026-12-03  
**Owner:** Samuel Fernandes  
**Status:** Accepted (stated by Samuel on 2026-12-03)  
**Supersedes:** D09, D10, D15, D19; changes the storage part of D06; reverses D08. Defers D05, D07 and D11.

## Context

The previous direction (2026-10-28 to 2026-11-16) combined an Azure Function receiving Intervals.icu webhooks, ADLS Gen2 storage, an on-demand Azure Container Apps job running PySpark in local mode, PostgreSQL on Neon and Django on Vercel. None of the platform checks (F01-F09) had run.

On 2026-12-03 Samuel reviewed the plan with three constraints:

1. Spend as little as possible. He is not eligible for Azure for Students, and the standard Azure free account requires a credit card and expires after 30 days.
2. Keep PySpark and a lakehouse platform as the learning goal (D14), ideally Databricks, which matches his DP-750 certification.
3. Produce a working, explainable data engineering project quickly. The pipeline is the portfolio piece; the web application is secondary.

## Options considered

| Option | Cost | Fit | Main drawback |
| --- | --- | --- | --- |
| A. Previous Azure design (Function + ADLS + Container Apps + Neon + Vercel) | Low but non-zero; requires a card and a spending cap | High Azure exposure | Many moving parts, five untested integrations, webhook dependency, application work before any data product |
| B. Azure Databricks (paid) + ADLS Gen2 | A few USD per month if well controlled; risk of idle resources (warehouses, NAT, public IPs) | Best match for Azure + Databricks skills | Requires a card and careful cost control; no student credit available |
| C. Databricks Free Edition, managed storage | Zero | PySpark, Delta, Unity Catalog, Jobs, dashboards | No custom storage (no ADLS), serverless-only, fair-use quotas, no SLA |
| D. No Spark (DuckDB, Polars or delta-rs on GitHub Actions) | Zero | Lightest and most proportionate to the data volume | Drops the Spark/Databricks learning goal (D14) |

## Decision

Use option C.

- **Source:** Intervals.icu REST API with the owner's personal API key, read in scheduled batches. No webhooks.
- **Platform:** Databricks Free Edition. Serverless compute for notebooks and jobs.
- **Storage:** Unity Catalog. Raw JSON responses land in a managed volume; bronze, silver and gold are managed Delta tables.
- **Processing:** PySpark for bronze and silver; Spark SQL for gold.
- **Orchestration:** one scheduled Databricks job with tasks for ingestion, bronze, silver and gold.
- **Consumption:** a dashboard reading gold metrics and silver tables.

## Evidence

- On 2026-12-03 Samuel called `GET /api/v1/athlete/{id}` from a Free Edition serverless notebook with the personal API key and received HTTP 200 (F10). Serverless outbound access is restricted to trusted domains, so this was a real risk and it passed.
- Activities and wellness had already been read successfully from outside Databricks (see [data sources](../data-sources.md)).

## Consequences

**Positive**

- Zero cost, inside the 20 BRL ceiling (D16) by construction.
- One platform instead of five services; a working end-to-end slice is reachable in weeks.
- Exercises the skills most requested for data engineering roles: PySpark, Delta, MERGE, medallion modeling, Unity Catalog, job orchestration and CI/CD.

**Negative and risks**

- No ADLS Gen2 or managed-identity experience in this phase.
- Free Edition has no SLA, enforces fair-use quotas, and accounts inactive for a long time may be deleted. Mitigation: all code in Git; the pipeline can rebuild every table from the Intervals.icu API (the source keeps the full history).
- Serverless compute supports only Spark Connect APIs: no RDD API, no `sparkContext`, no `cache()`/`persist()`. Code must respect this.
- Scheduled polling is less fresh than webhooks. Accepted: daily freshness is enough for training analysis.
- The Django application, manual workout records and PostgreSQL are deferred, not cancelled.

## Portability

Catalog names, schema names, volume paths and the lookback window are configuration, not literals in code. Moving later to Azure Databricks with ADLS Gen2 should mean changing configuration and storage credentials, not rewriting transformations.

## References

- [Databricks Free Edition limitations](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations)
- [Serverless compute limitations](https://docs.databricks.com/aws/en/compute/serverless/limitations)
- [Workspace secret scopes](https://docs.databricks.com/aws/en/security/secrets/workspace-secret-scopes)
- [CI/CD with Databricks Asset Bundles and GitHub Actions](https://docs.databricks.com/aws/dev-tools/ci-cd/github)
- [Intervals.icu API access and rate limits](https://forum.intervals.icu/t/api-access-to-intervals-icu/609)
