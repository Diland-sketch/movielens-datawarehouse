# ADR 0003: Preserve source nulls and document tag normalization

- **Status:** Accepted for the documented analytical model
- **Decision date:** Implementation documented on 18 October 2026; ADR written 2 December 2026
- **Scope:** Movie metadata and user-provided tags in Silver
- **Evidence:** `etl/silver/03_dim_pelicula.sql`, `etl/silver/06_etiquetas.sql`, and [Silver/Gold report](../../../05-silver-gold-exportacion.md)

## Context

Source identifiers and titles can be missing or irregular. User tags can differ only by case or surrounding whitespace. Treating these cases as ordinary values can distort dimensions and fact counts.

## Decision

Preserve missing TMDB identifiers and unparseable release years as SQL `NULL`, rather than inventing sentinel values. Normalize tag text with lowercase and trimming before dimensional matching. Where the normalized user–movie–tag key repeats, retain the earliest recorded tag event as documented by the SQL/report.

## Alternatives considered

The repository does not establish that the original team formally compared alternatives. The following are documented analytical choices:

- Replace missing values with a sentinel.
- Keep case and whitespace variants as separate tag values.
- Normalize tags and retain duplicate events without collapsing.
- Normalize tags and collapse repeated normalized keys according to the documented rule.

## Rationale

Nulls retain the distinction between missing source values and real identifiers. Text normalization makes case and surrounding whitespace irrelevant for grouping, while the earliest timestamp makes the chosen one-row grain deterministic within the stated key.

## Consequences and trade-offs

The Silver tag fact has one fewer row than Bronze after normalization and duplicate handling. The retained timestamp changes the representation from every source tagging event to a normalized user–movie–tag combination. Consumers should use the documented grain and should not interpret this transformation as lossless event history.

## Validation evidence and limits

The 18 October report records 1,093,360 Bronze tag rows and 1,093,359 Silver tag rows after normalization. It also records 107 null TMDB IDs and 412 movies without a parseable year. These are historical reported results, not freshly recomputed in this ADR.
