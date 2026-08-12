# Freedom-to-Operate (FTO) Search Workflow

A reproducible search protocol and documentation framework for conducting Freedom-to-Operate patent searches across multiple databases, with fully documented query logic and an auditable relevance determination process.

## Overview

This repository documents the workflow used to run an FTO search covering **3 patent databases**, producing:

- A **reproducible search protocol** — every query, database, and search date is logged so the search can be re-run or defended.
- **Documented query logic** — Boolean/keyword and classification (CPC/IPC) strategies for each database, with the reasoning behind each query.
- A **relevance screening record** — 200+ results screened against claim scope, with a documented determination (relevant / not relevant / needs review) and rationale for each.

## Repository Structure

```
fto-search-workflow/
├── README.md
├── LICENSE
├── docs/
│   ├── search-protocol.md      # Step-by-step reproducible search protocol
│   └── query-logic.md          # Per-database query strategy and rationale
├── queries/
│   ├── uspto-queries.md
│   ├── google-patents-queries.md
│   └── espacenet-queries.md
└── templates/
    └── relevance-screening-template.csv
```

## Databases Searched

| Database | Coverage | Purpose |
|---|---|---|
| USPTO Patent Public Search | US patents & published applications | Primary jurisdiction coverage |
| Google Patents | Global, full-text + citation graph | Broad prior art / global family search |
| Espacenet (EPO) | Global, INPADOC family data | Non-US family & classification cross-check |

## Workflow Summary

1. **Define claim scope** — extract the technical elements to be cleared (see `docs/search-protocol.md`).
2. **Build queries** — keyword + classification (CPC/IPC) queries per database (see `docs/query-logic.md` and `queries/`).
3. **Run & log searches** — each query, date, and result count is recorded for reproducibility.
4. **Screen results** — each result is screened against claim scope and assigned a relevance determination (see `templates/relevance-screening-template.csv`).
5. **Document determinations** — rationale is recorded for every "relevant" or "needs review" result to support audit and attorney review.

## Status

Template/workflow repository — populate `queries/` and the screening template with search-specific data per engagement. No confidential or client claim-scope data is stored in this repository.

## License

MIT — see [LICENSE](LICENSE).
