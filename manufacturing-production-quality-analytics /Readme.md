# Manufacturing Production & Quality Analytics

An end-to-end **Data Engineering and Analytics project** built using Databricks, PySpark, Delta Lake, Lakeflow Spark Declarative Pipelines, and Databricks Workflows. The project transforms raw manufacturing data into reliable, analytics-ready datasets and delivers business insights through a Databricks AI/BI Dashboard.

## Project Overview

A manufacturing company operates multiple factories and production lines. Its operational data is maintained in separate files covering machines, production activities, quality inspections, and machine downtime.

This project implements an automated data pipeline to ingest, clean, validate, transform, and analyze this data using the **Medallion Architecture (Bronze, Silver, and Gold)**.

The final Gold-layer datasets support manufacturing performance analysis, production monitoring, quality analysis, and downtime reporting.

## Business Problem

Manufacturing teams need reliable information to understand production output, machine performance, product quality, and downtime.

However, raw operational data may contain:

- Missing machine or production identifiers.
- Duplicate production records.
- Inconsistent factory and product information.
- Invalid production quantities.
- Incorrect dates and timestamps.
- Defective units exceeding inspected units.
- Invalid downtime duration.

These issues can affect reporting accuracy and business decisions.

**Objective:** Build a repeatable data pipeline that converts raw manufacturing data into validated datasets for business analysis.

## Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Data engineering platform |
| PySpark | Data processing and transformation |
| Delta Lake | Data storage |
| Auto Loader | Incremental file ingestion |
| Lakeflow Spark Declarative Pipelines | Pipeline development and execution |
| Medallion Architecture | Bronze, Silver, and Gold data organization |
| Databricks Workflows | Workflow orchestration |
| Databricks AI/BI Dashboard | Data visualization and reporting |
| SQL | Data analysis and validation |

## Project Architecture

The project follows the Medallion Architecture.

![Manufacturing Data Pipeline Architecture](architecture/manufacturing_architecture.png)

**Pipeline Flow:**

Source CSV Files → Bronze Layer → Silver Layer → Gold Layer → AI/BI Dashboard

Databricks Workflows orchestrate pipeline execution and optional validation tasks.

## Source Datasets

The project uses four CSV files:

| Dataset | Description |
|---|---|
| `machines.csv` | Machine master information |
| `production.csv` | Production activities and output |
| `quality_inspections.csv` | Product quality inspection records |
| `machine_downtime.csv` | Machine downtime information |

## Medallion Architecture Implementation

### 1. Bronze Layer – Raw Data Ingestion

The Bronze layer stores raw data ingested from the four source CSV files using Databricks Auto Loader.

**Key activities:**
- Ingest source CSV files into Databricks.
- Preserve original source values.
- Keep source columns as strings during raw ingestion.
- Add ingestion metadata.
- Capture source file name and ingestion timestamp.

**Bronze Tables:**

- `bronze_machines`
- `bronze_production`
- `bronze_quality_inspections`
- `bronze_machine_downtime`

### 2. Silver Layer – Data Cleaning & Validation

The Silver layer prepares reliable records for analytics.

**Key activities:**
- Data type casting and standardization.
- Handling missing and invalid values.
- Identifying duplicate records.
- Validating identifiers and relationships.
- Applying business validation rules.
- Separating valid and rejected records.

Each source dataset is processed into validated staging data, valid records, and rejected records.

**Silver Tables:**

- `silver_machines`
- `silver_machines_rejected`
- `silver_production`
- `silver_production_rejected`
- `silver_quality_inspections`
- `silver_quality_inspections_rejected`
- `silver_machine_downtime`
- `silver_machine_downtime_rejected`

### 3. Gold Layer – Business Analytics

The Gold layer contains aggregated and analytics-ready datasets for reporting.

| Gold Table | Purpose |
|---|---|
| `gold_daily_production` | Daily production analysis |
| `gold_machine_performance` | Machine-level performance analysis |
| `gold_quality_analysis` | Product quality and defect analysis |
| `gold_downtime_analysis` | Machine downtime analysis |

**Key metrics include:**
- Total units produced.
- Total ideal production units.
- Production performance percentage.
- Total run minutes.
- Total downtime minutes.
- Total inspected units.
- Total defective and good units.
- Defect rate percentage.
- Total downtime events.

## Pipeline Development & Orchestration

### Lakeflow Spark Declarative Pipelines

A Lakeflow Spark Declarative Pipeline manages the Bronze, Silver, and Gold dataset definitions and their dependencies.

### Databricks Workflows

Databricks Workflows manages the execution sequence.

**Workflow tasks:**

1. Execute the Lakeflow SDP pipeline.
2. Run optional post-pipeline validation.
3. Confirm successful execution.

A schedule can be configured after the initial pipeline testing.

## Dashboard – Manufacturing Analytics

The Databricks AI/BI Dashboard is designed with three pages.

### Page 1 – Production Overview

**KPIs and analysis:**
- Total Units Produced.
- Total Ideal Units.
- Production Performance %.
- Production trends.
- Actual vs. ideal production.
- Factory-wise production.
- Product category-wise production.

### Page 2 – Machine Performance

**KPIs and analysis:**
- Total Production Runs.
- Total Run Minutes.
- Total Downtime Minutes.
- Machine-wise production.
- Machine performance percentage.
- Machine-wise downtime.
- Factory and production-line comparisons.

### Page 3 – Quality & Downtime

**KPIs and analysis:**
- Total Inspected Units.
- Total Defective Units.
- Total Good Units.
- Defect Rate %.
- Defects by product.
- Defect type distribution.
- Downtime by reason.
- Machine-wise downtime.

## Business Questions Answered

This project is designed to answer the following questions:

1. How many units were produced?
2. What is the actual output compared with ideal production?
3. Which factory produced the highest output?
4. Which product category contributes the most production?
5. Which machine produced the highest output?
6. Which machines have the highest downtime?
7. What is the overall defect rate?
8. Which defect type occurs most frequently?
9. Which products have the highest defective units?
10. What are the major reasons for downtime?
11. How many records were rejected?
12. How much source data was successfully processed?

## Data Quality & Validation

Data quality checks are applied throughout the pipeline.

- Validate required identifiers.
- Check duplicate records.
- Validate production quantities.
- Check defective units against inspected units.
- Validate dates and timestamps.
- Validate downtime duration.
- Separate valid and rejected records.
- Reconcile Silver and Gold production totals.
- Reconcile quality and downtime metrics.
- Handle zero denominators in percentage calculations.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Building an end-to-end data engineering pipeline.
- Ingesting CSV files using Databricks Auto Loader.
- Implementing Bronze, Silver, and Gold layers.
- Transforming data using PySpark.
- Applying data quality and validation rules.
- Creating analytics-ready Gold tables.
- Developing Lakeflow Spark Declarative Pipelines.
- Orchestrating tasks using Databricks Workflows.
- Creating business-focused dashboards.

## Project Scope

This is an intermediate-level, file-based manufacturing analytics project.

The scope focuses on data ingestion, transformation, data quality, aggregation, orchestration, and reporting. Advanced machine learning, predictive maintenance, Kafka, and complex real-time monitoring are outside the project scope.

## Repository Structure

```text
manufacturing-production-quality-analytics/
│
├── README.md
│
├── architecture/
│   └── manufacturing_architecture.png
│
├── notebooks/
│   ├── bronze_layer
│   ├── silver_layer
│   ├── gold_layer
│   └── data_validation
│
├── dashboard/
│   └── dashboard_screenshots/
│
└── documentation/
    └── project_documentation.pdf
```

*The structure above is a suggested organization. Keep only the folders and files that you actually upload to this repository.*

## Conclusion

This project demonstrates how raw manufacturing data can be transformed into structured, validated, and analytics-ready information using modern data engineering technologies.

By implementing the Medallion Architecture, Lakeflow Spark Declarative Pipelines, and Databricks Workflows, the solution provides a structured approach to manufacturing production, machine performance, quality, and downtime analytics.

---

**Project Domain:** Manufacturing & Data Engineering  
**Platform:** Databricks  
**Architecture:** Medallion Architecture  
**Reporting:** Databricks AI/BI Dashboard
