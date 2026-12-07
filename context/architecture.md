# UAV Fleet Digital Twin — Architecture

| | |
|---|---|
| Status | Planning baseline, ready for implementation |
| Version | 2.0 |
| Date | 2026-12-07 |
| Basis | `context/product-brief.md`, decisions of 2026-12-02…07 |
| Audience | Engineers, tool teams, administrators |
| Scope | Architecture and contracts. No production code. |

This is the human-readable architecture. The compact agent version is
`context/agent-context.md`; telemetry details are in `context/telemetry.md`, the tool
contract in `context/plugin-contract.md`.

---

## 0. Summary

The system is a **hub-and-agent modular monolith**:

- **One hub** on an organization-owned Ubuntu server: web UI, HTTP API, background workers,
  PostgreSQL, and two content-addressed directories for logs and artifacts;
- **One agent** per Windows workstation, installed per user without administrator rights by
  a **launcher**, reaching the hub over the LAN;
- **Plugins** (engineering tools) are third-party black boxes stored and distributed by the
  hub and executed by the agent as ordinary local processes — command line, windowed, or
  with their own local web UI.

The hub is a single deployable with strict internal module boundaries, not a mesh of
services. There is no message broker, no container runtime, no external object store and no
separate telemetry service in v1. The job queue is a PostgreSQL table; logs and artifacts
are immutable files named by SHA-256.

The core data rule: **facts are append-only, files are immutable, and every result points to
the exact inputs, build revision and tool version that produced it.** Re-importing the same
autopilot log changes nothing. Old aircraft characteristics stay readable because catalogue
changes are revisions, never updates. Every mutation lands in a hash-chained audit ledger.

Key decisions are listed in section 13; the most consequential are:

- one PostgreSQL database with six schemas and per-schema roles;
- telemetry and artifact storage inside the hub, with extraction paths if they outgrow it;
- two roles — Administrator and Engineer — not custom RBAC;
- no package signatures: SHA-256 plus administrator approval;
- self-signed TLS pinned by the agent/launcher, no internal CA;
- Windows clients first, Linux later;
- a flight log can propose an as-built configuration, but a human confirms it.

## 1. Purpose and people

The platform is the single source of truth about a fleet of unmanned aircraft and the tools
that work with data about it. It keeps the link between an aircraft, its flights, the
configurator builds, the tools run on that data, and the results those tools produce.

**People.**

- **Administrator** — installs the hub, manages users, approves tools, configures retention,
  reads the audit trail.
- **Engineer** — works with the fleet, imports flights, assembles builds in the configurator,
  runs tools, hands artifacts to other tools.

**Capabilities.**

| # | Capability |
|---|---|
| R1 | Catalogue of models, instances, components and builds, with readable history |
| R2 | Idempotent import of autopilot logs |
| R3 | Flight exploration: duration, phases, signals, parameters |
| R4 | Registration of tools with a manifest and an approval step |
| R5 | Local execution of a tool on the user's computer, with watch and cancel |
| R6 | Handing a produced artifact to another tool with a compatibility check |
| R7 | Audit: who did what, append-only and verifiable |
| R8 | Two access levels, administrator and engineer |
| R9 | Provenance from aircraft and build revision through flight and run to artifacts |
| R10 | Find and explain a result years later |
| R11 | Propose an as-built configuration from a flight log and use it in the configurator |

## 2. Constraints, non-goals, assumptions

**Constraints.**

- Offline and self-contained; no mandatory internet or cloud at runtime.
- Organization-owned installation; client machines have neither containers nor
  administrator rights.
- Tools are black boxes and may be CLI, native GUI, or their own local web server.
- A two-person team builds and operates it; every extra process and database has a real
  operational cost.
- Data stays on the organization's network.

**Non-goals.** Multi-tenancy, high availability, clustering, automatic pipelines, physics
simulation, live telemetry streaming, mobile clients, a public plugin marketplace, personal
file storage.

**Assumptions.**

- 10–20 workstations, about 30 users, 10 concurrent.
- About 1,000 flights per year; logs from 7 MB to 500 MB.
- Hub: Ubuntu Server, 8 vCPU, 32 GB RAM, 6 TB usable SSD; NAS for backups.
- Clients: Windows 10/11; Linux is desirable later, not in v1.
- LAN: 1 Gbps at the server, at least 100 Mbps per client.
- Local accounts in the hub database; no OS accounts, no LDAP in v1.
- Tools are trusted code once approved; there is no sandbox.

## 3. Architectural style

**Chosen: hub-and-agent modular monolith.** One deployable on the server and one agent per
workstation. Modules inside the hub are separate packages with explicit interfaces, database
schemas and roles; they are not separate services.

Why: the team is two people; provenance needs transactions across catalogue, flights and
runs; the UI and API live together; plugin execution must happen on the user's machine
anyway. A single deployable is easier to install, back up and restore than three services
with the same data.

**Rejected.**

- *Microservices with a message bus* — more moving parts, distributed transactions for
  provenance, no operational capacity to run it.
- *Shared folder plus desktop application* — no central audit, no concurrency control, no
  stable identity.
- *Server-side plugin execution* — GUI, hardware and local web servers require the user's
  machine, and the client has no admin rights to isolate server-run code.

## 4. Topology and storage

```
┌───────────────────────────── hub (Ubuntu Server) ─────────────────────────────┐
│ web UI · HTTP API · workers                                                    │
│                                                                                │
│ PostgreSQL "firpk"            CAS root                                         │
│  ├─ auth                      ├─ logs/      raw flight logs (immutable)       │
│  ├─ catalog                   └─ artifacts/ derived series, plugin outputs     │
│  ├─ telemetry                                                                  │
│  ├─ artifacts                 catalog.db  portable/student rendering          │
│  ├─ hub                                                                        │
│  └─ audit                                                                      │
└───────────────▲───────────────────────────────────────────────┬────────────────┘
                │ HTTPS/WSS (LAN only)                          │
┌───────────────┴──────────────────────┐        ┌────────────────▼───────────────┐
│ agent (Windows workstation)          │        │ launcher (Windows)             │
│  runs plugins as local processes     │        │ discovery, login, install      │
│  materialises inputs, collects       │        │ agent and runtimes, handoff    │
│  outputs, cancels process trees      │        └────────────────────────────────┘
└──────────────────────────────────────┘
```

**Storage map.**

| Registry | Physical home | Owner |
|---|---|---|
| Accounts, roles, sessions | PostgreSQL schema `auth` | Identity module |
| Parts, specs, builds, revisions, shadows | PostgreSQL schema `catalog`; `catalog.db` is the portable rendering | Configurator |
| Raw logs, flights, signal index, parameters | PostgreSQL schema `telemetry` + `cas/logs/` | Telemetry |
| Artifact metadata, provenance | PostgreSQL schema `artifacts` + `cas/artifacts/` | Artifact registry |
| Runs, configuration, references | PostgreSQL schema `hub` | Orchestrator |
| Audit events, hash chain | PostgreSQL schema `audit` | Audit |

One PostgreSQL instance, six schemas, one role per schema. The application never connects as
the database owner; migrations use a separate owner role. The `auth` schema is not readable
by the other module roles — the hub asks the identity module rather than joining its tables.
This is the data-protection boundary; a second database instance is not required for a
30-user LAN and can be introduced later behind the same interface.

`catalog.db` is not the live store. It is the import/export and teaching format: the student
handover and the pilot export. The live catalogue is the `catalog` schema, with the same
logical tables.

## 5. Modules

| Module | Responsibility | Depends on | If unavailable |
|---|---|---|---|
| Identity | Accounts, roles, sessions, password hashing | PostgreSQL | Nobody can log in; fail closed |
| Configurator | Parts, specifications, builds, revisions, shadows, estimates | Catalog schema, artifacts for snapshots | Catalogue and builds unavailable; flights and tools keep working |
| Telemetry | Log upload, dedupe, parsing, flights, signals, build proposal | Telemetry schema, `cas/logs`, artifacts | New imports refused; existing flights readable |
| Artifact registry | Immutable bytes, descriptors, types, provenance | Artifacts schema, `cas/artifacts` | New runs and imports rejected; existing copies readable |
| Tool registry | Manifests, packages, versions, approval, revocation | Artifact registry, audit | Installed versions keep running; new publishes blocked |
| Run orchestrator | Run validation, queue, dispatch, state, results | Tool registry, artifacts, catalogue, identity, audit | Running plugins continue; results wait in the agent |
| Agent | Local execution, workspace, process tree, outputs, cancel | Hub protocol, artifacts | Jobs queue and expire; no server-side fallback |
| Launcher | Discovery, login, agent/runtime install, handoff | Hub | Browser access without installation |
| Audit | Append-only events, chain, export | PostgreSQL | Mutations fail closed |
| Web client | Presentation only | Hub API | No UI |

Allowed dependency direction: web → modules → storage. Catalogue never depends on flights;
flights never depend on tools; artifact registry depends on nothing inside the hub; audit is
called by everyone and calls no one.

## 6. Contracts

**Identifiers.** `aircraft_id`, `build_revision_id`, `flight_id`, `log_id`, `run_id`,
`artifact_id`; files are addressed by SHA-256. A flight stores `aircraft_id`,
`build_revision_id` (optional until confirmed), `log_id` and `sha256`. A result points to
its run, tool version and input artifact hashes.

**Tool contract.** `context/plugin-contract.md` is the source. A tool package contains
`plugin.json`, its files and schemas. Execution modes: `cli`, `gui_native`, `gui_web`,
`manual`. The agent materialises inputs into a per-run directory, writes `run.json`, starts
the process, collects declared outputs, and records how each output arrived (descriptor,
download, attached). No tool API is required; tools never receive hub credentials.

**Artifact descriptor.** `artifact_type`, `schema_version`, `format`, `cardinality`, size,
SHA-256, producer run and plugin, labels, roles. A **build snapshot** is an immutable JSON
artifact: revision id, aircraft id, components with as-built serials, firmware, and the
calculation inputs. It is what a plugin receives to work "with the twin".

**REST v1 (summary).** Authentication; catalogue and configurator; imports and flights;
tools and versions; runs, events, cancel, attach; artifacts and compatibility; audit search.
Errors are user-facing and machine-readable.

**Audit event.** Actor, action, object, outcome, request id, timestamp, summary,
`prev_hash`, `hash`. Append-only, insert-only role, daily chain verification and export.

**Access.** Two roles. Administrator: users, tools approval, retention, audit, system
settings. Engineer: fleet, flights, builds, runs, artifacts. Deny by default; the UI hides
what is forbidden, and the server re-checks every request.

## 7. Scenarios

### 7.1 Import a log and build the twin

1. Engineer selects a log and an aircraft, uploads it; the hub hashes while streaming.
2. The hash is looked up: duplicate returns the existing flight, no bytes are written.
3. A flight row is created; a parser worker reads the log and writes the signal index,
   parameters and derived Parquet.
4. The parser emits a **build proposal**: board, firmware, frame class, motor count, battery
   configuration, ESC protocol and other fields, each marked measured, derived or unknown.
5. The engineer reviews the proposal in the configurator, corrects it, and confirms a build
   revision. The flight is linked to that revision.
6. The engineer experiments: change motors or an ESC, recalculate weight, thrust, current
   and flight time, compare revisions. Results are new revisions, never edits.

### 7.2 Run a tool

1. Engineer chooses a tool version, inputs, parameters; the hub checks compatibility.
2. The run is queued; an agent claims it, downloads the package and inputs by hash.
3. The agent prepares the run directory and starts the process in the declared mode.
4. Outputs are collected, hashed and stored; incompatible or missing outputs fail the run.
5. The result card shows the structured result, artifacts and log. Cancel kills the process
   tree within seconds.

### 7.3 Hand a result to the next tool

1. Engineer picks an output artifact as input to another tool.
2. The hub checks type, schema version, format, cardinality, roles and validator.
3. The next agent materialises the artifact and the run proceeds. Provenance records the
   edge from the first run's output to the second run's input.

## 8. Data lifecycle

- Catalogue changes are revisions; a build revision is immutable; an aircraft shadow points
  to the revision that was actually built.
- Logs and artifacts are immutable and content-addressed. Deleting is a tombstone; bytes are
  removed after a grace period, the audit trail remains.
- Default retention is five years for logs, flights, artifacts and audit; legal hold blocks
  deletion.
- A flight exports with its build revision snapshot and its log hash, so it remains readable
  outside the platform.
- Backups: PostgreSQL base backup plus WAL, CAS via restic, encrypted, to NAS; restore tests
  verify every hash.

## 9. Security and data protection

- Passwords: Argon2id; sessions with short access and rotating refresh tokens; immediate
  revocation.
- Two roles; fail closed; the admin route is separate from the working area.
- Per-schema database roles; `auth` is isolated from the other modules; no shared superuser.
- TLS with a self-signed certificate pinned by the agent/launcher; browsers accept it once.
  No internal CA is required.
- Tool packages: SHA-256 and administrator approval; no signatures. The package is not code
  reviewed; it runs with the user's rights.
- Tools get no hub credentials and no network beyond localhost for their own server. This is
  a policy; it is not technically enforced in v1.
- Audit is append-only and hash-chained; logins, role changes, imports, runs, approvals and
  deletions are recorded.
- Personal data is limited to login, display name, role and password hash.
- Full-disk encryption on the server; encrypted backups; no secrets or log contents in
  application logs.

## 10. Deployment and operations

- Hub: Ubuntu Server, one service, PostgreSQL locally, CAS on local disk, TLS certificate,
  backups to NAS. Installed and upgraded from a bundle; no Docker.
- Clients: `firpk-launcher` installs the agent and plugin runtimes per user; no admin rights;
  autostart at login; outbound HTTPS/WSS only.
- Discovery: the launcher finds the hub by saved address or LAN discovery; login happens in
  the launcher; the main window receives a one-time handoff code.
- Monitoring: health endpoints, structured logs, disk and queue metrics, backup status.
- Recovery: documented restore of PostgreSQL and CAS with hash verification; a tested
  restore is part of phase 1.

## 11. Failure modes

| Failure | User-visible effect | Data effect |
|---|---|---|
| Hub API down | UI unavailable; local tool work continues | None |
| PostgreSQL down | Login and writes fail closed; reads 503 | Acknowledged writes are durable |
| CAS full or read-only | Imports and runs rejected with a clear error | Accepted files are intact |
| Telemetry module down | New imports refused; existing flights readable | None |
| Artifact registry down | New runs and imports rejected; existing copies readable | None |
| Agent down | Jobs queue, then expire with a reason | None |
| Audit unavailable | All mutations blocked | Fail closed |
| NAS unavailable | Platform works; RPO at risk; alert | Risk accumulates |
| Log parse fails | Flight `failed`; raw log kept | Retry after parser update |

## 12. Roadmap

No dates; phases are defined by outcomes.

**Phase 0 — prove the hard parts.** Parser on the three corpus logs; telemetry store and
CAS; artifact registry and CAS; audit skeleton; `gui_web` stub; build proposal prototype;
tool contract reviewed with the BPLA developer.
*Exit:* all three logs import, re-import is a no-op; a GUI tool's output is registered and
reopened by hash; a build proposal is produced and confirmed; the audit chain verifies.

**Phase 1 — single source of truth.** Catalogue and configurator C0–C1; flights and explorer;
tool registry with approval; CLI and `gui_web` runs; handoff with compatibility; two roles;
audit search; backup and restore drill.
*Exit:* three real flights, two real tools, ten users in daily use; a result traces to its
log, build revision and tool version in under a minute; restore drill passes.

**Phase 2 — operate and trust.** Configurator estimates and test curves; comparison; PX4;
retention and GC; admin dashboards; packaging and upgrade; load tests against budgets.
*Exit:* thirty days without unplanned downtime; all acceptance scenarios pass; a new
engineer installs hub and agent from the bundle unaided.

**Phase 3 — evolve.** Search across provenance; optional external API tokens; Linux agent;
partitioning only if measurements demand it.

## 13. Decisions, open questions, assumptions

| # | Decision | Alternative rejected |
|---|---|---|
| D1 | Hub-and-agent modular monolith | Microservices with a bus; shared-folder desktop app |
| D2 | One PostgreSQL database, six schemas, one role per schema | Separate database instances per module |
| D3 | One CAS root with `logs/` and `artifacts/` namespaces | Separate stores per data type |
| D4 | Telemetry is a hub module in v1 | Separate telemetry service from day one |
| D5 | Artifact registry is a hub module in v1 | Separate artifact service |
| D6 | `catalog.db` is the portable/student rendering; live catalogue in PostgreSQL | SQLite as the live catalogue |
| D7 | Append-only revisions and immutable artifacts | Mutable rows with history |
| D8 | Two roles | Custom RBAC with permissions and scopes |
| D9 | SHA-256 plus administrator approval | Ed25519 package signatures |
| D10 | Self-signed TLS pinned by the agent | Internal CA |
| D11 | Windows clients first | Linux clients in v1 |
| D12 | BPLA is an external black box; requirements are ours | Editing the tool internally |
| D13 | A log proposes a build; a human confirms | Automatic catalogue writes |
| D14 | No automatic pipelines | Chaining tools without a decision |
| D15 | Five-year retention, configurable | Per-object retention policies |
| D16 | Roadmap without dates | Fixed release dates |

**Open questions.** Is a NAS available at ≥2× server data for backups? Is more than five-year
retention required? When does Linux client support become mandatory? Which tool follows BPLA
as the second consumer? Are there personal data in logs beyond GPS traces?

**Assumptions.** Local accounts only; no LDAP. Tool packages bundle their runtimes. The
organization enforces network egress policy outside the platform. Time is synchronized.

## 14. Glossary

| Term | Meaning |
|---|---|
| Hub | The server application: UI, API, workers, database, CAS |
| Agent | Per-user workstation component that runs tools |
| Launcher | Windows installer and handoff application |
| Plugin / tool | A third-party engineering program registered with a manifest |
| Build revision | Immutable snapshot of a configuration |
| Aircraft shadow | Link between a build revision and a real aircraft |
| Flight | A segment of an autopilot log tied to an aircraft |
| Log | Immutable raw bytes of an autopilot recording |
| Artifact | Immutable bytes plus a typed descriptor |
| Build proposal | Draft configuration inferred from a log, awaiting human confirmation |
| Run | One execution of one tool version on fixed inputs |
| Provenance | Edges from input artifacts through a run to outputs |
| Audit | Append-only, hash-chained record of actions |
