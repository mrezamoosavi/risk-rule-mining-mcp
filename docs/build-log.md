# Build log

Newest first.

## 2026-11-30: Database-agnostic direction, docs folder

- Reframed the goal: the MCP should connect to any relational database, read its schema, find signals and propose rules, not just work on Home Credit. Proposal in [architecture/database-agnostic-design.md](architecture/database-agnostic-design.md); open questions listed there.
- Clarified scope of "alpha mining": it is the discovery engine. The relaxation engine (auditing existing rules) is a separate method on the same scoring core.
- Added this `docs/` folder and the credit data dictionary.
- Decided the real database stays out of git ([decision 0003](decisions/0003-no-data-in-git.md)).
- Next on the roadmap: 1.3, thin-file segment, label and validation split.

## 2026-11-22: Scope narrowed to thin-file credit

- Parked Treasury, AML, Derivatives and the other three credit use cases. Parked Postgres; DuckDB only for now ([decision 0002](decisions/0002-scope-thin-file-only.md)).

## 2026-11-19: Data layer for credit

- Repo created with MIT license, uv project, MCP server skeleton, pytest and GitHub Actions CI (Linux and macOS).
- Loaded all 7 Home Credit tables (58M rows) into DuckDB. Applicant-level keys enforced as hard keys; loan-level keys kept as soft keys and measured, because the source does not fully honour them.
- Profiling writes `meta_tables`, `meta_columns` and `meta_relationships` into the database and renders the [data dictionary](datasets/credit_data_dictionary.md). MCP tools live: `list_tables`, `describe_table`, `profile_table`, `get_metadata`.
- Findings: every child row links to a real applicant; 28% of `credit_card_balance` rows, 9% of installments and 3% of POS rows reference loans missing from `previous_application`; 11% of `bureau_balance` rows reference missing bureau credits. `HomeCredit_columns_description.csv` is Windows-1252.

## 2026-11-18: Problem and design

- Problem sharpened: lending rule sets only get tighter, nobody prices what each rule costs today, and thin-file applicants are hit hardest because "no bureau record" is itself a decline trigger.
- Design: relaxation engine, discovery engine, governance layer ([decision 0001](decisions/0001-two-engines-plus-governance.md)).
- Hard constraint: no outcomes for declined applicants. Mitigation: natural reject inference from refused applications in `previous_application`, plus live challenger testing.
