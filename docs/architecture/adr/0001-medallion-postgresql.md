# ADR 0001: Medallion layers and a dimensional constellation

- **Status:** Accepted for the documented academic implementation
- **Decision date:** The repository records implementation through 18 October 2026; this ADR was written on 2 December 2026 from that evidence.
- **Scope:** Warehouse architecture
- **Evidence:** SQL DDL, ETL scripts, and [Silver/Gold report](../../05-silver-gold-exportacion.md)

## Context

The dataset includes ratings, tags, movie metadata, links, and genome relevance. These records have different grains. The project needs raw source tables, a relational analytical model, and query-oriented outputs that can be exported to BI tools.

## Decision

Use PostgreSQL 17 with Bronze, Silver, and Gold schemas. Model ratings, tags, and genome relevance as separate fact tables. Share conformed dimensions where appropriate and represent multi-valued movie genres with a bridge table. Expose analytical aggregates as Gold materialized views.

The current repository records three facts, seven dimensions, one genre bridge, and twelve Gold materialized views. The Gold layer uses additive counts and sums so averages can be recomputed from underlying measures.

## Alternatives considered

The project documents the implementation choices but does not establish a dated options workshop. The following alternatives are recorded here as design options, not as claims about historical team deliberations:

- A single denormalized event table, which would mix fact grains.
- Separate independent star schemas, which would duplicate shared dimensions.
- Direct analytics over raw source tables, which would leave source cleanup and analytical aggregation coupled.

## Rationale

Separate facts preserve the meaning of each event grain. Shared dimensions support cross-domain analysis, while the genre bridge represents many-to-many membership without duplicating movie rows. Materialized views provide a stable interface for repeated analytical queries and exports.

## Consequences and trade-offs

The model has more tables and transformation steps than a denormalized design. Bridge-table joins require care to avoid double-counting across genres. Materialized views require refresh work and storage. An uncovered analytical requirement—USR-03—is documented as open.

## Validation evidence

The 18 October 2026 report records 41,803,877 Bronze rows, 11 Silver tables, 12 Gold views, and coverage of 20 of 21 analytical requirements. These are historical reported results, not a fresh execution for this ADR.
