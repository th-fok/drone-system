# Workspace layout

Approved project knowledge lives in `context/`. The rest of the tree is either local
runtime data or configuration. These files are project documentation first and agent
context second: write them as clear prose with headings and examples, so a person can read
them without decoding agent shorthand.

| Path | Role | Rule |
|---|---|---|
| `context/` | Approved project knowledge | Read before changing a design; update when a decision changes. This is the source of truth. |
| `context/architecture.md` | Human-readable architecture | The reference for people |
| `context/agent-context.md` | Compact agent context | Read after `AGENTS.md`; keep in sync with the architecture |
| `context/telemetry.md` | Telemetry and flight logs | Raw logs, parser, flights, build proposal |
| `context/plugin-contract.md` | External tool contract | What a tool team delivers |
| `context/product-brief.md` | Original product brief | Reference, not a specification to edit |
| `data/` | Local runtime data | Not versioned. `data/catalog.db` is the working catalogue database and the approved exception to the no-databases rule. |
| `pgsql/` | Local PostgreSQL binaries | Not versioned; never the source of truth |
| `AGENTS.md` | Working rules | Applies to every task |
| `opencode.json` | Agent configuration | Instructions, permissions, watcher ignores |

## Outside the repository

These folders are intentionally outside the repository and are not part of the approved
context:

- `../to_send/` — current handover bundles. Each subdirectory is self-contained: the BPLA
  plugin contract and the student catalogue task. Edit the handover copy there, not here.
- `../plugins/` — third-party plugin code: `BPLA_*` and `BalanceAnalyzer`. Never edit this
  code; integrate through `context/plugin-contract.md` only.
- `../Логи полетов/` — the phase-0 flight-log corpus. Reference data, not versioned.

## Rules

- Do not add files to `context/` unless they are approved project knowledge.
- Do not edit `../plugins/` or `../to_send/` as if they were the architecture.
- Do not create scripts or databases without explicit approval. The catalogue database
  `data/catalog.db` is the current exception.
- When a design decision changes, update the human architecture and the agent context in the
  same change.
- The catalogue schema source is the student schema (`../to_send/students/schema.md`); the live
  hub stores the same logical catalogue in PostgreSQL. `data/catalog.db` is a working copy,
  not the source of truth.
