# CitiBike NYC Fabric Lakehouse Project

Welcome to the **CitiBike NYC Fabric Lakehouse** project, where I demonstrate a full pipeline using Microsoft Fabric, PySpark, and Delta Lake to ingest, cleanse, transform, and model ride data with **dimensional modeling**.

Explore the navigation on the left to dive into architecture, code, and project design insights.

- Overview
- Architecture
- Ingestion
- Transformation & DQ
- Modeling (DimFact)
- Future Plans

# Overview

This project showcases how to implement a modern **Lakehouse** data platform using:

- Microsoft Fabric (Notebooks, Lakehouses, Pipelines)
- Delta Lake ACID storage
- PySpark transformations and Spark SQL
- Star schema modeling (dimensions + fact tables)

Key features include:
- Bronze → Silver → Gold layering (Medallion Architecture)
- Incremental ingestion via filenames and SHA256 hashing
- Data quality checks to handle erroneous trip records
- Scalable design for future integrations (weather, multi-city)

# Architecture Design

See the full system design diagram here: **[Architecture Diagram]** (add link to PNG)

### Layers & Flow

| Layer   | Description |
|---------|-------------|
| Landing | Raw CSV ingestion into Lakehouse zone |
| Bronze  | Raw Delta tables for ingestion |
| Silver  | Cleansed & validated trip records |
| Gold    | Dimensional modeling: Fact + Dimensions |
| Consumer| Reporting tools (Power BI, Notebooks, APIs) |

### Tools & Platform

- **Azure Data Lake Storage (ADLS Gen2)**
- **Azure Databricks / Synapse Spark**
- **Fabric Pipelines** for orchestration
- **Delta Lake** for ACID and schema enforcement

### Design Decisions

- Centralized, source-system-aligned architecture for traceability
- Metadata adherence with `source_system`, `ingestion_date`, and `hash_id`
- Built for extensibility—future sources and external datasets planned

# Ingestion (Bronze Layer)

- Uses a landing folder structure parameterized by `domain`, `project`, `data source`, and `entity`.
- Reads raw CSV files using a predefined schema.
- Adds metadata columns:
  - `FileName`
  - `ProcessingTime`
  - `SourceSystem`
  - `IngestionDate`
  - `HASH_ID` (SHA‑256)
- Filters already-processed files based on filename list.
- Appends new records to **bronze raw delta table**.

# Transformation & Clean-up (Before Silver)

### Data Quality Filtering

Checks applied:
- Trip duration must be > 0 minutes
- Station IDs must exist and not be same for start/end
- Filters out invalid station IDs (e.g. non-numeric cases)

### Cleaning Logic

- Corrects malformed station IDs (e.g. `_Pillar` suffixes)
- Joins multiple cleaning steps to arrive at final silver-ready DataFrame
- Creates `vw_trips` view with enrichments and cleansed records

# Modeling Layer (Silver → Gold)

Uses `MERGE INTO` logic to update or insert records into silver:

```sql
MERGE INTO citibikes_silver.trips AS tgt
USING vw_trips AS src
ON tgt.RideId = src.RideId
WHEN MATCHED AND src.HASH_ID <> tgt.HASH_ID THEN
    UPDATE ...
WHEN NOT MATCHED THEN
    INSERT ...


---

## Dimensional Model (dimfact)

```markdown
# Dimensional Modeling (Gold Layer)

Star schema includes:

- **FactTrips**: fact table at ride-level
- **DimDate**: date dimension generated using calendar logic
- **DimStation**: station metadata (start + end)
- **DimUser**: user segmentation (member vs casual)

Use cases:
- Ride durations by date, user type
- Station usage trends
- BI dashboards and advanced analytics
- Potential integration of weather or city transit data


# Roadmap & Enhancements

Future enhancements planned include:

- [ ] Enrich station metadata using historical SCD logic
- [ ] Add SCD Type‑2 dimension support for operational change tracking
- [ ] Integrate weather or external data sources for correlation
- [ ] Build predictive analytics (e.g. ride demand forecasting)
- [ ] Automate deployment with Fabric pipelines or GitHub Actions



# About

**Author**: Patrick okare 
**GitHub**:  
**LinkedIn**: https://www.linkedin.com/in/patrickokare/
**Blog**: [[Medium / Data Engineering Stories]  ](https://medium.com/@karetech)

This project is open-source and for **educational use** only. Data courtesy of **NYC CitiBike System Data**.







