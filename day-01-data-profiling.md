# **Day 1 – Retail Sales Data Engineering Project**

Technical Documentation | Data Understanding & Profiling

## **1. Project Overview**

We started working on an end-to-end Retail Sales Data Engineering project using the **UCI Online Retail Dataset**.

The objective of Day 1 was to understand the source data, inspect its structure, identify data-quality issues and establish an initial data-quality baseline before implementing the ingestion and transformation pipeline.

**Dataset:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

## **2. Source Dataset Understanding**

We loaded the original Excel dataset (`Online Retail.xlsx`) into a Pandas DataFrame using Python.

```python
import pandas as pd

df = pd.read_excel(file_path)
```

We used `pd.read_excel()` to read the Excel source file and load its records into memory for initial data exploration.

### **Dataset structure**

# **541,909**

Total records (rows)

# **8**

Total columns

**Dataset columns**

| Column      | Description               |
| ----------- | ------------------------- |
| InvoiceNo   | Transaction identifier    |
| StockCode   | Product identifier        |
| Description | Product description       |
| Quantity    | Purchased quantity        |
| InvoiceDate | Transaction date and time |
| UnitPrice   | Price per unit            |
| CustomerID  | Customer identifier       |
| Country     | Customer location         |

## **3. Data Exploration**

After loading the dataset, we performed initial data exploration to understand its structure and content.

We used the following commands:

```python
df.shape
df.columns.tolist()
df.dtypes
df.head(5)
```

**What we investigated:**

- Total number of records and columns.
- Available column names.
- Data types of individual columns.
- Sample records to understand the source data.

### **Data types identified**

| Data type | Columns                                    |
| --------- | ------------------------------------------ |
| Object    | InvoiceNo, StockCode, Description, Country |
| Integer   | Quantity                                   |
| Float     | UnitPrice, CustomerID                      |
| Datetime  | InvoiceDate                                |

One observation: `CustomerID` is currently represented as a floating-point column because it contains missing values.

## **4. Data Quality Assessment**

We performed data-quality checks to identify missing values, duplicate records and potentially invalid business values.

### **A. Missing Value Analysis**

Code used:

```python
df.isnull().sum()
```

Results:

| Column      | Missing records |
| ----------- | --------------- |
| Description | 1,454           |
| CustomerID  | 135,080         |

**Observation:** CustomerID has a significant number of missing records. These records will require special consideration during customer-level analysis.

### **B. Duplicate Record Detection**

Code used:

```python
df.duplicated().sum()
```

5,268 duplicate records detected

We identified 5,268 duplicate rows based on all columns.

We have not removed them because the original source data must remain unchanged in the Bronze layer.

### **C. Business Value Validation**

We investigated unusual values in the Quantity and UnitPrice columns.

```python
(df["Quantity"] < 0).sum()

(df["UnitPrice"] <= 0).sum()
```

Results:

| Validation                 | Records |
| -------------------------- | ------- |
| Negative Quantity          | 10,624  |
| Zero or negative UnitPrice | 2,517   |

**Observations:**

- Negative quantities may represent product returns or cancellations.
- Zero or negative prices require further investigation.
- These records should not be automatically deleted without understanding their business meaning.

## **5. Business-Level Data Profiling**

We performed additional analysis to understand the business dimensions available in the dataset.

Code used:

```python
df["Country"].nunique()
df["CustomerID"].nunique()
df["StockCode"].nunique()
```

We also identified the transaction date range:

```python
df["InvoiceDate"].min()
df["InvoiceDate"].max()
```

### **Results**

# **38**

**Countries**

# **4,372**

**Unique customers**

# **4,070**

**Unique products**

## **2010–2011**

**Transaction period**

**Transaction date range:**

- Start: 1 December 2010, 08:26
- End: 9 December 2011, 12:50

This helped us understand the dataset's geographical coverage, customer base, product diversity and historical transaction period.

## **6. Data Profiling Summary**

We consolidated the profiling results into a Python dictionary for structured reporting.

```python
data_profile = {
    "total_records": df.shape[0],
    "total_columns": df.shape[1],
    "unique_countries": df["Country"].nunique(),
    "unique_customers": df["CustomerID"].nunique(),
    "unique_products": df["StockCode"].nunique(),
    "missing_customer_ids": df["CustomerID"].isnull().sum(),
    "missing_descriptions": df["Description"].isnull().sum(),
    "duplicate_records": df.duplicated().sum(),
    "negative_quantities": (df["Quantity"] < 0).sum(),
    "invalid_prices": (df["UnitPrice"] <= 0).sum()
}

for key, value in data_profile.items():
    print(f"{key}: {value}")
```

This provided a consolidated baseline of the dataset's initial quality and business characteristics.

## **7. Technical Decisions for the Next Phase**

Based on our findings, we established the following implementation approach:

**Bronze Layer – Raw Data**

- Preserve original source records.
- Maintain source data without applying cleaning transformations.
- Implement ingestion using PySpark and Delta Lake.

**Silver Layer – Data Transformation**

- Investigate and handle duplicate records.
- Handle missing values.
- Validate Quantity and UnitPrice.
- Apply appropriate data types and transformation rules.

**Gold Layer – Business Analytics**

- Sales performance analysis.
- Product-level aggregations.
- Customer-level analysis.
- Country-wise sales analysis.

*Note: These are our planned implementation decisions, not completed pipeline components.*

## **8. Day 1 Learning Outcomes**

By completing Day 1, we gained practical experience with:

1. Reading Excel source data using Python and Pandas.
2. Understanding DataFrame structure and data types.
3. Performing missing-value analysis.
4. Identifying duplicate records.
5. Performing basic business-rule validation.
6. Understanding source-data quality before ingestion.
7. Establishing a baseline for downstream transformations.

## **What comes next – Day 2**



Upcoming

**PySpark and Bronze Layer Implementation**



Our next technical objectives:

1. Understand the difference between Pandas and PySpark.
2. Understand SparkSession and Spark DataFrames.
3. Read source data using Spark.
4. Create the Bronze Delta table.
5. Validate record counts and schema.
6. Verify that the ingested data is preserved correctly.