# ADR 0002: Apply relational constraints after bulk loading

- **Status:** Accepted for the documented implementation
- **Decision date:** Implementation documented on 18 October 2026; ADR written 2 December 2026
- **Scope:** Bronze and Silver load order
- **Evidence:** `etl/bronze/02_cargar_bronze.sql`, `etl/silver/08_restricciones.sql`, and [code review](../../../04-code-review-etl.md)

## Context

Bronze includes tens of millions of rows, and Silver contains large fact tables. The project report describes bulk `INSERT ... SELECT` work and indexes/constraints being created after population.

## Decision

Load bulk data first, then apply the documented primary and foreign key constraints and analyze tables in the final Silver step. Do not weaken the integrity checks: the post-load constraint step remains required before downstream Gold work.

## Alternatives considered

The source repository documents the chosen order but not a contemporaneous comparison. These are design alternatives, not claims about a formal historical evaluation:

- Enforce all constraints during every bulk insert.
- Load into temporary staging tables, validate there, and swap into target tables.
- Use the documented post-load constraint step.

## Rationale

The code review reports that delaying constraints and indexes reduced bulk-load overhead in the tested PostgreSQL environment. Retaining a distinct constraint step makes the load sequence easier to inspect and reproduce.

## Consequences and trade-offs

The Silver tables are temporarily without all final constraints during loading. A failed or skipped final step must block Gold and export. Validation responsibility shifts to an explicit finalization phase. The performance benefit is environment-specific; the repository does not provide a general benchmark across database sizes or machines.

## Validation evidence and limits

The report records primary and foreign key counts and measured phase timings from the historical run. This ADR and documentation update did not rerun those SQL scripts. The exact row and constraint results remain tied to the source evidence and execution environment.
