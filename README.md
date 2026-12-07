# UAV Fleet Digital Twin — workspace

Planning baseline for a local, offline platform that keeps an aircraft fleet, its flights,
the configurator builds and the results of engineering tools in one place.

- `context/architecture.md` — human-readable architecture.
- `context/agent-context.md` — compact context for a new agent session.
- `context/telemetry.md` — logs, parser, flights, build proposal.
- `context/plugin-contract.md` — what a tool team delivers.
- `context/product-brief.md` — the original brief.
- `context/WORKSPACE.md` — layout and approval rules.
- `AGENTS.md` — working rules.

Outside the repository: `../to_send/` (handover bundles), `../plugins/` (third-party plugin
code), `../Логи полетов/` (phase-0 log corpus). Local runtime data (`data/`, `pgsql/`) is not
versioned.

Status: planning baseline v2.0, no application code yet.
