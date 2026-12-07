# Agent context

Read this file after `AGENTS.md`. It is the compact, authoritative context for a new
session or a compacted conversation. The long human-readable version is
`context/architecture.md`; details live in `context/telemetry.md` and
`context/plugin-contract.md`.

## Product

A local, offline platform for a fleet of unmanned aircraft: a catalogue of models,
instances, components and builds; flight logs imported from autopilot recordings; a
configurator that assembles the digital twin; and a registry of engineering tools (plugins)
executed on the user's Windows workstation. Results are immutable artifacts with provenance
back to the aircraft, build revision and tool version.

## Non-negotiable constraints

- Offline, LAN only; no mandatory internet or cloud at runtime.
- Windows clients, no administrator rights; Linux is a later nice-to-have.
- No containers, no external object store, no message broker.
- Two-person team; every process and database must earn its operational cost.
- Plugins are black boxes; they never receive hub credentials and are never edited by us.
- Two roles only: Administrator and Engineer.
- No package signatures: SHA-256 plus administrator approval.
- No internal CA: self-signed TLS pinned by the agent/launcher.
- No deadlines in plans; phases and exit criteria only.

## Topology

```
hub (Ubuntu Server)
  web UI + HTTP API + workers
  PostgreSQL database "firpk": auth, catalog, telemetry, artifacts, hub, audit
  CAS root: cas/logs (raw logs), cas/artifacts (derived + plugin outputs)
  catalog.db: portable/student rendering only, not the live store
agent (Windows): runs plugins as local processes, owns workspaces, cancellation, outputs
launcher (Windows): discovery, login, agent/runtime install, handoff
```

One hub deployable. Telemetry and the artifact registry are modules inside it, not separate
services. Each is behind a narrow interface so it can be extracted later.

## Storage rules

- One PostgreSQL instance, six schemas, one role per schema. The application never connects
  as owner or superuser. `auth` is not readable by other module roles.
- Raw logs and artifacts are immutable, content-addressed files; they are never in the
  database.
- A flight stores `aircraft_id`, `build_revision_id` (when confirmed), `log_id` and `sha256`.
- `catalog.db` is an import/export and teaching format; the live catalogue is the `catalog`
  schema.
- Re-importing the same log by SHA-256 is a no-op.

## Modules

| Module | Owns | Key rule |
|---|---|---|
| Identity | users, roles, sessions | Argon2id, fail closed, immediate revocation |
| Configurator | parts, specs, builds, revisions, shadows | revisions immutable; a log proposes, a human confirms |
| Telemetry | raw logs, flights, signals, parameters, build proposals | dedupe by hash; sparse logs are normal |
| Artifact registry | bytes, descriptors, provenance | immutable; typed; validated on handoff |
| Tool registry | manifests, packages, versions, approval | approval + SHA-256; no signatures |
| Run orchestrator | queue, state, dispatch, results | one execution plane: the agent |
| Agent | processes, workspaces, outputs, cancellation | no server-side execution |
| Audit | append-only events, hash chain | insert-only role; mutations fail closed |
| Web client | presentation | no business rules |

## Invariants

1. Facts are append-only; build revisions and artifacts never change.
2. Every result points to its inputs, build revision and tool version.
3. The flight log is the primary source; parsed data is derived and re-parsable.
4. A log may propose a build; it never writes the catalogue automatically.
5. Tools run only on the user's machine, as local processes.
6. Tools get no hub credentials; inputs arrive as materialised files.
7. Two roles; deny by default; the UI hides, the server checks.
8. Audit cannot be updated or deleted by the application.
9. `auth` data is isolated from other modules.
10. Backups are encrypted and restores verify hashes.

## Contracts

- Tool package and manifest: `context/plugin-contract.md` (`plugin.json`, `run.json`,
  modes `cli`, `gui_native`, `gui_web`, `manual`).
- Artifact descriptor: type, schema version, format, cardinality, SHA-256, producer, roles.
- Build snapshot: immutable JSON with revision, aircraft, components, firmware, inputs.
- REST v1 under `/api/v1`; errors are user-facing and machine-readable.
- Audit event: actor, action, object, outcome, request id, `prev_hash`, `hash`.

## Decisions

D1 hub-and-agent modular monolith · D2 one PostgreSQL + schemas/roles · D3 one CAS with
`logs/` and `artifacts/` · D4 telemetry inside hub · D5 artifacts inside hub · D6 live
catalogue in PostgreSQL, `catalog.db` portable · D7 append-only revisions/immutable
artifacts · D8 two roles · D9 no signatures · D10 self-signed pinned TLS · D11 Windows
first · D12 BPLA external · D13 log proposes build, human confirms · D14 no automatic
pipelines · D15 five-year retention · D16 no dates.

## External material (outside this repository)

- `../to_send/` — handover bundles (BPLA contract, student task). Do not treat as approved
  architecture; do not edit unless the handover itself is the task.
- `../plugins/` — BPLA and BalanceAnalyzer. Third-party code. Never edit; integrate through
  the plugin contract only.
- `data/catalog.db` — working catalogue, ignored by git. Not the source of truth.
- `pgsql/` — local PostgreSQL binaries, ignored by git.

## Where to change what

- Architecture, modules, storage, roles, roadmap → `context/architecture.md`, then mirror the
  essentials in this file.
- Raw logs, flights, parser, build proposal → `context/telemetry.md`.
- Tool manifest, modes, run descriptor, handover → `context/plugin-contract.md`.
- Layout and approval rules → `context/WORKSPACE.md`.
- Rules for agents → `AGENTS.md`.

When a decision changes, update the context in the same change and keep the human and agent
versions consistent. Do not add files to `context/` without approval. Do not create scripts
or databases without approval; `data/catalog.db` is the current exception.

## Current state

Planning baseline v2.0 (2026-12-07). No application code. Context documents are the source of
truth. The phase-0 corpus is three ArduCopter DataFlash logs (4.7.0-dev and 4.8.0-dev, 7–16
MB). Next: phase 0 — parser, telemetry store, artifact registry, audit skeleton, `gui_web`
stub, build-proposal prototype.

## Compact command

If the conversation was compacted or a new session starts:

> Read `AGENTS.md`, `context/WORKSPACE.md` and this file fully. Then follow the architecture
> documents before changing anything.
