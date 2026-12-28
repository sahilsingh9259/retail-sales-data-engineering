# End-to-End Retail Sales Data Engineering Project

An end-to-end Data Engineering project built using **Python, PySpark, Databricks, Delta Lake, and SQL**. This project processes retail transaction data through Medallion Architecture (Bronze, Silver, and Gold), implements data quality validations, incremental ingestion, pipeline audit logging, failure handling, and advanced SQL analytics.

## Project Overview

The objective of this project is to build an end-to-end data engineering pipeline that transforms raw retail transaction data into reliable, analytics-ready datasets.

**Dataset:** UCI Online Retail Dataset

### Dataset Profile

| Metric | Value |
|---|---:|
| Raw Records | 541,909 |
| Columns | 8 |
| Countries | 38 |
| Unique Customers | 4,372 |
| Unique Stock Codes | 4,070 |
| Date Range | Dec 2010 – Dec 2011 |

## Architecture

```text
                  Source Data
                 Online Retail
                      |
                      v
               Bronze Layer
             Raw Data Ingestion
                      |
                      v
               Silver Layer
       Deduplication & Transformation
       Business Rules & Data Flags
                      |
                      v
                Gold Layer
          Business-Level Aggregations
                      |
                      v
              Data Quality
            23 Validation Checks
                      |
                      v
            Analytics-Ready Data
```

Additional pipeline capabilities:

- Incremental data ingestion
- Batch-level idempotency checks
- Pipeline execution audit logging
- Failure handling and retry mechanism
- Console-based failure notifications
- Advanced SQL analytics

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming and pipeline logic |
| PySpark | Distributed data processing |
| Databricks | Data engineering platform |
| Delta Lake | Reliable table storage and management |
| SQL | Data analysis and validation |
| Git | Version control |
| GitHub | Source code management |
| Databricks Workflows | Notebook orchestration |

## Project Implementation

### 1. Bronze Layer – Data Ingestion

- Loaded the raw Online Retail dataset.
- Converted the source Excel file into CSV staging data.
- Ingested source records using PySpark.
- Created a Bronze Delta table.
- Preserved original source records, including duplicates and potentially invalid business records.

**Output:** 541,909 records.

Table: `workspace.default.bronze_retail_sales`

### 2. Silver Layer – Data Transformation

Implemented data cleansing and business transformation logic.

- Removed exact duplicate records.
- Identified missing CustomerID and Description values.
- Created data quality flags for missing values.
- Classified transactions into business categories.
- Calculated transaction-level revenue using Quantity × UnitPrice.
- Identified sales-eligible transactions.
- Preserved cancellations, zero-price transactions, and bad-debt adjustments for traceability.

**Transaction Classification:**

| Transaction Type | Records |
|---|---:|
| STANDARD_SALE | 524,878 |
| CANCELLATION | 9,251 |
| ZERO_PRICE_TRANSACTION | 2,510 |
| BAD_DEBT_ADJUSTMENT | 2 |

**Output:** 536,641 records.

Table: `workspace.default.silver_retail_sales`

### 3. Gold Layer – Business Aggregations

Created four analytics-ready Delta tables.

| Gold Table | Records | Purpose |
|---|---:|---|
| Monthly Sales | 13 | Monthly revenue and order analysis |
| Country Sales | 38 | Country-wise sales performance |
| Product Sales | 4,161 | Product-level revenue and quantity analysis |
| Customer Sales | 4,338 | Customer-level purchasing analysis |

**Total eligible sales revenue: £10,642,110.80**

Business metrics include:

- Total Revenue
- Total Orders
- Units Sold
- Average Order Value
- Country Revenue Contribution
- Product Revenue Ranking
- Customer Revenue Ranking

### 4. Data Quality & Validation

Implemented a data quality framework with 23 validation checks.

Validation categories:

- Mandatory column NULL checks
- Duplicate record validation
- Transaction business rule validation
- Sales eligibility validation
- Revenue reconciliation
- Gold table key integrity

**Latest verified result:**

- Total Checks: 23
- Passed: 23
- Failed: 0

Created a persistent Delta table:

`workspace.default.data_quality_report`

**Customer Revenue Attribution Gap:**

Customer-level revenue is £8,887,208.89, compared with total eligible sales revenue of £10,642,110.80.

The difference of £1,754,901.91 is attributable to transactions with missing CustomerID, which are intentionally excluded from customer-level aggregation.

## Incremental Data Ingestion

Implemented a simulated incremental ingestion process using date-based batch splitting.

Features:

- Initial batch ingestion.
- Incremental batch ingestion.
- Batch execution tracking.
- Batch-level idempotency guard.
- Duplicate batch detection and skipping.

Created a batch tracking Delta table:

`workspace.default.ingestion_batch_log`

**Validation:** Tested repeated batch execution to verify that an already successful batch is skipped.

Note: This is a simulated incremental ingestion implementation using the static historical dataset. It does not implement continuous source ingestion, CDC, atomic exactly-once processing, or concurrent batch protection.

## Pipeline Audit Logging

Implemented pipeline execution audit logging using Delta Lake.

Tracked fields include:

- Run ID
- Pipeline Name
- Start Time
- End Time
- Execution Status
- Records Processed
- Error Message

Audit table:

`workspace.default.pipeline_audit_log`

Recorded successful and failed execution scenarios to validate audit logging.

Note: Audit records were generated through notebook-level implementation and simulated tests; automatic integration with Databricks Workflow run events is not implemented.

## Failure Handling & Retry Mechanism

Implemented task-level failure handling and retry logic.

Features:

- Try/except-based error handling.
- Unique Run ID for each execution attempt.
- SUCCESS and FAILED status tracking.
- Configurable retry attempts.
- Audit logging for individual attempts.
- Console-based failure notifications.

**Retry validation:** Tested a task that failed twice due to simulated temporary errors and succeeded on the third attempt.

Note: Retry logic currently handles exceptions generally and is not restricted to transient errors. Notifications are console-based; external email or Microsoft Teams integration is not implemented.

## Advanced SQL Analytics

Implemented analytical SQL queries using Gold Delta tables.

Concepts covered:

- Common Table Expressions (CTEs)
- Window Functions
- RANK()
- DENSE_RANK()
- ROW_NUMBER()
- Running Total using SUM() OVER()
- Previous Month Revenue using LAG()
- Month-over-Month Revenue Change
- Month-over-Month Growth Percentage
- Top 10 Customers by Revenue
- Top 10 Products by Revenue

These queries demonstrate analytical reporting and business-level insights using SQL.

Note: December 2011 is a partial month because the source dataset ends on December 9, 2011.

## Workflow Orchestration

Created a Databricks Job with four dependent notebook tasks:

1. `bronze_ingestion`
2. `silver_transformation`
3. `gold_aggregation`
4. `data_quality`

Each downstream task depends on the successful completion of its upstream task.

**Compute:** Databricks Serverless

**Execution:** Successfully tested through a manual workflow run with all four tasks succeeding.

Note: Scheduled execution is not configured.

## Repository Structure

```text
retail-sales-data-engineering/
│
├── notebooks/
│   ├── 01_bronze_ingestion.ipynb
│   ├── 02_silver_transformation.ipynb
│   ├── 03_gold_aggregation.ipynb
│   ├── 04_data_quality.ipynb
│   ├── 05_incremental_ingestion.ipynb
│   ├── 06_pipeline_audit_logging.ipynb
│   ├── 07_failure_handling_recovery.ipynb
│   └── 08_advanced_sql_analytics.ipynb
│
├── docs/
│   ├── day-01-data-profiling.md
│   ├── day-08-incremental-loading.md
├── README.md
```

## Key Learning Outcomes

- PySpark DataFrame transformations and actions.
- Distributed data processing with Spark.
- Medallion Architecture implementation.
- Delta Lake table creation and management.
- Data cleansing and transaction classification.
- Business-level aggregations.
- Data quality framework development.
- Revenue reconciliation.
- Incremental batch ingestion.
- Pipeline audit logging.
- Failure handling and retry implementation.
- Advanced SQL analytical functions.
- Databricks Workflow orchestration.
- Git and GitHub version control.

## Future Improvements

- Integrate a continuously changing source data feed.
- Implement production-grade CDC and Delta MERGE operations.
- Add atomic batch processing and concurrent execution protection.
- Integrate automated Databricks Workflow run-event tracking.
- Implement selective retries for transient failures.
- Integrate email or Microsoft Teams notifications.
- Configure scheduled workflow execution.
- Add dashboards for business analytics.

---

**Project Status:** Core ETL pipeline, data quality framework, simulated incremental ingestion, audit logging, task-level failure handling, advanced SQL analytics, and manual workflow orchestration successfully implemented and tested.

**Author:** Sahil Singh