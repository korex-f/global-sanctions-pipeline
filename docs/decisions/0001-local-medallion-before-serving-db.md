# 1. Local medallion architecture before incorporating Postgres serving layer

*Status: accepted (December 2026). [All decisions](README.md)*

- **What:** The pipeline starts with a local medallion architecture, XML → Python (Bronze) → Partitioned Parquet → DuckDB + dbt (Silver & Gold), once the Gold unified model works, Postgres is added as a serving layer.
- **Why:**
  - **Why Parquet for Bronze?** I write Parquet files as immutable, columnar-compressed snapshots with enforced schemas, partitioned by source and publish date. This preserves historical state for compliance and lets me safely re-run downstream transformations without re-downloading raw data.
  - **Why DuckDB for Silver/Gold?** DuckDB is a zero-ops analytical engine which queries Parquet in-place and lets me iterate rapidly on cross-jurisdiction modeling and entity resolution without fighting DB migrations while schemas are still settling.
  - **Why defer Postgres until Gold works?** The database must be source-agnostic, that is, it must agree with the source-neutral Gold schema. Introducing it earlier comes with a lot of work because it requires changing the tables as more sources are explored and integrated.
- **How:** Each XML source is normalized into multiple relational Parquet tables (entities.parquet, aliases.parquet, addresses.parquet, etc.) under `data/bronze/source=<name>/publish_date=<date>/`, then the Parquet files are queried with DuckDB.
- **Trade-offs:**
  - Deferring Postgres means no enforced foreign-key constraints or live pg_trgm screening until the Gold model is complete.
  - Using two engines (DuckDB for ELT + Postgres for serving) adds one extra load step compared to doing everything inside Postgres, in exchange for cleaner separation between batch analytics and operational serving.
