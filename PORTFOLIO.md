# Portfolio brief — MovieLens 25M Data Warehouse

## Project title
**MovieLens 25M Data Warehouse — Dimensional Analytics with PostgreSQL**

## Short technical description
Academic data warehouse that organizes MovieLens ratings, tags, and genome relevance into Bronze, Silver, and Gold layers on PostgreSQL 17. Silver uses a dimensional constellation with separate fact grains and a movie–genre bridge; Gold contains materialized analytical views.

## Descripción para LinkedIn (español)
Construí, junto con mi equipo, un Data Warehouse sobre PostgreSQL 17 para estructurar MovieLens 25M en capas Bronze, Silver y Gold. El modelo dimensional separa las granularidades de calificaciones, etiquetas y relevancia del genoma, e incorpora una tabla puente para géneros multivaluados. El proyecto documenta controles de carga, decisiones de calidad y exportación de agregados para análisis. Las cifras publicadas corresponden a ejecuciones del equipo registradas en octubre de 2026.

## LinkedIn description (English)
Built, with an academic team, a PostgreSQL 17 data warehouse for MovieLens 25M using Bronze, Silver, and Gold layers. The dimensional constellation keeps rating, tag, and genome relevance grains separate and models multi-valued genres with a bridge table. The repository documents bulk loading, quality decisions, and aggregated exports for analytics. Published metrics refer to team runs recorded in October 2026.

## CV bullets

- Modeled a PostgreSQL 17 dimensional constellation for MovieLens 25M, separating three fact grains and representing movie–genre membership with a bridge table.
- Implemented SQL transformations across Bronze, Silver, and Gold, including post-load constraints and materialized analytical views.
- Contributed to a documented pipeline that loaded 41.8M raw rows and produced 12 Gold views; figures are team-reported historical results, not a new run.

## Technologies

PostgreSQL 17, SQL/PLpgSQL, Python, CSV export, Google Sheets API (optional), Tableau (planned/in progress in the documented state).

## Competencies demonstrated

Dimensional modeling, grain definition, bulk loading, SQL transformation, referential integrity, data-quality decisions, analytical aggregation, documentation of trade-offs.

## Results and evidence

- 41,803,877 Bronze rows reported.
- 11 Silver tables: 3 facts, 7 dimensions, 1 bridge.
- 12 Gold materialized views covering 20/21 analytical requirements.
- One query comparison recorded at 4,435 ms on Silver and 4.4 ms on Gold; this single measurement is not a benchmark across workloads.
- Evidence source: [project validation report](docs/05-silver-gold-exportacion.md).

## Contribution

The README identifies Diland Lopez as Data Engineer, Ivan Güette as Data Architect, and Anghela Gomez as Data Analyst. The repository does not provide a per-commit responsibility matrix, so use this role attribution as team-level context and confirm specific individual work before claiming it in an interview.

## Architecture

[Architecture diagram and flow](docs/architecture/overview.md).

## Interview prompts

1. Why are ratings, tags, and genome relevance modeled as separate facts?
2. What changes when foreign keys are created after a bulk load?
3. How does tag normalization affect row counts and semantics?
4. Why can summing metrics by genre exceed the total number of movies?
5. What additional benchmark design would be needed to generalize the recorded Gold query timing?
