# 0002: Narrow scope to thin-file credit

- Status: Accepted
- Date: 2026-11-22

## Decision

Build the thin-file underwriting use case end to end before anything else. It drives three decisions: approve or decline, how much to lend, and which product.

Parked: Treasury, AML, Derivatives; credit limit management, IFRS 9 staging, vendor data profiling; Postgres (DuckDB only); the live Prague relational server connection.

## Why

One complete use case with measured results is worth more for the portfolio than four partial ones.
