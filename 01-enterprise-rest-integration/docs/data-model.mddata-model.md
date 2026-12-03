# Technical Data Model

## 1. Document Information

| Attribute | Details |
|---|---|
| Project | Enterprise REST API Integration Framework |
| Platform | ServiceNow |
| Document Type | Technical Design |
| Version | 1.0 |
| Status | Proposed Design |
| Author | Shabana Nazneen |

## 2. Design Objective

The data model separates business records from
integration transactions to support maintainability,
traceability, security, monitoring and automated retries.

## 3. Application Scope

Proposed application name: Enterprise Integration Demo

The table and field names below are logical names.
Actual scoped API names will be confirmed after
creating the application in ServiceNow Studio.

## 4. Customer Onboarding Request Table

Logical table name: customer_onboarding

Purpose: Store customer onboarding information
and business process status.

| Field | Type | Mandatory |
|---|---|---|
| sys_id | System ID | System generated |
| number | String / Auto Number | Yes |
| customer_name | String (150) | Yes |
| customer_email | Email | Yes |
| external_id | String (100) | Yes before integration |
| state | Choice | Yes |
| integration_status | Choice | Yes |
| sys_created_on | Date/Time | System generated |
| sys_updated_on | Date/Time | System generated |

### Business State Values

| Label | Value |
|---|---|
| Draft | draft |
| Submitted | submitted |
| Approved | approved |
| Cancelled | cancelled |

### Integration Status Values

| Label | Value |
|---|---|
| Not Started | not_started |
| Pending | pending |
| Processing | processing |
| Success | success |
| Failed | failed |

## 5. Integration Transaction Tracker Table

Logical table name: integration_transaction

Purpose: Maintain integration transaction history,
processing status, response information and retry details.

| Field | Type | Mandatory |
|---|---|---|
| sys_id | System ID | System generated |
| source_record | Reference | Yes |
| correlation_id | String (100) | Yes |
| idempotency_key | String (150) | Yes |
| operation | String (100) | Yes |
| request_payload | Large String | No |
| response_payload | Large String | No |
| http_status | Integer | No |
| status | Choice | Yes |
| retry_count | Integer | Yes |
| max_retries | Integer | Yes |
| next_retry_at | Date/Time | No |
| last_attempt_at | Date/Time | No |
| error_message | Large String | No |
| completed_at | Date/Time | No |
| sys_created_on | Date/Time | System generated |
| sys_updated_on | Date/Time | System generated |

### Transaction Status Values

| Label | Value |
|---|---|
| Pending | pending |
| Processing | processing |
| Success | success |
| Retry Scheduled | retry_scheduled |
| Validation Failed | validation_failed |
| Permanent Failure | permanent_failure |
| Retry Exhausted | retry_exhausted |

### Default Values

- Status: pending
- Retry count: 0
- Maximum retries: 3

## 6. Entity Relationship Diagram

```mermaid
erDiagram
    CUSTOMER_ONBOARDING ||--o{ INTEGRATION_TRANSACTION : generates

    CUSTOMER_ONBOARDING {
        string sys_id PK
        string number
        string customer_name
        string customer_email
        string external_id
        string state
        string integration_status
    }

    INTEGRATION_TRANSACTION {
        string sys_id PK
        string source_record FK
        string correlation_id
        string idempotency_key UK
        string operation
        string status
        int http_status
        int retry_count
        int max_retries
        datetime next_retry_at
        datetime last_attempt_at
    }
```

## 7. Table Relationships

Relationship type: One-to-Many

One customer onboarding record can have multiple
integration transactions for different business
operations or submission versions.

Each integration transaction references one
customer onboarding record.

Retries update the existing transaction record
rather than creating duplicate logical transactions.

## 8. Indexing Strategy

| Table | Field or Index | Purpose |
|---|---|---|
| Customer Onboarding | number | Record lookup |
| Integration Transaction | source_record | Related transactions |
| Integration Transaction | correlation_id | Troubleshooting |
| Integration Transaction | idempotency_key | Unique transaction |
| Integration Transaction | status, next_retry_at | Retry processing |

A unique database index on the idempotency key
will help prevent duplicate transaction creation.

The external API must also support idempotency
or an equivalent duplicate prevention mechanism.

## 9. Retry Strategy

| Failure Scenario | Proposed Action |
|---|---|
| Missing mandatory data | Validation failure |
| HTTP 200 or 201 | Validate response and mark success |
| HTTP 400 | Permanent failure |
| HTTP 401 | Investigate authentication |
| HTTP 403 | Investigate authorization |
| HTTP 404 | Investigate endpoint or resource |
| HTTP 429 | Retry using Retry-After when available |
| HTTP 500 | Eligible for retry |
| HTTP 502 / 503 / 504 | Eligible for retry |
| Network timeout | Retry only with duplicate protection |

### Proposed Retry Schedule

- First retry: after 15 minutes
- Second retry: after 30 minutes
- Third retry: after 60 minutes
- Maximum retries exhausted: notify support

Retry intervals are configurable design defaults.

## 10. Transaction Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Processing
    Processing --> Success
    Processing --> ValidationFailed
    Processing --> PermanentFailure
    Processing --> RetryScheduled
    RetryScheduled --> Processing
    Processing --> RetryExhausted
    Success --> [*]
    ValidationFailed --> [*]
    PermanentFailure --> [*]
    RetryExhausted --> [*]
```

## 11. Security and Access Control

Proposed application roles:

- integration_admin
- integration_support
- integration_read_only

Security requirements:

- Restrict transaction table access using ACLs.
- Apply least-privilege access.
- Store credentials in approved credential records.
- Never hardcode authentication tokens.
- Redact sensitive request and response information.
- Do not log passwords or authorization headers.
- Define transaction retention and cleanup policies.
- Use fictional customer data for demonstration.

## 12. Concurrency and Duplicate Prevention

- Generate a stable idempotency key for each
  logical business operation.
- Reuse the same key for all retry attempts.
- Enforce uniqueness at the database level.
- Prevent concurrent workers from processing
  the same transaction.
- Verify external transaction status when
  the API outcome is uncertain.

## 13. Implementation Status

- [x] Define logical data model
- [x] Define table relationships
- [x] Define field specifications
- [x] Define transaction lifecycle
- [x] Define proposed retry strategy
- [x] Define security requirements
- [ ] Create scoped application
- [ ] Create physical ServiceNow tables
- [ ] Configure database indexes
- [ ] Implement ACLs
- [ ] Validate table relationships
- [ ] Test transaction processing

## Disclaimer

This document represents a proposed independent
technical demonstration.

All table names, field definitions, business scenarios
and sample data are designed for personal learning.

The implementation has not yet been deployed or tested.
