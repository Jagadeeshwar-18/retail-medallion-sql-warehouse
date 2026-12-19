# Enterprise Medallion SQL Data Warehouse

End-to-end **SQL Server Data Warehouse** built using the **Medallion Architecture** (Bronze -> Silver -> Gold). Consolidates raw CRM and ERP CSV exports, applies data quality cleaning and standardization, and exposes a Star Schema modeled for BI and SQL analytics.

## Architecture

```mermaid
flowchart LR
    A[CRM & ERP CSVs] --> B[Bronze Layer<br/>Raw Tables]
    B --> C[Silver Layer<br/>Cleaned & Standardized]
    C --> D[Gold Layer<br/>Star Schema Views]
    D --> E[BI & SQL Analytics]
```

- **Bronze Layer:** Raw full loads (Truncate & Insert) via `bronze.load_bronze` from 6 CRM/ERP CSV sources.
- **Silver Layer:** Null handling, primary key deduplication, standardization, type casting, and derived columns via `silver.load_silver`.
- **Gold Layer:** Star Schema views (`gold.dim_customers`, `gold.dim_products`, `gold.fact_sales`).

## Project Structure

```text
retail-medallion-sql-warehouse/
|-- 00_setup/         # Setup guides and Docker Compose config
|-- 01_datasets/      # Source CRM and ERP CSV files
|-- 02_docs/          # Data catalog, naming conventions, requirements, reference diagrams
|-- 03_scripts/       # init_database.sql + bronze/, silver/, gold/ SQL scripts
`-- 04_tests/         # Silver and Gold data quality validation scripts
```

## Quick Start (Windows PowerShell)

1. Copy `.env.example` to `.env` and set your local SQL Server password.
2. Place `01_datasets` at `C:\sql\dwh_project\01_datasets\` (or update the 6 `BULK INSERT` paths in `03_scripts/bronze/proc_load_bronze.sql`).
3. Execute scripts in order:
   - `03_scripts/init_database.sql`
   - `03_scripts/bronze/ddl_bronze.sql` and `proc_load_bronze.sql`
   - `03_scripts/silver/ddl_silver.sql` and `proc_load_silver.sql`
   - `03_scripts/gold/ddl_gold.sql`
   - `04_tests/quality_checks_silver.sql` and `quality_checks_gold.sql`

## Data Quality & CI

- Automated T-SQL linting runs on every push via GitHub Actions (`.github/workflows/sql-lint.yml`) using `sqlfluff`.
- Run `04_tests/` after loading Silver and Gold layers to verify uniqueness, null rules, date ordering, and referential integrity.

## License

Licensed under the [MIT License](LICENSE).
