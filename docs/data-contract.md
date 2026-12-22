# Data Contract — Olist Order Items

## 1. Overview

- Project: Data Ingestion Platform
- Target release: v1.0.0 — Python Core
- Contract version: 1.0
- Status: Draft

## 2. Purpose

TODO: It's an explicit, versioned agreement between data products".

## 3. Data Source

- Dataset: Olist Brazilian E-Commerce
- File: olist_order_items_dataset.csv
- Format: CSV
- Encoding: UTF-8
- Delimiter: Coma(,)

## 4. Data Schema

| Field | Data type | Required | Constraints |
| --- | --- | --- | --- |
| order_id | string | YES | Non-empty (trimmed, no whitespace-only strings) |
| order_item_id | integer | YES | x > 0 |
| product_id | string | YES | No empty (trimmed, no whitespace-only strings) |
| seller_id | string | YES | No empty (trimmed, no whitespace-only strings) |
| shipping_limit_date | datetime | YES | Valid date (e,g., DD/MM/YYYY hh:mm:ss) |
| price | decimal | YES | x > 0 |
| freight_value | decimal | YES | x >= 0 |

## 5. Business Key

The composite Key (order_id, order_item_id) uniquely identifies each order item line within each order.

## 6. File Validation Rules

| ID | Scenario | Expected behavior |
| --- | --- | --- |
| FV-001 | File not found | The system rejected the file. |
| FV-002 | Empty file | The system rejected the file due to an invalid format. |
| FV-003 | Missing required headers | The system rejected the file due to an invalid format. |
| FV-004 | Additional headers | The system accepts the file but ignores additional headers. |
| FV-005 | Headers in different order | The system accepts the file |
| FV-006 | Duplicate headers | The system rejected the file due to an invalid format. |
| FV-007 | Invalid encoding | The system rejected the file due to an invalid format. |
| FV-008 | File without data rows | The system rejected the file due to an invalid format. |

## 7. Record Validation Rules

| ID | Field | Rule | Expected behavior |
| --- | --- | --- | --- |
| RV-001 | order_id | Must be a non-empty, no whitespace-only strings | Reject the record and report a validation error. |
| RV-002 | order_item_id | Must be a non-empty positive integer. | Reject the record and report a validation error. |
| RV-003 | product_id | Must be a non-empty, no whitespace-only strings | Reject the record and report a validation error. |
| RV-004 | seller_id | Must be a non-empty, no whitespace-only strings | Reject the record and report a validation error. |
| RV-005 | shipping_limit_date | Must be DD/MM/YYYY hh:mm:ss format | Reject the record and report a validation error. |
| RV-006 | price | Must be a valid finite decimal greater than zero. | Reject the record and report a validation error if the rule is violated. |
| RV-007 | freight_value | Must be a valid finite decimal greater than zero. | Reject the record and report a validation error if the rule is violated. |

## 8. Duplicate Handling

### Exact duplicates

An exact duplicate is a record that shares the same business key and identical field values with another record.

The system must not delete or discard duplicate records. Instead, it must retain them and mark them as duplicates for auditing and traceability purposes.

Duplicate records must be excluded from the accepted records and associated with the original record.

The system must continue processing the remaining records.

### Conflicting duplicates

A conflicting duplicate occurs when two or more valid records share the same business key but contain different normalized values in one or more fields.

The system must retain all records associated with the conflicting business key for auditing and traceability purposes.

All records associated with the conflicting business key must be marked as conflicting duplicates and excluded from the accepted records.

The system must not automatically overwrite, merge, or delete conflicting records.

The system must report the conflict, including the business key and the fields containing different values.

The system must continue processing the remaining records.

Conflict resolution is outside the scope of Python Core v1.0.0.

## 9. Error Handling

### 9.1. Fatal Errors

Fatal errors are errors that prevent the system from completing the ingestion process reliably.

TODO: Define the expected behavior when a fatal error occurs.

### 9.2. Record-Level Errors

Record-level errors are errors that affect individual records.

TODO: Define how invalid records must be handled.

TODO: Define whether the system must continue processing the remaining records.

### 9.3. Error Structure

Each reported error must contain sufficient information to identify and understand the issue.

| Field | Data type | Description |
| --- | --- | --- |
| error_code | | |
| rule_id | | |
| row_number | | |
| field | | |
| value | | |
| message | | |

### 9.4. Multiple Errors

TODO: Define how multiple validation errors within the same record must be reported.

TODO: Define how invalid records and individual errors must be counted.

### 9.5. Error Messages

Error messages must be clear, descriptive, and associated with a stable error code.

| Error code | Message template |
| --- | --- |
| FILE_NOT_FOUND | |
| EMPTY_FILE | |
| MISSING_HEADERS | |
| REQUIRED_FIELD | |
| INVALID_DATA_TYPE | |
| INVALID_DATE | |
| INVALID_VALUE | |
| EXACT_DUPLICATE | |
| CONFLICTING_DUPLICATE | |

## 10. Ingestion Summary

The system must generate an ingestion summary for each ingestion attempt.

The summary must provide sufficient information to evaluate the processing outcome, data quality, record classification, and reported errors.

### 10.1. Summary Fields

| Field | Data type | Nullable | Description |
| --- | --- | --- | --- |
| ingestion_batch_id | UUID | Yes | Unique identifier of the ingestion batch. Null if the input file fails initial validation. |
| file_name | String | No | Name of the input file. |
| status | String | No | Final status of the ingestion attempt. |
| is_partial | Boolean | No | Indicates whether the summary contains partial processing results. |
| total_records | Integer | No | Total number of records read, excluding headers. |
| valid_records | Integer | No | Number of records classified as valid. Provisional when is_partial is true. |
| invalid_records | Integer | No | Number of records rejected due to validation errors. |
| exact_duplicate_records | Integer | No | Number of records excluded due to exact duplication. |
| conflicting_duplicate_records | Integer | No | Number of individually valid records quarantined due to conflicting values. |
| validation_error_count | Integer | No | Total number of reported record-level validation errors. |
| fatal_error_count | Integer | No | Total number of reported fatal errors. |
| started_at | Datetime | No | Timestamp indicating when the ingestion attempt started. |
| finished_at | Datetime | No | Timestamp indicating when the ingestion attempt ended. |

### 10.2. Ingestion Status

The ingestion status must be one of the following:

- **COMPLETED:** Processing was completed successfully, and all records were accepted.
- **COMPLETED_WITH_ISSUES:** Processing was completed, but one or more records were rejected or quarantined.
- **FAILED:** A fatal error prevented the ingestion process from starting or completing.

An ingestion process containing only invalid records must be classified as COMPLETED_WITH_ISSUES, provided that no fatal error occurred.

### 10.3. Consistency Rules

The following rules must apply to all ingestion summaries:

- All counters must be non-negative integers.
- Validation errors, fatal errors, and duplicate records must be counted separately.
- Duplicate records must not increase the validation error count.
- A record containing multiple validation errors must be counted as a single invalid record.
- Each detected validation error must increase the validation error count independently.
- The finished_at timestamp must be greater than or equal to the started_at timestamp.

For completed ingestion processes, the following additional rules must apply:

- Each record must belong to exactly one final classification.
- Exact and conflicting duplicate records must not be counted as accepted records.
- The total number of records must equal the sum of valid, invalid, exact duplicate, and conflicting duplicate records.
- The is_partial field must be false.
- The fatal_error_count must be zero.

### 10.4. Audit and Traceability

The system must retain accepted, invalid, exact duplicate, and conflicting duplicate records in the ingestion result.

Invalid and duplicate records must remain available for inspection without being included in the accepted dataset.

The system must preserve the original record values for auditing and diagnostic purposes.

Persistent audit storage is outside the scope of Python Core v1.0.0.

### 10.5. Failed Ingestion

When a fatal error occurs, the system must report the ingestion status as FAILED and provide the corresponding error details.

The fatal_error_count must be greater than zero.

If a fatal error occurs before record processing begins, all record counters must remain zero, and is_partial must be false.

If a fatal error occurs after record processing begins, the system must preserve the available partial counters for diagnostic purposes.

When partial processing results are available, is_partial must be set to true.

Partial counters and record classifications must not be considered final.

Partially processed records must not be returned as finalized accepted records.

### 10.6. Batch Identification

The system must generate an ingestion batch ID only after the input file passes the initial file validation rules.

If the input file fails initial validation:

- The ingestion_batch_id must be null.
- The ingestion status must be FAILED.
- The corresponding fatal error must be reported.

If a fatal error occurs after the ingestion batch ID has been generated, the system must preserve the assigned identifier.

Each ingestion batch ID must be unique.

## 11. Acceptance Criteria

- [ ] Required headers are defined.
- [ ] Data types and constraints are defined.
- [ ] Business key is defined.
- [ ] File validation rules are defined.
- [ ] Record validation rules are defined.
- [ ] Duplicate handling is defined.
- [ ] Error handling is defined.
- [ ] Ingestion summary is defined.
- [ ] Expected results for sample files are documented.

## 12. Out of Scope

- Database persistence.
- REST APIs.
- Background jobs.
- Cloud infrastructure.
- Cross-file referential integrity.
