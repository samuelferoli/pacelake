# Decisions and open questions

**Owner:** Samuel Fernandes  
**Last updated:** 2026-12-03

An accepted direction is not evidence that an integration has passed. Do not mark a candidate accepted merely because its documentation was merged.

Samuel reviewed and confirmed D01-D07 on 2026-10-28 (Phase 0). On 2026-12-03 he replaced the Azure-based platform with Databricks Free Edition and scheduled batch ingestion; see [ADR 0001](adr/0001-databricks-free-edition.md).

Status vocabulary is defined in the [documentation guide](README.md#status-vocabulary). Items marked **Proposed** were suggested during the 2026-12-03 discussion and still need Samuel's explicit confirmation.

## Decision register

### Current

| ID | Topic | Status | Direction and rationale |
| --- | --- | --- | --- |
| D01 | Ownership and AI assistance | Accepted | Samuel reasons about and owns the design. AI supports study, feedback, review, and requested assistance. |
| D02 | Working language | Accepted | Use English throughout development for practice and international readability. |
| D03 | Product audience | Accepted | One personal user. |
| D04 | External data source | Accepted | Intervals.icu receiving Zepp directly; activity and wellness reads succeeded. |
| D06 | Lakehouse direction | Accepted (storage changed 2026-12-03) | Delta Lake with a medallion design and dimensional analytical outputs in gold. Storage moved from ADLS Gen2 to Unity Catalog managed storage (D20). |
| D12 | Dedicated warehouse service | Accepted | No extra warehouse product. Analytical data stays in Delta; the dashboard queries it through the Free Edition SQL warehouse. |
| D13 | LLM integration | Deferred | Consider grounded summaries after the data and metric definitions are reliable. |
| D14 | Processing engine | Accepted | PySpark and Delta Lake. Samuel prefers Spark over lighter engines (DuckDB, Polars, delta-rs) as a learning goal, while acknowledging that the data volume does not require distributed processing. |
| D16 | Spending ceiling | Accepted | Up to 20 BRL per month. The current plan costs nothing (D20). |
| D17 | Raw landing write strategy | Accepted (re-scoped 2026-12-03) | Append-only: every API response is kept as received, so silver can be rebuilt if a rule or key proves wrong. Deduplication happens in silver. Originally stated for webhook deliveries on 2026-11-16. |
| D18 | Raw file granularity | Accepted (re-scoped 2026-12-03) | One file per API response (endpoint and requested date window). Records inside a response are separated in bronze/silver. Folders by ingestion date. |
| D20 | Platform | Accepted | Databricks Free Edition with serverless compute, Unity Catalog, managed Delta tables, a managed volume for raw files, and Databricks Jobs. Zero cost. Stated by Samuel on 2026-12-03. See ADR 0001. |
| D21 | Ingestion trigger | Accepted | Scheduled batch polling of the Intervals.icu API with the owner's personal API key. Webhooks are not used. Stated by Samuel on 2026-12-03. |
| D22 | Processing split | Accepted | Python (`requests`) for ingestion, PySpark for bronze and silver, Spark SQL for gold. Stated by Samuel on 2026-12-03. |
| D23 | Consumption | Accepted | A dashboard consuming gold metrics and silver tables. Stated by Samuel on 2026-12-03. Tool choice in D27. |
| D24 | Incremental strategy | Proposed | Each run re-requests a lookback window of recent days and MERGEs by natural key, so edited activities are corrected and reruns are idempotent. Window size is Q17. |
| D25 | Secret storage | Proposed | The Intervals.icu API key lives in a Databricks workspace secret scope and is read with `dbutils.secrets`. Verified by F11. Replaces D19. |
| D26 | CI/CD | Proposed | Code in this repository, synced to a Databricks Git folder. GitHub Actions runs tests on every push and deploys the job with a Databricks Asset Bundle. Verified by F15. |
| D27 | Dashboard tool | Proposed | Databricks AI/BI dashboard on the Free Edition SQL warehouse: no extra service and no cost. Alternative: Streamlit reading gold. Verified by F16. |
| D28 | Portable configuration | Proposed | Catalog, schemas, volume paths and lookback window come from configuration, so the pipeline can move to Azure Databricks and ADLS Gen2 later without rewriting transformations. |

### Deferred

Accepted earlier, still part of the product vision, but outside the current delivery. They return when the pipeline and dashboard are working.

| ID | Topic | Status | Note |
| --- | --- | --- | --- |
| D05 | Application-entered data | Deferred (2026-12-03) | Manual exercises, sets, repetitions, loads and goals. Requires the application (D07). |
| D07 | Application technologies | Deferred (2026-12-03) | Django and PostgreSQL. |
| D11 | Hosting | Deferred (2026-12-03) | Vercel Hobby and Neon Free were candidates. |

### Superseded

| ID | Topic | Superseded by | Original direction |
| --- | --- | --- | --- |
| D08 | Databricks edition | D20 (2026-12-03) | Databricks had been removed from the stack on 2026-10-28. It returns as Free Edition. |
| D09 | Primary lake storage | D20 (2026-12-03) | ADLS Gen2. Free Edition does not support custom storage locations. |
| D10 | Processing trigger | D21 (2026-12-03) | Intervals.icu webhooks through an approved OAuth app, with a safety-net poll. The OAuth app remains approved but unused. |
| D15 | Execution environment | D20 (2026-12-03) | Azure Function for webhooks and an on-demand Azure Container Apps job running PySpark in local mode. |
| D19 | Webhook secret storage | D25 (2026-12-03) | Azure Function app settings. No webhook exists in the current plan. |

## Open questions

| ID | Question | Why it matters | Owner |
| --- | --- | --- | --- |
| Q01 | Topics chosen on 2026-10-28: sleep analysis, run metrics, gym frequency. Which concrete questions and metrics belong in the first release? Candidates discussed on 2026-12-03: weekly load by modality, training consistency, fatigue trend (ATL/CTL, ramp rate), sleep and resting heart rate trends, running pace at a given heart rate. | Defines the first data product and the dashboard | Samuel |
| Q08 | What are the facts, dimensions, keys, units and metric formulas? A proposal is in [data model](data-model.md). | Prevents inconsistent analysis and duplicated measurements | Samuel |
| Q10 | What retention, backup, deletion and recovery behavior is needed, given that inactive Free Edition accounts may be deleted? | Defines how the project recovers from losing the workspace | Samuel |
| Q11 | Which license should the repository use? | Establishes reuse terms | Samuel |
| Q16 | Are sleep fields beyond duration, score and quality available and needed? The 2026-12-03 sample showed no populated HRV, sleeping heart rate or SpO2. | Sleep analysis may need more than the fields that are populated | Samuel |
| Q17 | How many days does the lookback window re-request, and how far back does the first backfill go? | Balances correctness of edited records against API calls and run time | Samuel |
| Q18 | At what time does the daily job run? | Wellness for a night is usually complete in the morning; affects freshness | Samuel |
| Q19 | Should athlete settings (LTHR, max HR, resting HR, HR zones) be historized as a type 2 slowly changing dimension? | Metrics derived from zones change meaning when settings change | Samuel |
| Q20 | Who can see the dashboard, and are health measurements shown only as aggregates? | The dashboard displays private health data | Samuel |

### Closed by the platform change

| ID | Question | Resolution (2026-12-03) |
| --- | --- | --- |
| Q03 | Where do the receiving endpoint and the processing job run? | Databricks Free Edition (D20). No receiving endpoint. |
| Q04 | What if webhook registration is unavailable? | Not applicable: batch polling (D21). |
| Q05 | Can the processing job reach hosted PostgreSQL? | Not applicable while the application is deferred. |
| Q07 | How will the single user authenticate? | Deferred with the application (D07). Databricks workspace sign-in protects the current outputs. |
| Q09 | How are application records linked to imported sessions? | Deferred with D05. |
| Q15 | How often does the safety-net poll run? | Not applicable: polling is the main mechanism. Replaced by Q17 and Q18. |

## Resolved questions

| ID | Question | Answer | Date |
| --- | --- | --- | --- |
| Q02 | What end-to-end update delay is acceptable? | Originally a few minutes. Revised with D21: daily freshness is acceptable for training analysis. | 2026-10-28, revised 2026-12-03 |
| Q06 | What paid monthly maximum is acceptable? | Up to 20 BRL per month (D16). | 2026-10-28 |
| Q12 | Do gym sessions come from the watch or only from manual records? | From the watch as Intervals.icu activities. The 2026-12-03 sample confirmed the type `WeightTraining`. Exercise-level details would come from the deferred application. | 2026-10-28, confirmed 2026-12-03 |
| Q13 | Which sleep fields are reliable? | Resting heart rate, sleep score, sleep duration and sleep quality. The 2026-12-03 sample confirmed them as populated on most days, with some missing days. | 2026-10-28 |
| Q14 | How is wellness data collected? | Batch polling of the wellness endpoint (D21). The earlier webhook choice is superseded. | 2026-12-03 |

## Recording a substantial decision

Add an architecture decision record under [`docs/adr/`](adr/) with date, owner, status, context, options, decision, consequences and evidence, and link it from this register.
