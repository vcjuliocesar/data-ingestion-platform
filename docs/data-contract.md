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

TODO: Define fatal errors and record-level errors.

TODO: Define how multiple errors in a single record are reported.

## 10. Ingestion Summary

TODO: Define the output fields and consistency rules.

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
