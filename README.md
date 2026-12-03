# Pacelake

A personal training and wellness data pipeline. Intervals.icu activities and wellness are collected in daily batches, processed with PySpark into a Delta Lake medallion architecture (bronze, silver, gold) on Databricks Free Edition, and served through a dashboard.

```
Intervals.icu API → landing (raw JSON) → bronze → silver → gold → dashboard
                    └──────────── Databricks Free Edition ────────────┘
```

**Status:** platform selected and API access from Databricks verified (2026-12-03). The pipeline has not been implemented yet.

**Stack:** Python, PySpark, Spark SQL, Delta Lake, Unity Catalog, Databricks Jobs, GitHub Actions, Databricks Asset Bundles.

- [Project overview](docs/project-overview.md)
- [Architecture](docs/architecture.md)
- [Decisions](docs/decisions.md)
- [Roadmap](docs/roadmap.md)
- [Privacy policy](PRIVACY.md)
