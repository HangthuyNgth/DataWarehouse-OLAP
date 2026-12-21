# Data Warehouse & OLAP - Hospital

End-to-end **Reporting Database & Data Integration** portfolio project built with **PostgreSQL** and **Python**, combining three healthcare data sources to simulate multi-system HIS integration, dimensional modeling (Star Schema), ETL/ELT loading, data quality checks, and OLAP reporting.

## Data Sources (Multi-Source Integration)
1. **Kaggle — Hospital Management Dataset** (`kanakbaghel/hospital-management-dataset`, e.g., `treatments.csv` and related tables): acts as an external/legacy hospital operational reference source.
2. **Synthea (Synthetic Health Data Generator)**: generates realistic longitudinal EHR CSV tables (`patients`, `encounters`, `conditions`, `procedures`, etc.) without PII exposure.
3. **Python Synthetic & Dirty Generator (`etl/generate_dirty_batch.py`)**: simulates incremental/delta feeds (`HIS_OLD` CSV & `HIS_NEW` JSON) with intentional anomalies (duplicate IDs, missing foreign keys, date format drift, billing mismatches) to test reconciliation and quarantine logic.

## Architecture
- `staging`: raw ingestion tables per source (`kaggle_*`, `synthea_*`, `his_delta_*`).
- `dw`: OLAP Star Schema (`dim_date`, `dim_patient` with SCD Type 2, `dim_department`, `dim_service`, `fact_encounters`, `fact_billing`).
- `audit`: `etl_audit_log`, `stg_rejects` (quarantine rows), and `recon_summary` (source vs. DW variance).

## Repository Structure
```text
├── data/
│   ├── raw/                 # Downloaded Kaggle & Synthea exports (gitignored)
│   └── sample/              # Small committed fixtures for quick verification
├── docs/
│   ├── architecture.drawio
│   ├── erd_star_schema.puml
│   ├── source_to_target_mapping.csv
│   └── runbook.md
├── sql/
│   ├── 01_init_schemas.sql
│   ├── 02_staging_ddl.sql
│   ├── 03_dw_ddl.sql
│   ├── 04_audit_ddl.sql
│   ├── 05_reconciliation.sql
│   ├── 06_olap_views.sql
│   └── 07_rbac_backup_notes.sql
├── etl/
│   ├── db.py
│   ├── generate_dirty_batch.py
│   ├── ingest_kaggle.py
│   ├── ingest_synthea.py
│   ├── transform_load_dw.py
│   └── run_pipeline.py
├── tests/
│   └── test_data_quality.py
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md