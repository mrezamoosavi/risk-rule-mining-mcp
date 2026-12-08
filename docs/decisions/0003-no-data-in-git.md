# 0003: The database stays out of git

- Status: Accepted
- Date: 2026-11-30

## Context

Pushing `credit.duckdb` to the repo was considered, so the database would sit next to the code.

## Decision

The data and the database are never committed. The repo ships download and build scripts so anyone can rebuild the database with one command.

## Why

- **License.** Home Credit comes from a Kaggle competition whose rules do not allow redistribution.
- **Size.** `credit.duckdb` is 2.5 GB and the raw CSVs another 2.5 GB. GitHub rejects files over 100 MB; Git LFS has a 1 GB free quota.
- **Project rule.** Public data, clean room, download scripts instead of data.

## Layout

The repo's local working copy holds the data too, ignored by git (see `.gitignore`):

```
Portfolio/Credit/              this repo
├── Data/                      raw Home Credit CSVs, gitignored
├── credit.duckdb              built database, gitignored
├── src/ tests/ docs/ ...      tracked
```

## Follow-up

- A small synthetic database with the same schema, for CI and demos.
