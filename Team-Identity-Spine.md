# dim_teams — Gold Dimension Documentation

## Overview

`dim_teams` is a Gold-layer dimension table that stores unique opponent teams derived from ticketing event data.

This model:

- Uses an incremental merge strategy
- Generates integer surrogate keys starting at 1
- Preserves existing keys across incremental runs
- Adds new teams without shifting existing IDs
- Is sourced from `stg_remapped_ticketing_events` (Silver layer)

---

## Architecture Placement

Medallion Architecture:

```
raw_ticketing_events (Bronze)
    ↓
stg_ticketing_events (Silver - staging)
    ↓
stg_remapped_ticketing_events (Silver - normalized)
    ↓
dim_teams (Gold)
```

---

## Purpose

The purpose of `dim_teams` is to:

- Provide a stable surrogate key (`team_id`)
- Normalize team names
- Support joins from `dim_events` and future fact tables
- Prevent duplication of string-based team joins in analytics queries
- Create a reusable, scalable dimension for team-related analytics

---

## Model Configuration

```sql
{{ config(
    materialized='incremental',
    unique_key='team_name',
    incremental_strategy='merge'
) }}
```

### Why Incremental?

- Avoids unnecessary full rebuilds
- Preserves existing `team_id` values
- Inserts only new teams
- Improves performance and stability
- Prevents re-keying during normal development workflows

---

## Surrogate Key Strategy

### Requirements

Keys must:

- Start at 1
- Be integers
- Never shift during incremental runs
- Only increment when new teams are added
- Remain stable for downstream joins

### Implementation Logic

1. Identify distinct teams from the source model.
2. Compare against existing dimension records.
3. Determine which teams are new.
4. Retrieve the current maximum `team_id`.
5. Assign new IDs using:

```sql
max_team_id + row_number()
```

### Key Stability Guarantee

| Scenario | Result |
|----------|--------|
| New team appears | Assigned next sequential ID |
| Existing team remains | ID unchanged |
| Incremental run | Safe |
| Full refresh | IDs regenerate |

⚠️ Important: A `--full-refresh` rebuild will recreate keys from scratch.

---

## Final Schema

| Column     | Type   | Description |
|------------|--------|------------|
| team_id    | INT64  | Surrogate primary key (starts at 1) |
| team_name  | STRING | Normalized opponent team name |

---

## Data Normalization Rules

Team names are normalized using:

```sql
regexp_replace(trim(opponent_team), r'\s+', ' ')
```

This ensures:

- Leading/trailing spaces removed
- Multiple spaces collapsed into one
- No duplicate logical teams due to spacing inconsistencies
- Clean, standardized dimension values

---

## Incremental Logic Flow

```
source_teams
    ↓
existing
    ↓
new_teams
    ↓
max_id
    ↓
assign team_id
```

### First Run

If the table does not exist:

- max_team_id = 0
- row_number() starts at 1
- IDs begin at 1

### Subsequent Runs

- Existing teams remain untouched
- Only new teams are inserted
- IDs continue sequentially
- Historical joins remain stable

---

## Example Behavior

### Initial Build

| team_name | team_id |
|------------|----------|
| Bears      | 1        |
| Hawks      | 2        |
| Wolves     | 3        |

### New Team Added Later

| team_name | team_id |
|------------|----------|
| Lions      | 4        |

Existing IDs remain unchanged.

---

## Testing Strategy

The following tests are applied in `dim_teams.yml`:

```yaml
version: 2

models:
  - name: dim_teams
    columns:
      - name: team_id
        tests:
          - not_null
          - unique
      - name: team_name
        tests:
          - not_null
          - unique
```

This ensures:

- No null surrogate keys
- No duplicate team names
- No duplicate surrogate IDs
- Referential integrity for downstream joins

---

## Full Refresh Warning

Running:

```bash
dbt run --full-refresh --select dim_teams
```

Will:

- Drop the table
- Recompute IDs
- Potentially reshuffle keys

### Recommendation

Avoid full-refresh on core dimensions in production environments.

If a full refresh is required, downstream fact tables should be rebuilt in the same run.

---

## Design Philosophy

This implementation follows:

- Modern dbt incremental modeling best practices
- Kimball-style integer surrogate key design
- Stable dimensional modeling principles
- Clear Bronze → Silver → Gold separation
- Deterministic warehouse behavior

The goal is to balance:

- Classic warehouse modeling discipline
- Modern analytics engineering practices
- Practical development safety

---

## Future Enhancements (Optional)

- Add team_abbreviation
- Add conference or division
- Add league affiliation if multi-league modeling is introduced
- Add created_at timestamp for auditability
- Introduce SCD2 tracking if team attributes evolve over time

---

## Summary

`dim_teams` is a stable, incremental Gold dimension table that:

- Generates sequential integer surrogate keys starting at 1
- Preserves historical integrity
- Prevents key shifting during incremental runs
- Supports scalable dimensional modeling
- Aligns with enterprise-grade data warehouse standards
- Serves as a foundational dimension for event and fact modeling

This model is a core component of the Boise Bighorns Medallion Architecture.