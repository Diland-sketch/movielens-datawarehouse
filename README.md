# MovieLens 25M Data Warehouse

A PostgreSQL 17 analytical warehouse built from the public MovieLens 25M dataset. The academic team modeled ratings, tags, and genome relevance as a dimensional constellation and organized the work in Bronze, Silver, and Gold layers.

![MovieLens Data Warehouse portfolio cover](assets/portfolio/cover.svg)

[Download the 2× high-resolution LinkedIn cover](assets/portfolio/cover-linkedin-2x.png)

## At a glance

| Area | Documented state |
|---|---|
| Storage | PostgreSQL 17 |
| Bronze | 6 raw tables; 41,803,877 rows loaded with PostgreSQL `COPY` |
| Silver | 11 dimensional tables: 3 fact tables, 7 dimensions, and 1 bridge |
| Gold | 12 materialized views covering 20 of 21 analytical requirements; USR-03 remains open |
| Export | Python exports 12 CSV files; optional Google Sheets export creates 11 sheets |
| BI | Tableau dashboards are documented as in progress |

The project report dates these results to 18 October 2026. The figures are historical team measurements, not a fresh run from this documentation branch; see [the detailed Silver/Gold report](docs/05-silver-gold-exportacion.md).

These counts and states come from the repository's October 2026 run notes. The performance comparison in the report covers one query only: 4,435 ms on Silver versus 4.4 ms on Gold under the recorded environment. It should not be generalized to other queries or machines.

## Problem and solution

The project turns MovieLens ratings, movies, tags, links, and genome scores into a reproducible analytical model. Bronze retains source-shaped tables; Silver resolves shared dimensions and multiple fact grains; Gold exposes pre-aggregated views for downstream analysis and export.

The model is a **constellation**, rather than one star: ratings, user tags, and genome relevance have different grains and share selected dimensions. Genre membership is many-to-many and is represented with a bridge.

## Architecture

See [the architecture and data flow](docs/architecture/overview.md) for the Mermaid diagrams, table grains, and implementation boundaries.

```mermaid
flowchart LR
  A["MovieLens 25M CSV files"] --> B["PostgreSQL COPY"]
  B --> C["Bronze raw tables"]
  C --> D["Silver dimensions, facts, bridge"]
  D --> E["Gold materialized views"]
  E --> F["CSV export"]
  E --> G["Optional Google Sheets export"]
  F --> H["Tableau workflow"]
```

The Tableau stage is documented as in progress; the diagram does not imply a verified automated Tableau connection.

## Technologies and capabilities

| Area | Implementation |
|---|---|
| Warehouse | PostgreSQL 17, SQL/PLpgSQL, schemas and relational constraints |
| Ingestion and transformation | PostgreSQL `COPY`, SQL ELT across Bronze, Silver, and Gold |
| Analytics | Dimensional constellation, fact grain design, genre bridge, materialized views |
| Export | Python CSV export; optional Google Sheets API integration |
| BI status | Tableau work is documented as in progress; no Tableau project is tracked |

## Engineering decisions

- Keep separate facts for ratings, tags, and genome relevance because their grains differ.
- Create foreign keys after bulk loading to reduce the reported load-time overhead.
- Preserve missing `tmdb_id` and release year as SQL `NULL`; do not invent sentinel values.
- Normalize tag text with `lower` and `trim`. The team documents one fewer Silver tag event after duplicate normalization.
- Store additive counts and sums in Gold, then derive averages from those measures.
- Use a movie–genre bridge for multi-valued genres.

Decision context and trade-offs are recorded in [ADR 0001](docs/architecture/adr/0001-medallion-postgresql.md), [ADR 0002](docs/architecture/adr/0002-post-load-constraints.md), [ADR 0003](docs/architecture/adr/0003-source-semantics.md), and the [project report](docs/05-silver-gold-exportacion.md).

## Reproduce the documented pipeline

Requirements: PostgreSQL 17, Python 3.10+, and a local copy of the MovieLens 25M files. The source files are not stored in this repository.

1. Create a UTF-8 database named `movielens_db`.
2. Run `database/00_crear_esquemas.sql`, then `database/01_tablas_bronze.sql`.
3. Update the source file paths in `etl/bronze/02_cargar_bronze.sql` and load Bronze.
4. Run `scripts/verificacion_volumetria.sql` to compare counts with the documented run.
5. Create Silver tables with `database/03_tablas_silver.sql` and apply `database/04_ajuste_tablas_silver_pendientes.sql`.
6. Run `etl/silver/01` through `08` in numeric order.
7. Run `etl/gold/01_vistas_materializadas.sql` and `etl/gold/02_vistas_adicionales.sql`.

Export aggregated results to CSV:

```powershell
python -m pip install -r etl/export/requirements.txt
$env:PGPASSWORD = "<local password>"
Set-Location etl/export
python exportar_gold.py
```

Google Sheets is optional and requires a service-account file kept outside the repository plus `GOOGLE_APPLICATION_CREDENTIALS` and `SHEET_ID`:

```powershell
python exportar_gold.py --sheets
```

For safe credential handling and the exact scripts, follow the repository's [export notes](docs/05-silver-gold-exportacion.md). This documentation branch has not rerun the database pipeline.

## Repository map

| Path | Purpose |
|---|---|
| `database/` | Schemas and Bronze/Silver DDL |
| `etl/bronze/` | Bulk load |
| `etl/silver/` | Dimensions, facts, bridge, constraints |
| `etl/gold/` | Materialized analytical views |
| `etl/export/` | Aggregated CSV and optional Sheets export |
| `scripts/` | Volume verification |
| `docs/` | Dataset, pipeline, decisions, validation, and operational notes |

## Limitations and open work

- The dataset contains ratings and tags, not verified movie viewing events.
- The user population is selected by the source dataset's activity threshold; demographic and location attributes are not available.
- Genome relevance is present for a subset of movies.
- **USR-03 remains unimplemented in the current Gold SQL and is listed as open in the 18 October report**; the related [backlog issue #18](https://github.com/Diland-sketch/movielens-datawarehouse/issues/18) is still open. Confirm with the team before treating it as a final deliverable.
- **Tableau is not complete in the current repository state:** no Tableau project/dashboard asset is tracked, the report lists BI as planned, and [issue #15](https://github.com/Diland-sketch/movielens-datawarehouse/issues/15) remains open. Reconfirm scope and status with the team before calling this a definitive roadmap item.
- No fresh database execution or benchmark was performed for this documentation change.

## Team and attribution

Academic project, Team 07, Universidad Popular del Cesar, Advanced Databases course.

| Team member | Role recorded in the repository |
|---|---|
| Diland Lopez | Data Engineer |
| Ivan Güette | Data Architect |
| Anghela Gomez | Data Analyst |

Dataset: [MovieLens 25M](https://grouplens.org/datasets/movielens/25m/) by GroupLens Research. The project does not redistribute source CSVs or row-level exports. Review the dataset's terms before reuse.

### References

- F. Maxwell Harper and Joseph A. Konstan. 2015. “The MovieLens Datasets: History and Context.” *ACM Transactions on Interactive Intelligent Systems* 5, 4: 19:1–19:19. [https://doi.org/10.1145/2827872](https://doi.org/10.1145/2827872).
- Jesse Vig, Shilad Sen, and John Riedl. 2012. “The Tag Genome: Encoding Community Knowledge to Support Novel Interaction.” *ACM Transactions on Interactive Intelligent Systems* 2, 3: 13:1–13:44. [https://doi.org/10.1145/2362394.2362395](https://doi.org/10.1145/2362394.2362395).

## Portfolio material

See [PORTFOLIO.md](PORTFOLIO.md) for concise Spanish and English descriptions, CV bullets, technical competencies, and interview prompts.
