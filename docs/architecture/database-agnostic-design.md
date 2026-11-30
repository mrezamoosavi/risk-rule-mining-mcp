# Database-agnostic design

- Status: Proposed (2026-11-30)

## Goal

The MCP connects to any relational database, reads and understands its schema, finds signals and proposes rules. Integration into other databases is the most important property.

## Layers

```
Claude (any MCP client)
        │  MCP
┌───────▼──────────────────────────────────────────────┐
│ MCP server, runs local                               │
│                                                      │
│  MCP tools: connect, map, profile, mine,             │
│             backtest, explain                        │
│                                                      │
│  Discovery engine │ Relaxation engine │ Governance   │
│  (alpha search)   │ (prices rules)    │ (approval,   │
│                   │                   │  audit log)  │
│                                                      │
│  Semantic layer: data contract                       │
│  (entity, label, time, decision, features)           │
│                                                      │
│  Adapter layer: read-only, introspection,            │
│                 SQL pushdown per dialect             │
└───────┬──────────────────────────────────────────────┘
        │
 Postgres · Snowflake · SQL Server · DuckDB · ...
```

## How it works

1. **Connect.** The adapter opens a read-only connection and introspects tables, columns, keys and row counts.
2. **Map.** Claude proposes a data contract: which table is the entity, which column is the outcome, which is the time, how child tables join. The user confirms or corrects it. Saved as YAML so it is reusable and auditable.
3. **Build features.** Aggregations over child tables (counts, sums, recency, ratios), generated as SQL, pushed down, point-in-time correct.
4. **Mine.** Discovery searches the expression space; relaxation scores existing rules. Both pass through the shared guards.
5. **Govern and report.** Rules stored in portable form (SQL expression plus a JSON tree) with an evidence pack, ROI and an audit entry.

Claude sees only metadata and aggregates, never row-level data. Computation runs in the database or the local engine.

## Integration requirements (minimum data contract)

| Need | For | Required |
|---|---|---|
| Entity key | Everything | Yes |
| Label or proxy outcome | Validated rules | Yes |
| Observation time or ordering field | Out-of-time validation, point-in-time features | Yes |
| Read-only SQL access | Everything | Yes |
| Decision field (approve / decline) | Relaxation engine | For relaxation |
| Existing rules as expressions | Relaxation engine | For relaxation |
| Amount or exposure | ROI | Optional |
| Segment fields, column descriptions | Better mapping and reporting | Optional |

Hard constraint: without a label and point-in-time correctness, a database gets profiling and signal discovery only, not validated rules.

## Open questions

1. Which databases must v1 support? Proposal: DuckDB and Postgres first, Snowflake next.
2. Is "any database" also "any domain"? If yes, credit becomes the first plug-in rather than the core, which affects roadmap 1.3 onward.
3. Compute: push all SQL down to the source, or pull a sample into local DuckDB?
4. What does the existing credit metadata (`meta_tables`, `meta_columns`, `meta_relationships`) become: the generic format the semantic layer writes for every database?
