# Build documentation

How this tool is being built: what was decided, why, and what happened along the way.
The repo [README](../README.md) explains what the tool does; this folder explains how it got here.

| Folder / file | What it holds |
|---|---|
| [build-log.md](build-log.md) | Dated log of build sessions: what was done, what was learned |
| [decisions/](decisions/) | Decision records, one file per decision, numbered in order |
| [architecture/](architecture/) | Architecture notes and proposals |
| [datasets/](datasets/) | Data dictionaries generated from the loaded databases |

## Conventions

- One decision per file in `decisions/`, named `NNNN-short-title.md`, with a status: Proposed, Accepted, Superseded or Parked.
- Add a build-log entry at the end of every working session.
- Data never goes in this folder. Only metadata and aggregates (row counts, null rates, ranges).
- Data dictionaries are regenerated with `rrm profile <domain>` and copied here.
