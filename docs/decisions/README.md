# Architectural Decisions

All the decisions taken for the project are listed here. Each decision shows what the decision is, why it was made, and how it was implemented.

Each file is one decision. A decision file is not deleted. If there is a change in a prior decision, a new decision file replaces it, and the old decision file shows this in its status line.

| # | Decision |
|---|---|
| 1 | [Local medallion architecture (Parquet Bronze -> DuckDB Silver/Gold) before incorporating Postgres serving layer](0001-local-medallion-before-serving-db.md) |
| 2 | [Project tooling, src layout, and quality gates](0002-tooling-and-quality-gates.md) |
