# End-to-End Retail Sales Data Engineering Project

An end-to-end Data Engineering project built using **PySpark, Databricks, Delta Lake, and SQL**. This project processes retail transaction data through a Medallion Architecture (Bronze, Silver, and Gold), performs data quality validations, and orchestrates notebook execution using Databricks Workflows.

## Project Overview

The objective of this project is to build a structured data pipeline that transforms raw retail transaction data into analytics-ready datasets.

**Dataset:** UCI Online Retail Dataset

- Raw records: 541,909
- Columns: 8
- Countries: 38
- Unique customers: 4,372
- Unique products: 4,070

## Architecture

```text
                 Source CSV
                     |
                     v
              Bronze Layer
             Raw Data Ingestion
                     |
                     v
              Silver Layer
       Deduplication & Transformation
                     |
                     v
               Gold Layer
           Business Aggregations
                     |
                     v
             Data Quality
            23 Validation Checks
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming |
| PySpark | Distributed data processing |
| Databricks | Data engineering platform |
| Delta Lake | Storage and table management |
| SQL | Data analysis and validation |
| Git & GitHub | Version control |
| Databricks Workflows | Pipeline orchestration |

## Project Implementation

### 1. Bronze Layer – Data Ingestion

- Loaded raw retail transaction data.
- Created a Bronze Delta table.
- Preserved the original source records.

**Output:** 541,909 records.

### 2. Silver Layer – Data Transformation

- Removed exact duplicate records.
- Identified missing CustomerID and Description values.
- Created data quality flags.
- Classified transactions into business categories.
- Calculated transaction-level revenue using Quantity × UnitPrice.
- Preserved cancellation and special transaction records for traceability.

**Output:** 536,641 records.

### 3. Gold Layer – Business Aggregations

Created four analytical Delta tables:

| Gold Table | Records | Purpose |
|---|---:|---|
| Monthly Sales | 13 | Monthly revenue and order analysis |
| Country Sales | 38 | Country-wise performance |
| Product Sales | 4,161 | Product-level sales analysis |
| Customer Sales | 4,338 | Customer-level purchasing analysis |

**Total eligible sales revenue:** £10,642,110.80

### 4. Data Quality & Validation

Implemented 23 validation checks:

- Mandatory column NULL checks
- Duplicate record validation
- Business rule validation
- Revenue reconciliation
- Gold table key integrity

**Latest verified result:** 23 checks passed, 0 failed.

Customer revenue attribution gap is £1,754,901.91 because records with missing CustomerID are excluded from customer-level aggregation.

## Workflow Orchestration

Created a Databricks Job with four dependent notebook tasks:

1. `bronze_ingestion`
2. `silver_transformation`
3. `gold_aggregation`
4. `data_quality`

Each downstream task depends on the successful completion of its upstream task.

**Compute:** Databricks Serverless

**Execution:** Successfully tested through a manual workflow run.

Note: Scheduled execution and incremental ingestion are not implemented yet.

## Repository Structure

```text
retail-sales-data-engineering/
│
├── notebooks/
│   ├── 01_bronze_ingestion.ipynb
│   ├── 02_silver_transformation.ipynb
│   ├── 03_gold_aggregation.ipynb
│   └── 04_data_quality.ipynb
│
├── docs/
│
├── README.md
└── day-01-data-profiling.md
```

## Key Learning Outcomes

- PySpark DataFrame operations and transformations
- Data ingestion using Spark
- Medallion Architecture
- Delta Lake table creation and management
- Data cleansing and transaction classification
- Business aggregations
- Data quality frameworks
- Revenue reconciliation
- Databricks Workflows and task dependencies
- GitHub version control

## Future Improvements

- Incremental data ingestion
- Pipeline execution history and run tracking
- Automated failure notifications
- Scheduled workflow execution
- Advanced SQL analytics

---

**Project Status:** Core ETL pipeline and manual workflow orchestration successfully implemented.

**Author:** Sahil Singh
