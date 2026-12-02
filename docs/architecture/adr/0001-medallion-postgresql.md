# ADR 0001: PostgreSQL Medallion warehouse with a dimensional constellation

- **Status:** Accepted for the documented academic implementation
- **Date:** 2026-12-02 documentation; underlying decisions and measurements recorded through 2026-10-18
- **Scope:** MovieLens 25M repository
- **Evidence:** SQL DDL, ETL scripts, and [Silver/Gold report](../../05-silver-gold-exportacion.md)

## Context

The source contains ratings, tags, movies, links, and genome relevance with different record grains. The project needs both a retained source-shaped layer and queryable analytical structures, while loading tens of millions of records on a local PostgreSQL environment.

## Decision

Use PostgreSQL 17 with Bronze, Silver, and Gold schemas. Preserve distinct fact tables for ratings, tags, and genome relevance; share dimensions where appropriate; model movie genres through a bridge; and derive Gold aggregates as materialized views. Apply selected keys after bulk population. Normalize tags using lowercase and trimming, while preserving source nulls as SQL `NULL`.

## Alternatives considered

The repository documents implementation choices but does not provide evidence of a contemporaneous options evaluation. The following are therefore design alternatives considered in this ADR, not claims about the original team's decision process:

- A single denormalized fact table: rejected for this documentation because event grains differ.
- A separate analytics engine: outside the recorded implementation.
- Sentinel values for missing identifiers: not used; nulls are retained.

## Rationale and trade-offs

The layered layout makes source ingestion, conformed modeling, and analytical aggregation easier to inspect separately. Distinct facts protect grain semantics. A genre bridge represents multi-valued membership without duplicating the movie row. Post-load constraints trade earlier enforcement during the bulk load for lower reported load overhead and require a final integrity-validation step.

Tag normalization improves grouping consistency but collapses one duplicate row in the documented Silver result. Gold materialized views accelerate repeated aggregation at the cost of refresh work and storage.

## Validation evidence and limitations

The report records 41,803,877 Bronze rows, 11 Silver tables, 12 Gold materialized views, 20 of 21 requirements covered, and a single-query timing comparison. These figures are historical, reported measurements and were not regenerated for this ADR. The timing comparison is not generalizable. USR-03 and Tableau work remain listed as pending.
