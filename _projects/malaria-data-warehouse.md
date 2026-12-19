---
title: Malaria data warehouse
summary: A layered ELT pipeline and star-schema warehouse that turns wide, header-encoded monthly health exports into tables ready for analysis.
status: In progress
stack: [Python, pandas, SQL Server, T-SQL, SQL Server Agent, Power BI, SSAS Tabular]
repo: https://github.com/bashirssimbwa/malaria_DataWareHouse
order: 1
---
## The problem

The source is a DHIS2-style export: one row per organisation unit and roughly 480 metric columns per yearly file. Each column header packs the indicator, age group, sex, month and year into one long string. That shape is hard to query, and the SQL Server import wizard struggled with the header lengths and types. I treated it as an engineering problem rather than a cleaning chore.

## Design

| Layer | What it does | How |
|---|---|---|
| Bronze | Lands each yearly file as received | Python (pandas, SQLAlchemy, pyodbc) |
| Silver | Unpivots header-encoded columns into rows in a permanent staging table | Stored procedure with dynamic SQL and `CROSS APPLY (VALUES ...)` |
| Gold | Star schema: case and population facts, date, geography, age group and gender dimensions | Stored procedures; geography carries `ValidFrom`, `ValidTo` and `IsCurrent` for slowly changing history |
| Serving | Views as a presentation layer for reports | Power BI reports; SSAS Tabular model in progress |

## Operations

- A SQL Server Agent job runs the ingestion step, then an orchestrator procedure that calls each stage.
- Each run gets a batch ID. Start, success and failure are written to an audit table, errors are caught and logged, and the failure is re-raised so the job reports it.
- SQL checks look for duplicates and missing values. Records that fail go to a non-compliant view for review.

## Decisions and problems

- **Code-first ingestion.** Import-wizard column limits pushed me to Python for the landing step.
- **Separate landing zone and warehouse.** Raw data and modelled data live in different databases so each can be rebuilt on its own.
- **Population as a dimension.** Rates need a denominator, so population is its own fact keyed to date and geography.

The write-ups for each problem are in the repository's `Problems Found` folder.

## Status

| Part | Status |
|---|---|
| Python ingestion to bronze | Working. Being changed from replace-on-load to idempotent, append-only loads |
| Bronze to silver, silver to gold | Working |
| Orchestration and audit logging | Working |
| SQL data quality checks | Working |
| Slowly changing dimensions | Implemented. Test fixtures for changed attributes are being added |
| dbt tests | Planned. Only the project scaffold exists |
| SSAS Tabular model and Power BI | In progress. Model defined, report connection being debugged |
| Synthetic data generator, CI, Docker | Planned |
| Weather API ingestion and spatial statistics | Planned |

## About the data

The source data is aggregate monthly counts at district level. It was shared with me privately, so I do not redistribute it. The repository is being changed to ship a generator that produces synthetic data in the same layout, so anyone can run the pipeline end to end.
