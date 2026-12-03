# Feasibility checks

**Status:** F10 passed; the remaining Free Edition checks have not run.  
**Last updated:** 2026-12-03

## Purpose

Confirm that each part of the Free Edition pipeline works before building on it. Each check is small and disposable; it is not permission to build the whole pipeline.

## Recording evidence

Record date, environment, method, expected and observed behavior, status (passed, failed, blocked, not run) and a sanitized evidence reference. Never commit real responses or secrets.

## Current checks

| ID | Check | Evidence needed | Status |
| --- | --- | --- | --- |
| F07 | Refresh wellness unattended | With normal watch-to-Zepp sync and without visiting the Intervals.icu website, a new day's wellness appears through the API | Not run |
| F10 | Reach Intervals.icu from Free Edition serverless compute | Authenticated API call from a serverless notebook returns HTTP 200 | **Passed** 2026-12-03 (Samuel; `GET /api/v1/athlete/{id}`) |
| F11 | Store and read the API key from a secret scope | Scope created with the Databricks CLI; `dbutils.secrets.get` works in a notebook and in a job; value is redacted in output | Not run |
| F12 | Write and read raw files in a Unity Catalog volume | A synthetic JSON file is written to the landing volume by a job task and read back with PySpark | Not run |
| F13 | MERGE into managed Delta tables on serverless compute | A synthetic batch merged twice yields the same row count; an updated record replaces the old version | Not run |
| F14 | Run a scheduled multi-task job unattended | A job with two dependent tasks runs on schedule without the owner online; run history and failure notification are visible | Not run |
| F15 | Deploy the job from GitHub Actions with an Asset Bundle | `databricks bundle validate` and `deploy` succeed from a workflow using a token stored as a GitHub secret | Not run |
| F16 | Build a dashboard on the free SQL warehouse | An AI/BI dashboard reads a synthetic gold table and refreshes | Not run |
| F17 | Backfill full history within rate limits | The ingestion code retrieves all available history, honoring `Retry-After`, without exceeding the daily limit | Not run |

## Retired checks

These belonged to the Azure-based design (superseded on 2026-12-03, see [ADR 0001](adr/0001-databricks-free-edition.md)). None had run.

| ID | Check | Reason retired |
| --- | --- | --- |
| F01 | Access Intervals.icu from Azure | Replaced by F10 |
| F02 | Deliver a complete file to ADLS Gen2 | No ADLS; replaced by F12 |
| F03 | Register and receive a webhook | Webhooks not used (D21) |
| F04 | Run PySpark and Delta on ADLS in an on-demand job | Replaced by F13 and F14 |
| F05 | Publish results to hosted PostgreSQL | Application deferred |
| F06 | Host Django independently | Application deferred |
| F08 | Observe cost against the ceiling | Free Edition has no cost; watch fair-use quotas instead |
| F09 | Fallback trigger | Batch polling is the main mechanism |

## If a check fails

Identify whether it is configuration, a source limitation or a platform restriction. Capture the restriction without exposing secrets, compare the smallest alternatives, and bring material choices to Samuel. Known fallbacks:

- F10 or F11 fails later: ingest with a scheduled GitHub Actions workflow and upload files to the volume through the Databricks Files API.
- F15 fails: deploy with the Databricks CLI from the owner's computer and keep the bundle in Git.
- F16 fails: Streamlit reading gold through the Databricks SQL connector.

## Wellness refresh risk

A forum report says some Zepp users only received sleep data after visiting the Intervals.icu website. F07 tests this in the owner's account; it is not assumed to affect every account.

## Suggested evidence entry

| Field | Value |
| --- | --- |
| Check ID | |
| Date and environment | |
| Method | |
| Expected behavior | |
| Observed behavior | |
| Status | |
| Sanitized evidence reference | |
| Limitations and next decision | |

## References

- [Databricks Free Edition limitations](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations)
- [Serverless compute limitations](https://docs.databricks.com/aws/en/compute/serverless/limitations)
- [Workspace secret scopes](https://docs.databricks.com/aws/en/security/secrets/workspace-secret-scopes)
- [CI/CD with Asset Bundles and GitHub Actions](https://docs.databricks.com/aws/dev-tools/ci-cd/github)
- [Wellness synchronization discussion](https://forum.intervals.icu/t/wellness-data-sleep-only-syncs-from-zepp-after-manual-web-login/122754)
