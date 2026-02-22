# 🦬 Customer Identity Spine

## Overview

The Customer Identity Spine establishes a unified enterprise customer key (`bighorn_id`) across multiple operational systems.

This layer enables:

- Cross-channel analytics
- Unified segmentation
- Revenue attribution
- Customer lifecycle modeling
- Fact table alignment across ticketing and marketing

---

## Business Problem

Customers exist in separate systems:

- Ticketing platform
- Marketing CRM

Each system:
- Uses different account identifiers
- May contain duplicate records
- Cannot natively link cross-system behavior

Without identity stitching:
- Ticket revenue cannot be tied to marketing engagement
- Customer-level LTV cannot be calculated
- Cross-channel attribution is impossible

---

## Architecture Flow

```
Bronze
  ├── marketing_accounts
  └── ticketing_accounts

Silver
  ├── stg_marketing_accounts
  ├── stg_ticketing_accounts
  ├── int_identity_candidates
  └── customer_mapping_identity

Gold
  └── dim_customer
```

---

## Identity Strategy

### Matching Logic (MVP)

Identity matching is performed using:

```
email_norm = lower(trim(email))
```

Prior to implementation, duplicate email validation was performed to confirm:

- No conflicting name + ZIP combinations
- No cross-person collisions

Result:
- 0 detected collisions
- Safe to use deterministic email matching for MVP

---

## Silver Layer

### `int_identity_candidates`

**Purpose**  
Standardizes identity-relevant fields from all source systems.

**Grain**  
1 row per source account

**Core Fields**
- source_system
- source_account_id
- email_norm
- first_name
- last_name
- city
- state
- zip
- created_dt

---

### `customer_mapping_identity` (Incremental Model)

**Purpose**  
Creates a stable enterprise surrogate key (`bighorn_id`).

**Materialization**
- Incremental (MERGE strategy)

**Grain**
- 1 row per `(source_system, source_account_id)`

**Logic**
- One `bighorn_id` per distinct `email_norm`
- Existing customers retain their assigned ID
- New emails receive new incremental IDs
- No reassignment of historical IDs

**Primary Key**
```
(source_system, source_account_id)
```

**Surrogate Key**
```
bighorn_id (INT64)
```

This model serves as the identity backbone of the warehouse.

---

## Gold Layer

### `dim_customer`

**Grain**
- 1 row per `bighorn_id`

**Purpose**
Provides canonical customer record for business consumption.

---

### Canonicalization Rules

| Attribute | Rule |
|------------|------|
| first_name | Most recently observed non-null |
| last_name | Most recently observed non-null |
| city/state/zip | Most recently observed non-null |
| first_seen_dt | Earliest date observed |
| last_seen_dt | Most recent date observed |

---

### Derived Identity Flags

- has_ticketing_account
- has_marketing_account
- source_system_count
- source_account_count

These enable segmentation such as:

- Ticketing-only customers
- Marketing-only leads
- Cross-channel customers

---

## Data Quality Controls

Implemented via dbt tests:

- `not_null` on primary keys
- `unique` on `bighorn_id`
- Unique combination test on `(source_system, source_account_id)`
- Deterministic canonical attribute selection logic

---

## Environment Promotion Strategy

Two dbt targets are configured:

| Target | Silver Dataset | Gold Dataset |
|--------|----------------|--------------|
| dev    | silver_dev    | gold_dev     |
| prod   | silver        | gold         |

### Workflow

```
dbt build --target dev
dbt build --target prod
```

This ensures clean separation between development and production environments.

---

## Current State

- 14,724 unified customers (`bighorn_id`)
- Identity stitching validated
- No detected email collisions
- Production-ready customer dimension established

---

## Future Enhancements

- Multi-field matching (email + zip)
- Phone-based fallback matching
- Probabilistic identity scoring
- Household-level grouping
- Slowly Changing Dimension (Type 2)
- Identity confidence scoring

---

**This document represents the foundational identity layer for all downstream analytics models in the Boise Bighorns warehouse.**
