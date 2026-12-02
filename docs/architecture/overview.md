# Architecture overview

## Scope and evidence

This document describes the SQL and Python assets present in this repository and the results recorded in [the October 18, 2026 project report](../05-silver-gold-exportacion.md). Counts and timings below are historical team-reported evidence. They were not re-executed for this documentation update.

## Data flow

```mermaid
flowchart LR
  A["MovieLens CSV: ratings, movies, links, tags, genome"] --> B["PostgreSQL COPY"]
  B --> C["Bronze: source-shaped tables"]
  C --> D["Silver: dimensions, facts, genre bridge"]
  D --> E["Gold: materialized views"]
  E --> F["Aggregated CSV export"]
  E --> G["Optional Google Sheets"]
  F --> H["Tableau work in progress"]
```

## Dimensional model

```mermaid
erDiagram
  DIM_USER ||--o{ FACT_RATING : rates
  DIM_MOVIE ||--o{ FACT_RATING : receives
  DIM_TIME ||--o{ FACT_RATING : occurs_at
  DIM_HOUR ||--o{ FACT_RATING : occurs_during
  DIM_USER ||--o{ FACT_TAG : applies
  DIM_MOVIE ||--o{ FACT_TAG : tagged
  DIM_TAG ||--o{ FACT_TAG : describes
  DIM_MOVIE ||--o{ BRIDGE_MOVIE_GENRE : includes
  DIM_GENRE ||--o{ BRIDGE_MOVIE_GENRE : classifies
  DIM_MOVIE ||--o{ FACT_GENOME : scored
  DIM_GENOME_TAG ||--o{ FACT_GENOME : measures
```

This is a logical view of the documented constellation, not generated from a database catalog in this branch. Consult the SQL DDL for the authoritative columns and constraints.

## Grain and transformations

| Object | Grain stated or implied by the SQL/report | Notes |
|---|---|---|
| `hechos_calificaciones` | One user–movie rating event | 25,000,095 rows in the documented validation |
| `hechos_etiquetas` | User–movie–normalized-tag combination | Repeated normalized combinations collapse to the earliest recorded time |
| `hechos_genoma` | Movie–genome-tag score | 15,584,448 rows in the documented report |
| `puente_pelicula_genero` | One movie–genre membership | 112,307 pairs in the documented report |
| Gold views | Aggregation grain varies by analytical requirement | 12 views are documented; USR-03 remains pending |

## Operational path

The DDL and scripts are designed for an explicit local sequence: create schemas, create Bronze, bulk-load source files, verify row counts, build Silver, apply constraints, then build Gold. The export script reads Gold and writes aggregated CSV files; Google Sheets is an optional destination.

## Boundaries

- No scheduler or cloud deployment is present in the tree described by the repository inventory.
- The source dataset is intentionally absent; users must download it themselves.
- Tableau is not represented here as an automated deployment or integration.
- The 4,435 ms versus 4.4 ms comparison is one recorded query and not a benchmark suite.
