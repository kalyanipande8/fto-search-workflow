# Search Protocol

This document defines the reproducible protocol followed for each Freedom-to-Operate (FTO) search. The goal is that any searcher, following this protocol, would independently arrive at the same search set — and that the search can be defended or re-run at a later date.

## 1. Scope Definition

- **Product/technology under review:** describe the product or process being cleared.
- **Claim elements:** break the technology into its distinct technical elements (structure, function, method steps, materials, etc.). These elements drive query construction — do not search on marketing language.
- **Jurisdictions of interest:** list target jurisdictions (e.g., US, EP, WO) — this determines which databases are in scope and how family data is used.
- **Search date:** record the date searches are run. Patent databases update continuously (especially for pending applications), so the search date bounds the result set.

## 2. Database Selection

Three databases are used to provide overlapping but distinct coverage:

1. **USPTO Patent Public Search** — authoritative full-text source for US patents and published applications.
2. **Google Patents** — broad global full-text coverage, citation graph, and simple family/legal-status lookups.
3. **Espacenet (EPO)** — INPADOC family data and CPC classification browsing, useful for non-US coverage and classification-based searching.

## 3. Query Construction

For each claim element, two complementary strategies are used per database:

- **Keyword/Boolean search** — synonyms and related terms for each claim element, combined with AND/OR logic. See `docs/query-logic.md` for the term-expansion approach.
- **Classification search** — relevant CPC/IPC classification codes identified via classification browsing, used to catch results that use non-obvious terminology.

Each query is logged with:

- Database
- Query string (verbatim)
- Date run
- Result count
- Notes (e.g., query refinements made and why)

## 4. Result Screening

Every result returned is screened against the claim scope defined in Step 1, using the process documented in `templates/relevance-screening-template.csv`. Each result receives:

- **Determination:** Relevant / Not Relevant / Needs Review
- **Rationale:** short note tying the determination back to specific claim elements
- **Screener & date**

## 5. Documentation & Audit Trail

All queries (Step 3) and all screening determinations (Step 4) are retained together so that:

- The search can be reproduced by re-running the logged queries.
- Every result's disposition is traceable to a documented rationale.
- A reviewing attorney or second searcher can audit the determination record without re-doing the search from scratch.
