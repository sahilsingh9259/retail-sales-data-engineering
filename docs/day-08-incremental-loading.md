# Day 08 – Incremental Data Loading

## Objective
Implemented a date-based incremental ingestion exercise using PySpark and Delta Lake.

## Implementation

### 1. Source Data
- Total source records: 541,909
- Date range: 2010-12-01 to 2011-12-09

### 2. Batch Separation

| Batch | Date Range | Records |
|---|---|---:|
| Initial | Before 2011-12-01 | 516,384 |
| Incremental | From 2011-12-01 | 25,525 |
| Total | Full dataset | 541,909 |

### 3. Delta Lake Ingestion
- Loaded initial batch using Overwrite mode.
- Appended incremental batch using Append mode.
- Validated final Bronze count.

### 4. Batch Tracking
Created `workspace.default.ingestion_batch_log` to track batch IDs, record counts and execution status.

### 5. Idempotency Test
Implemented a reusable loading function with a batch-status check.

- First execution: 2 test records loaded.
- Second execution with the same batch ID: skipped.
- Idempotency test: PASS.

### 6. Cleanup and Validation
- Removed artificial test records.
- Removed test batch log entries.
- Final Bronze count: 541,909.
- Final batch log contains 2 successful batch entries.

## Important Learning
- Full vs incremental ingestion
- Delta Append
- Batch tracking
- Idempotency
- Data validation

## Limitations
This is a sequential batch-level idempotency demonstration, not a production-grade exactly-once implementation. Atomic transaction handling, concurrent-run protection, recovery and automated source tracking remain future improvements.