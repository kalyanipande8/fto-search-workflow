# Query Logic

This document explains how search queries are constructed and why, so query logic is transparent and reproducible rather than ad hoc.

## Term Expansion

For each claim element identified in the search protocol, build a synonym set before writing any query:

1. **Literal term** — the term as used in the claim/product description.
2. **Synonyms** — alternate terms a patent drafter might use for the same concept.
3. **Broader/narrower terms** — genus/species alternatives (e.g., "fastener" vs. "screw").
4. **Classification codes** — CPC/IPC codes covering the same concept, identified by browsing the classification schedule and by inspecting classifications on known relevant documents.

Example element → term set:

| Claim Element | Literal Term | Synonyms | Classification |
|---|---|---|---|
| (example) locking mechanism | "locking mechanism" | "latch", "clasp", "retention mechanism" | e.g., E05B (locks) |

## Boolean Query Construction

- Combine synonym sets for a single claim element with **OR**.
- Combine distinct claim elements with **AND**.
- Use proximity operators (e.g., `NEAR`, `ADJ`, database-specific syntax) when two terms must relate to the same component, not just co-occur in the document.
- Run classification-only queries separately from keyword queries, then union the result sets — this catches documents that use non-obvious language but are correctly classified.

## Per-Database Syntax Notes

Query syntax differs by database; see the per-database files in `queries/` for exact operators used:

- `queries/uspto-queries.md` — USPTO Patent Public Search syntax
- `queries/google-patents-queries.md` — Google Patents search syntax
- `queries/espacenet-queries.md` — Espacenet Smart Search / Advanced Search syntax

## Query Refinement

If an initial query returns an unmanageable result count or is clearly over/under-inclusive:

1. Pull a sample of results and check them against claim scope.
2. Adjust term set or add a classification/keyword restriction.
3. Log the refined query as a new entry — do not overwrite the original log entry, so the refinement history stays visible.

## Logging Format

Each query run is logged in the relevant `queries/*.md` file using this format:

```
### Query N — <short description>
- Database:
- Query string:
- Date run:
- Result count:
- Notes:
```
