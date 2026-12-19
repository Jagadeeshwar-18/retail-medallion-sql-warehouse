# Changelog

## [1.0.0] - 2026-12-19
### Added
- Medallion SQL Server warehouse layers (Bronze, Silver, Gold Star Schema).
- Data quality validation scripts in `04_tests/`.
- GitHub Actions workflow for automated T-SQL linting with `sqlfluff`.
- `.env.example`, `CONTRIBUTING.md`, and Mermaid architecture README.

### Fixed
- Decoupled hardcoded `MSSQL_SA_PASSWORD` in Docker Compose.
- Fixed procedure casing typo in `03_scripts/silver/proc_load_silver.sql`.
- Added missing trailing semicolon in `04_tests/quality_checks_gold.sql`.
- Fixed truncated descriptions in `02_docs/data_catalog.md` and broken arrows in `02_docs/naming_conventions.md`.