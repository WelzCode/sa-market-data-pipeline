# SA Market Data Pipeline

A daily batch data pipeline on **Databricks** that tracks the South African rand (ZAR) against the US dollar, euro and British pound. It extracts rates from a public API, cleans and models them through a **medallion architecture** (Bronze → Silver → Gold), runs automated data quality checks, and refreshes itself every day with a scheduled Databricks Job.

## Architecture

```mermaid
flowchart LR
    A[Frankfurter API] -->|00_extract_rates| B[(Raw volume<br/>JSON files)]
    B -->|01_bronze_rates| C[(bronze_rates)]
    C -->|02_silver_rates| D[(silver_rates)]
    D -->|03_gold_rates| E[(gold_rate_trends)]
    E -->|04_quality_checks| F{All checks pass?}
    F -->|Yes| G[Run succeeds]
    F -->|No| H[Run fails + email alert]
```

The five notebooks run as one Databricks Job (`sa-market-daily`), every day at 18:00 SAST. Each task waits for the one before it, so bad or missing data never reaches the Gold layer.

## Pipeline steps

| Step | Notebook | What it does |
|---|---|---|
| Extract | `00_extract_rates` | Calls the Frankfurter API for the last 7 days of ZAR rates and saves the response as a JSON file in a Unity Catalog volume. The 7-day window fills any gaps from a missed run. |
| Bronze | `01_bronze_rates` | Loads every raw JSON file into a Delta table as-is, adding the source file name and load time for traceability. |
| Silver | `02_silver_rates` | Casts types, standardises currency codes, removes invalid rates, adds a rand-per-currency rate and removes duplicate date/currency rows (keeps the latest load). |
| Gold | `03_gold_rates` | Calculates the daily % change, a rolling 30-day average and a trend label (weaker or stronger rand) per currency using window functions. |
| Quality | `04_quality_checks` | Tests the Silver and Gold tables and fails the run if any check does not pass. |

## Tables

All tables live in Unity Catalog under `workspace.sa_market`.

| Table | Grain | Key columns |
|---|---|---|
| `bronze_rates` | One row per API record | `date`, `base`, `quote`, `rate`, `source_file`, `ingested_at` |
| `silver_rates` | One row per date and currency | `rate_date`, `currency`, `foreign_per_zar`, `zar_per_foreign` |
| `gold_rate_trends` | One row per date and currency | `rate_date`, `currency`, `zar_per_foreign`, `daily_change_pct`, `avg_30d`, `trend` |

## Data quality checks

- Silver table is not empty
- No duplicate date/currency rows
- All rates are positive
- All three currencies (USD, EUR, GBP) are present
- Gold row count matches Silver (no rows lost or added)

## Tech stack

- **Databricks** (Free Edition, serverless compute)
- **PySpark** and **Spark SQL**
- **Delta Lake** tables and **Unity Catalog** volumes
- **Databricks Jobs** for orchestration, scheduling and failure alerts
- **Python** (`requests`) for API extraction
- **Git** integration through Databricks Git folders

## Data source

[Frankfurter API](https://frankfurter.dev): free foreign exchange rates, no API key required.

## Running it

1. Create the catalog objects: schema `workspace.sa_market` and volume `raw`.
2. Clone this repository into a Databricks Git folder.
3. Run the notebooks in order (`00` to `04`), or create a Job with one notebook task per step, each depending on the previous one.
4. Add a daily schedule and a failure email notification to the Job.
