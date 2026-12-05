# Job Postings Analytics — dbt, DuckDB and Databricks

Two implementations of a job-postings analytics pipeline: a local DuckDB warehouse
with GitHub Actions, and a Databricks implementation with incremental models,
dimensional modeling and posting history.

The repository contains SQL models, data tests, ingestion scripts and architecture
diagrams. Each implementation has its own configuration and operating instructions.

## Choose an implementation

| Implementation | Runtime | Main capabilities | Documentation |
| --- | --- | --- | --- |
| [Project 1](Project_1/) | DuckDB and GitHub Actions | Raw Parquet download, staging, analytical models, data tests and warehouse publication | [Setup and execution](Project_1/README.md) |
| [Project 2](Project_2/) | Databricks and Unity Catalog | Raw ingestion, staging, intermediate models, fact and dimension tables, skill bridge, incremental loading and SCD2 snapshots | [Setup and execution](Project_2/README.md) |

## Data flow

```mermaid
flowchart LR
    A[Job-posting and skill Parquet files] --> B[Raw storage]
    B --> C[dbt staging models]
    C --> D[Analytical models]
    D --> E[SQL and BI queries]
    C --> F[SCD2 posting history: Project 2]
    G[Data tests and model documentation] -.-> C
    G -.-> D
```

Project 1 builds location and monthly summaries. Project 2 adds a fact table at
one row per job, company and skill dimensions, a job-to-skill bridge and historical
versions of selected posting attributes.

## Data quality and interpretation

- Model properties declare key, nullability and relationship checks.
- Project 2 includes salary parsing, unit tests and a salary plausibility check.
- Some checks have warning severity: a completed build does not mean every warning
  has been resolved.
- Salary comparisons require compatible currencies and pay periods. The USD
  fallback for salary text without a currency marker is an explicit project assumption.
- Incremental and snapshot behavior is defined in the SQL and YAML files; review
  those rules before applying the pipeline to a different source.

## Run locally

Project 1 is the entry point for local execution. Install `uv` and the dbt runtime
specified in its [README](Project_1/README.md), then run from the repository root:

```bash
cd Project_1
uv sync --locked
uv run python scripts/download_data.py
cd analytics
dbt build --profiles-dir ../ci
```

The committed CI profile selects the DuckDB `prod` target and writes the warehouse
under `Project_1/data/`. Project 2 requires a Databricks workspace and a local dbt
profile; follow its [configuration instructions](Project_2/README.md#-run-the-project).

## Repository layout

```text
Project_1/                 DuckDB pipeline, CI profile and data downloader
Project_2/                 Databricks pipeline, ingestion and snapshot scripts
.github/workflows/         Project 1 build and publication workflow
docs/                     Generated GitHub Pages documentation
```

The existing workflow builds Project 1, regenerates its documentation and publishes
the DuckDB warehouse. Project 2's documented Databricks scheduling is configured
outside this repository.

Generated logs, local databases, Python environments and iCloud synchronization
artifacts are excluded from version control. Published documentation assets remain
tracked so the existing GitHub Pages layout continues to work.

## Dataset and project scope

Both ingestion scripts download the job-posting and skill Parquet files from the
repository's [`v1` dataset release](https://github.com/chouaibmouidis-py/DBT_project/releases/tag/v1).
The source files are external inputs; this repository contains their analytical
processing and does not claim authorship of the underlying job advertisements.

## Documentation and contact

- [Project 1 dbt documentation](https://chouaibmouidis-py.github.io/DBT_project/)
- [Project 2 dbt documentation](https://chouaibmouidis-py.github.io/DBT_project/project2/)
- [GitHub profile](https://github.com/chouaibmouidis-py)
- [LinkedIn](https://www.linkedin.com/in/chouaib-mouid-200893438/)
