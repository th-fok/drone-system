# UAV Fleet Digital Twin — Architecture Description

| | |
|---|---|
| Status | Draft for review |
| Version | 1.0 |
| Date | 2026-12-02 |
| Basis | `todo.txt`, answers of 2026-12-02, repository inspection |
| Audience | Engineers, tool teams, administrators |
| Scope | Architecture and contracts only. No production code. |

This document is written to be read in about an hour. It chooses an architectural
style, decomposes the system, defines the contracts between parts, and states every
assumption it relies on. Requirements, constraints and assumptions are tagged so
that each statement can be traced back to its source:

- **R1–R10** — what people must be able to do (`todo.txt`, "What people must be able to do").
  R9 and R10 are derived from the stated purpose ("keeps the link between an aircraft,
  its flights, the tools run on that data, and the results") rather than listed as
  separate bullets.
- **C1–C5** — constraints (`todo.txt`, "Constraints").
- **S1–S4** — explicit exclusions (`todo.txt`, "Out of scope").
- **A1–A18** — assumptions made where the brief is silent (section 11.3).

A claim without an R/C/S/A tag is a design decision, and every such decision is
listed with its alternatives in section 11.1.

---

## 0. Summary

The system is a **hub-and-agent modular monolith**:

- one **hub** on an organization-owned server: web UI, HTTP API, background workers,
  PostgreSQL, and a content-addressed artifact store on disk;
- one **agent** per Windows workstation, installed per user without administrator
  rights by a **launcher** that provisions a private Python runtime and isolated plugin
  environments, reaching the hub over outbound HTTPS/WSS only;
- **plugins** (engineering tools) stored and distributed by the hub, executed by the
  agent as ordinary local processes — command-line, windowed, or with their own
  local web UI — and observed at the process/filesystem/browser boundary rather
  than through an API inside the tool.

The hub is a **single deployable** with strict internal module boundaries, not a set
of microservices. There is no message broker, no Redis, no container runtime and no
external object store. The job queue is a PostgreSQL table; the artifact store is a
directory of immutable files named by SHA-256. This is chosen for operability by one
team (C4) and for offline, self-contained operation (C1, C5).

The core data rule is: **facts are append-only, files are immutable, and every result
points to the exact inputs and tool version that produced it**. Re-importing the same
autopilot log changes nothing because the log is identified by its content hash (R2).
Old aircraft characteristics stay readable because catalogue changes are revisions,
never updates (R1). Every tool run records a provenance edge from input artifacts to
output artifacts (R5, R6), and every mutation lands in a hash-chained audit ledger (R7).

Two questions raised during review drive two explicit positions:

- **Python is sufficient.** The web tier handles tens of requests per second, not
  thousands; heavy work happens in parser workers and in plugin processes, outside the
  request path. Section 9.4 gives the load arithmetic and the escape hatch.
- **One PostgreSQL instance, no sharding.** Metadata stays in the low gigabytes;
  large signal series and result files live in the filesystem artifact store, not in
  the database. Partitioning is a physical layout inside that one instance, applied
  only where a table actually grows (section 9.4, D15).

The riskiest integration is the one the organization already has: a black-box tool
like `suggestion/BPLA_Копия` with its own local web UI and a "Save As" style export.
Section 5.6 defines four integration modes and section 6.3 walks through it. A
phase-0 spike (section 12) exists specifically to prove or disprove it
before the rest of the platform is built.

---

## 1. System context

### 1.1 People

| Actor | What they do | Main capabilities |
|---|---|---|
| Engineer / operator | Maintains the fleet catalogue, imports flight logs, explores flights | R1, R2, R3 |
| Analyst | Runs tools on flights and on other tools' outputs, inspects results | R3, R5, R6 |
| Tool developer | Packages and publishes a tool version with a manifest | R4 |
| Administrator | Manages users, roles, tool approval, retention, backups | R8, R7 |
| Auditor (may be the administrator) | Reads the audit trail and provenance | R7 |

One person may hold several of these roles. Roles are **custom permission sets**
(section 5.9), not a fixed pair, because the organization asked for role-based access
control it can shape itself (R8).

### 1.2 Surrounding systems

| System | Relationship | Notes |
|---|---|---|
| Autopilot flight logs | Imported as files by users | ArduPilot DataFlash first, PX4 ULog second (A6) |
| Engineering tools | Packaged, stored, distributed, executed | Black boxes (C3) |
| Organization directory (AD/LDAP) | Optional authentication source, later phase | Not required at runtime (A12) |
| Internal CA / PKI | Issues the hub's TLS certificate | Assumed to exist (A11) |
| NTP | Time synchronization for all hosts | Audit ordering depends on it (A19) |
| Backup NAS | Receives database and artifact backups | Assumed to exist (A5) |

There is no cloud dependency and no internet dependency at runtime (C1, C5). The hub
may be installed from an offline bundle; workstations receive plugin packages from
the hub, not from the internet.

### 1.3 Context diagram

```mermaid
flowchart LR
  U[Engineer / Analyst / Admin] --> B[Browser on workstation]
  B -->|HTTPS 443| H[Hub]
  AG[Agent on workstation] -->|WSS 443 outbound| H
  AG --> P[Plugin process]
  P --> AG
  H --> DB[(PostgreSQL)]
  H --> AS[(Artifact store)]
  AG --> AS
  H --> NAS[(Backup NAS)]
  H -. optional .-> LDAP[AD / LDAP]
```

### 1.4 Constraints and their architectural consequences

| Constraint | Consequence |
|---|---|
| C1 offline, self-contained | All dependencies vendored or installed from an internal mirror; no CDN; no runtime package downloads; installer bundles are versioned and complete. |
| C2 no containers, no admin rights on clients | Agent installs per user under `%LOCALAPPDATA%`; no Windows service, no driver; plugins bundle their own runtimes; isolation is limited to OS user rights and process limits (stated residual risk in 9.1). |
| C3 tools are black boxes | Integration happens at process, filesystem and browser boundaries via a manifest and four adapters (5.6); no plugin SDK is required. |
| C4 one team operates it | One server, one database, one file store, one deployable; PostgreSQL doubles as job queue; no broker, no orchestrator, no service mesh. |
| C5 data stays in the network | Hub and agents talk only on the LAN; no telemetry to vendors; plugin packages are self-contained; egress control is a network policy, not an application feature (9.1). |
| S1–S4: no multi-tenancy, HA, clustering, simulation, auto-pipelines | Single organization, single hub, single PostgreSQL; platform never simulates; runs start only from an explicit user action; no triggers, schedules or watch folders feed runs. |

### 1.5 Scale and load model

The following numbers are assumptions (A1–A3, A8, A9) used for sizing. They are
deliberately conservative; the architecture tolerates roughly an order of magnitude
more before a structural change is needed.

| Dimension | Planning value |
|---|---|
| Workstations | 15 (range 10–20) |
| Named users | 30; 10 concurrently active |
| Flights imported | 1,000 per year, ~4 per working day |
| Flight log size | 100–500 MB |
| Tool runs | ~50 per day, peak 10 concurrent |
| Result size | 10–500 MB per run, occasional 2 GB |
| Raw + derived storage | 0.3–1 TB per year |
| Retention | 5 years, configurable (A10) |
| Database size | < 10 GB after 5 years at this rate |
| LAN | 1 Gbps server, ≥ 100 Mbps clients |

---

## 2. Architectural drivers

### 2.1 Capabilities to modules

| Requirement | Capability | Owning module |
|---|---|---|
| R1 | Catalogue of types, machines, composition, firmware, status; history readable | Catalogue |
| R2 | Import flight logs, bind to machine, idempotent re-import | Flight ingest |
| R3 | Explore duration, phases, signals, parameters | Flight explorer |
| R4 | Register tools with declared inputs and outputs | Tool registry |
| R5 | Run a tool locally, watch, cancel, structured result plus files | Run orchestrator + Agent |
| R6 | Pass an output to another tool with compatibility check | Run orchestrator + Artifact store |
| R7 | See who did what | Audit ledger |
| R8 | Different access levels, custom roles | Identity & access |
| R9 | Keep aircraft ↔ flight ↔ run ↔ result linked | All, via provenance graph |
| R10 | Find things and explain a result | Search + provenance views |
| R11 | Component catalogue, build estimates and digital shadow | Configurator |

### 2.2 Quality attribute scenarios

| # | Scenario | Target | Where addressed |
|---|---|---|---|
| QA1 | An engineer re-imports a log that was imported last month. | The existing flight is returned; no new artifact, flight or derived data is written; one audit event records the deduplication. | 6.1, 7.2 |
| QA2 | An analyst opens a 4-hour flight and plots three signals. | First plot in under 2 s; range queries under 500 ms for preview resolution. | 7.4, 9.4 |
| QA3 | A plugin hangs during a run. | The user cancels; the process tree is terminated within 5 s; partial outputs are quarantined, not registered; audit records the cancellation. | 6.2, 10 |
| QA4 | The hub restarts during an artifact upload. | The upload resumes from the last acknowledged chunk; the artifact is registered once, after hash verification. | 5.5, 10 |
| QA5 | An administrator changes a user's role. | The change takes effect on the next request; the old and new assignments are both in the audit trail. | 5.9, 9.2 |
| QA6 | The server's disk dies. | Restore to a working hub within 4 hours; database loss at most 1 hour; artifact loss at most 24 hours; all restored files pass hash verification. | 8.7, 9.3 |
| QA7 | A result produced 3 years ago is opened. | The exact tool version, input hashes, parameters and aircraft configuration revision are shown; the file still matches its hash. | 7.3, 7.5 |
| QA8 | A tool version is published with a manifest that claims an output it never produces. | The run is marked `failed` at validation, not `succeeded`; the mismatch is visible and audited. | 5.7, 6.2 |

---

## 3. Candidate styles and the choice

### 3.1 Candidate A — hub-and-agent modular monolith (chosen)

One server-side deployable with internal modules, one thin agent per workstation,
PostgreSQL as system of record and queue, filesystem content-addressed store.

**Strengths.** Transactional consistency for catalogue, runs and provenance; one
place to back up; one thing to upgrade; no distributed failure modes; matches the
"one team operates it" constraint and the 10–20 station scale; plugin execution stays
where the GUI and the user are.

**Weaknesses.** The hub is a single point of failure (accepted, S1); module
discipline must be enforced by review and dependency tests; a browser-based UI must
coexist with local plugin UIs.

### 3.2 Candidate B — service-oriented with a message bus

Separate services for catalogue, flights, artifacts, tools, runs, audit, connected by
a broker (RabbitMQ/Kafka/NATS) and possibly separate databases.

**Strengths.** Independent scaling and deployment; clean ownership per service;
natural fit if the organization already runs a platform team.

**Weaknesses.** Adds at least one more stateful system to operate (C4); cross-service
consistency for runs/provenance becomes eventual; local development and backup become
harder; at this scale the operational cost is real and the benefit is not. Rejected
for v1, retained as an evolution path (3.5).

### 3.3 Candidate C — shared folder plus desktop application

No central service: a network share holds files, a desktop app indexes them, plugin
runs are local.

**Strengths.** Minimal infrastructure; works with existing habits; no server to
operate.

**Weaknesses.** No enforceable access control or audit (R7, R8); SMB locking and
partial writes make idempotent import and provenance fragile; concurrent catalogue
edits are unsafe; the "single source of truth" promise cannot be kept. Rejected.

### 3.4 Comparison

| Criterion | A: hub + agent | B: services + bus | C: shared folder |
|---|---|---|---|
| Operability by one team (C4) | High | Low | Medium |
| Consistency of provenance (R9) | Strong | Eventual | None |
| Offline/self-contained (C1) | High | Medium | High |
| Access control and audit (R7, R8) | Central | Central | Weak |
| Plugin execution at the user's desk (C3) | Native | Requires agent anyway | Native |
| Time to first useful release | Weeks | Months | Weeks |
| Failure modes | Few, understood | Many, distributed | Silent corruption |
| Growth path | Extract modules | Native | Rewrite |

### 3.5 Decision and evolution path

**Choose A.** It is the simplest style that satisfies every requirement and constraint,
and it concentrates the hard parts (immutability, provenance, access control) in one
transactional place. The module boundaries in section 4 are the seams along which a
module can later become a service if a real limit appears: the flight parser is the
most likely first extraction, because it is CPU- and memory-heavy and has no
transactional relationship with the rest beyond "produce artifacts for a flight".

---

## 4. Building blocks

### 4.1 Overview

```mermaid
flowchart TB
  subgraph W[Workstation]
    B[Browser]
    A[Agent]
    P[Plugin process]
    X[Run directory]
  end
  subgraph H[Hub host]
    R[Reverse proxy / TLS]
    API[Hub API + app core]
    WK[Worker processes]
    DB[(PostgreSQL)]
  end
  AS[(Artifact store: SQLite + CAS)]
  B -->|HTTPS| R
  A -->|WSS + HTTPS| R
  A -->|HTTPS| AS
  R --> API
  API --> DB
  API --> AS
  WK --> DB
  WK --> AS
  A --> P
  P --> X
  X --> A
```

### 4.2 Web client

- **Responsibility.** Catalogue, import, flight explorer, component configurator, tool
  registry, run console, handoff form, admin screens, audit views.
- **Owns.** No durable data; only UI state.
- **Exposes.** Nothing to other blocks; it is a consumer.
- **Consumes.** Hub REST API and server-sent events.
- **May depend on.** Hub API only.
- **If unavailable.** Work continues through the API and the agent; no data is lost.

Technology: TypeScript + React + Vite, built offline and served as static files by
the hub. Charts use a local build of uPlot; no CDN. The UI never talks to a plugin
directly; the agent is the only component that touches plugin UIs.

### 4.3 Hub API and application core

The hub is one deployable with these internal modules, each with its own tables and
service interface:

| Module | Responsibility | Owned tables (prefix) |
|---|---|---|
| Identity & access | Users, sessions, devices, roles, permissions, assignments | `iam_*` |
| Catalogue | Types, machines, configuration revisions, status events, projects | `cat_*` |
| Flight ingest | Upload sessions, parse jobs, flights, signal index, phases | `flt_*` |
| Tool registry | Plugins, versions, manifests, releases, approvals, signing keys | `tool_*` |
| Run orchestrator | Runs, input/output references, jobs, leases, run events | `run_*` |
| Audit | Append-only event ledger, hash chain, exports | `aud_*` |
| Search | Cross-entity search index (PostgreSQL FTS/trigram) | `srch_*` |
| Configurator | Component catalogue, builds, estimates, digital shadow | `cfg_*` |

The artifact store is not a hub module: it is the separate service described in 4.5. The
hub uses an artifact client and stores only `artifact_id` references.

Cross-module calls go through in-process interfaces. No module reads another
module's tables directly; this is enforced by a dependency test in CI.

A **project** is a lightweight grouping (name, description, members) for runs and
results that are not tied to a flight, such as simulation outputs; it is also an RBAC
scope. It is deliberately not a second catalogue.

- **Exposes.** `/api/v1/*` (REST + SSE), `/healthz`, `/readyz`, `/metrics`.
- **Consumes.** PostgreSQL, artifact store, worker queue.
- **May depend on.** All modules, but only downward as defined in 4.12.
- **If unavailable.** The whole platform is read-only or unavailable; agents keep
  running already-started plugins but cannot report results until the hub returns
  (10). This is the accepted single point of failure (S1).

### 4.4 PostgreSQL

- **Responsibility.** System of record for domain metadata, access control, job queue,
  run state and audit; transactional integrity for provenance. Artifact content and
  artifact metadata live in the artifact store (4.5).
- **Owns.** Domain relational data and references to artifact IDs, not artifact bytes or
  artifact rows.
- **Exposes.** SQL to the hub only; port 5432 bound to localhost.
- **May depend on.** Nothing inside the system.
- **If unavailable.** Hub fails closed: no new runs, imports or logins; existing API
  reads return 503; agents retry with backoff. No accepted writes are lost because a
  write is only acknowledged after commit.

### 4.5 Artifact store (separate service)

- **Responsibility.** Store immutable artifacts centrally: bytes, metadata, artifact
  types, schema versions and producer links. Materialize artifacts for runs and ingest
  plugin outputs.
- **Owns.** A separate SQLite database (`artifacts.db`) and a content-addressed directory
  (`cas/`). Artifact metadata is file-based and independent of PostgreSQL; bytes are not
  stored as PostgreSQL BLOBs.
- **Layout.** `cas/sha256/ab/cd/<full-hash>`; write to a temp file, fsync, then atomic
  rename. `artifacts.db` records the artifact id, hash, type, schema version, format,
  cardinality, size, media type, producer run/plugin, labels and file roles.
- **Exposes.** HTTP API: `PUT /artifacts`, `GET /artifacts/{id}`,
  `GET /artifacts/{id}/content`, `POST /artifacts/{id}/materialize`,
  `GET /artifacts?type=&schema_version=`, `GET/PUT /schemas/{type}/{version}`. Service
  token or mTLS; localhost or LAN only.
- **May depend on.** Local disk; no PostgreSQL.
- **If unavailable (disk full, read-only mount, SQLite locked).** New imports and runs
  are rejected with an actionable 503 before any hub row is committed; reads of already
  materialized local copies continue; agents retry uploads from their outbox.

The store is deliberately separate and file-based. SQLite is enough for the metadata of a
small deployment and avoids turning PostgreSQL into a blob server. If the store outgrows a
single writer, the metadata can move to PostgreSQL or another database without changing
the artifact contract: artifacts are addressed by id and hash, not by storage location.

### 4.6 Flight ingest and explorer

- **Responsibility.** Accept a log, deduplicate by SHA-256, parse it in a worker,
  bind it to an aircraft, build the signal index and preview series, expose duration,
  phases, parameters and signals.
- **Owns.** `flt_*` tables; raw and derived artifacts live in the artifact store.
- **Exposes.** Import endpoints, flight queries, signal range queries.
- **Consumes.** Artifact store, PostgreSQL, parser libraries, catalogue for aircraft binding.
- **May depend on.** Catalogue (read-only), Artifact store, Audit.
- **If unavailable.** Imports queue; existing flights remain browsable from stored
  previews. Parsing is retryable and idempotent; a failed parse leaves the raw
  artifact stored and a `failed` import record, never a half flight.

Parsing is deliberately outside the API process: a worker pool of separate processes
(not threads) because parsers are CPU-bound and third-party code may leak memory.

### 4.7 Tool registry

- **Responsibility.** Store plugin packages and manifests, verify signatures, keep
  version history, expose declared inputs/outputs, manage approval and revocation.
- **Owns.** `tool_*` tables; plugin packages are artifacts in the artifact store.
- **Exposes.** Publish, list, inspect, approve, revoke; manifest validation.
- **Consumes.** Artifact store, Audit, Identity for the publisher.
- **May depend on.** Artifact store, Audit.
- **If unavailable.** Existing installed plugin versions keep running; new publishes
  and first-time installs are blocked.

### 4.8 Run orchestrator and dispatcher

- **Responsibility.** Validate a run request, resolve input artifacts by type and id,
  check compatibility, choose an agent, enqueue a job, track state, collect output
  artifacts, validate them, write provenance and audit.
- **Owns.** `run_*` tables.
- **Exposes.** Create/cancel/finish/attach endpoints, run events (SSE).
- **Consumes.** Tool registry, Artifact store, Catalogue (for display context),
  Identity, Audit, PostgreSQL queue.
- **May depend on.** Those modules, plus the agent protocol.
- **If unavailable.** Running plugins continue locally; their results wait in the
  agent's outbox and upload when the orchestrator returns. No automatic pipelines
  exist, so nothing else is triggered (S4).

### 4.9 Agent (workstation)

- **Responsibility.** Register the device, hold the user's session token, receive jobs,
  materialize input artifacts and the plugin package from the artifact store, write the
  run descriptor, launch plugins, stream status and logs, ingest outputs into the
  artifact store, enforce timeouts and cancellation, auto-update itself.
- **Owns.** Local plugin cache, ephemeral run directories, device token (DPAPI), local
  log buffer, and an outbox of finished jobs whose outputs are not yet acknowledged.
- **Exposes.** Outbound WSS/HTTPS only; no inbound listening port.
- **Consumes.** Hub agent protocol, artifact store client, plugin manifests, Windows APIs.
- **May depend on.** Hub; artifact store; plugin packages.
- **If unavailable.** Jobs for that device stay queued until the job's deadline; the
  hub marks them `expired` with a reason. No server-side execution fallback exists in
  v1 (A15), by design: the requirement is to run on the user's own computer (R5).

Implemented as a Python tray application installed by the **launcher** (section 8.3),
under `%LOCALAPPDATA%`, started at login via the user's `Run` key, no elevation. It
uses Windows Job Objects to bound and kill process trees, DPAPI for the device token, and
the installed Edge in app mode with a per-run profile for plugin web UIs. The launcher
provisions a private, pinned CPython and isolated plugin virtual environments, so a clean
workstation needs neither Python nor administrator rights.

The agent does not copy inputs into a shared workspace. It materializes each artifact from
the artifact store into a per-run directory, writes one `run.json` descriptor, starts the
process with the descriptor path in place of `{run}`, then ingests the declared output
paths back into the store. Run directories are deleted after a successful upload or after the quarantine
period.

Fallback: if Python cannot provide the required Windows integration, a .NET agent
can implement the same outbound protocol; the choice is about desktop integration,
not throughput.

### 4.10 Plugin runtimes and adapters

- **Responsibility.** Turn a manifest plus a job into a running process, observe it, and
  hand artifacts back.
- **Owns.** Nothing durable; run directories are ephemeral.
- **Exposes.** Four execution modes (5.6).
- **Consumes.** Plugin package, materialized input artifacts, run descriptor.
- **May depend on.** OS process APIs only.
- **If unavailable.** The plugin version is marked `unrunnable` on that device (missing
  runtime, OS mismatch); the UI says why before the user starts a run.

### 4.11 Audit ledger

- **Responsibility.** Record every security-relevant and data-changing action with
  actor, object, before/after summary, request id and timestamp; chain hashes; export
  daily.
- **Owns.** `aud_*` tables (insert-only for the application role) and export files.
- **Exposes.** Admin search/export API; an internal `record(event)` call.
- **Consumes.** Nothing; it is called by every module.
- **If unavailable (table locked, disk full).** Mutating operations fail closed rather
  than proceed unaudited. Read-only operations continue.

### 4.12 Dependency rules and degradation matrix

Allowed dependencies, top to bottom only:

```
API/UI → orchestrator, catalogue, flights, tools, artifact store, configurator, identity, search
orchestrator → tools, artifact store, catalogue, identity
flights → catalogue, artifact store
tools → artifact store
configurator → catalogue, artifact store
audit ← called by all (no callbacks)
```

Forbidden: catalogue → flights, flights → tools, artifact store → any module, audit →
any module.

| Block down | User-visible effect | Data effect |
|---|---|---|
| Hub API | UI unavailable; local plugin work continues; results wait | None |
| PostgreSQL | Login and all writes fail closed; reads 503 | None; acknowledged writes are durable |
| Artifact store | Imports and new runs rejected; existing materialized copies readable; uploads retry | None; accepted artifacts are durable |
| Worker pool | Imports queue; existing flights readable | None |
| Agent | Jobs queue then expire; user sees the reason | None |
| Plugin host | That plugin is unrunnable; other plugins work | None |
| Configurator | Build editor and estimates unavailable; component catalogue stays readable | None |
| Audit | All mutations blocked with a clear error | None (fail closed) |
| NAS backup | Platform works; RPO at risk; alert raised | None, but risk accumulates |

### 4.13 Component configurator and digital shadow

The configurator turns the aircraft catalogue from a list of machines into an editable
composition: which frame, motors, ESCs, propellers, battery, controller, payload and
accessories a drone has, what it weighs, and what it is expected to do.

It is a `design` capability; comparison of two builds is a `production` capability. Both
are navigation tags, not permissions.

**Scope.** Component catalogue across categories; measured motor/propeller points; build
editor with quantities; compatibility checks; estimates (AUW, TWR, hover throttle,
current, flight time, disk loading); immutable revisions; a digital shadow linked to a
real aircraft; side-by-side comparison.

**Not in scope.** Physics simulation, live telemetry, automatic selection, fixed-wing and
VTOL calculations.

#### 4.13.1 Catalogue model

The pilot catalogue is one SQLite file, `catalog.db`. It is deliberately typed:

- `component` — identity, category, manufacturer, model, version, weight and dimensions;
- one detail table per category, linked one-to-one by `component_id`: `frame_spec`,
  `motor_spec`, `esc_spec`, `propeller_spec`, `battery_spec`, `flight_controller_spec`,
  `receiver_spec`, `gps_spec`, `compass_spec`, `camera_spec`, `gimbal_spec`, `vtx_spec`,
  `telemetry_radio_spec`, `antenna_spec`, `servo_spec`, `power_module_spec`, `bec_spec`,
  `payload_spec`, `companion_computer_spec`, `rangefinder_spec`, `airspeed_sensor_spec`,
  `optical_flow_spec`, `buzzer_spec`, `led_spec`, `landing_gear_spec`, `connector_spec`,
  `wire_spec`;
- `other_attribute` for parts that do not fit yet;
- `motor_test` for measured thrust, current, power and rpm points;
- `category` for the category vocabulary and its group.

No category specification is stored as a JSON blob. `kv` is an integer, `capacity_mah` is
an integer, a negative weight is rejected by a `CHECK`, and a specification row must
belong to the right category. JSON is reserved for immutable build snapshots and
calculation results, where the shape is historical and does not drive queries.

Validation is part of the catalogue: foreign keys, `CHECK` constraints, and the views
`v_component_problems`, `v_motor_test_problems`, `v_component_warnings` and
`v_catalog_summary`.

#### 4.13.2 Builds, revisions and shadow

`build` and `build_item` describe a composition; `build_revision` freezes a snapshot;
`build_calculation` stores an estimate with its engine version and input hash;
`aircraft_shadow` links a revision to a real aircraft with as-built serials and firmware.

A revision is immutable. Editing after a revision creates a new one; the shadow points to
the revision that was actually built.

#### 4.13.3 Estimates

All results are estimates. Notation: `n` motors, `AUW` all-up weight, `g` 9.80665 m/s².

```text
AUW = sum(quantity × weight_g)
TWR = n · max_thrust_per_motor / AUW
disk_loading_g_dm2 = AUW / (n · π · (prop_diameter_m / 2)² · 100)
hover_thrust_per_motor = AUW / n
hover_throttle, hover_current = interpolate(test_curve, hover_thrust_per_motor)
flight_time_min = usable_capacity_ah / (n · hover_current) · 60 · usable_fraction
max_current_total = n · max_current_per_motor
```

Defaults: `usable_fraction = 0.8`, TWR warning at `2.0`, hover throttle warning at `60 %`.
Confidence is `measured` when the exact motor/propeller/voltage curve exists, otherwise
`estimated` from maximum values. The result is stored with the revision and is never
recalculated in place.

Compatibility errors block a valid result: mount mismatch, propeller larger than frame
clearance, ESC current below motor maximum with margin, battery voltage outside range,
battery current below total demand, shaft mismatch, missing component. Warnings are shown
but do not block.

#### 4.13.4 UI and API

The UI is part of the web client: catalogue with typed filters, build editor, results
panel, comparison view and digital-shadow history. The API extends 5.2 under `/api/v1`
with `/components`, `/components/{id}/tests`, `/builds`, `/builds/{id}/calculate`,
`/builds/{id}/revisions`, `/builds/{id}/promote`, `/builds/{id}/compare` and
`/import/components`. All mutations are audited.

#### 4.13.5 Ownership and transition

In the pilot the configurator owns `catalog.db`. The data team fills `component`, the
`*_spec` tables and `motor_test`; the configurator writes builds, revisions, calculations
and shadows. There is no second copy of the catalogue.

When the module moves into the hub, the same model maps to PostgreSQL under `cfg_*`:
`component` and the spec tables map one-to-one, and snapshots become `JSONB`.

---

## 5. Contracts

### 5.1 Conventions

- **Identifiers.** ULID strings with type prefixes (`art_`, `flt_`, `run_`, `tool_`,
  `pv_`, `dev_`, `prj_`). ULIDs sort by time and are safe to show in URLs.
- **Artifact identity.** `sha256:<64 hex>` is the canonical identity of bytes. An
  artifact record also has a surrogate id, but deduplication is by hash.
- **Time.** UTC, RFC 3339 with milliseconds, `timestamptz` in PostgreSQL. Clients
  display local time. Clock skew above 5 minutes between agent and hub rejects job
  dispatch (A19).
- **Versioning.** Manifests and artifact schemas carry integer versions. Ranges are
  explicit (`">=1 <2"`), never "latest".
- **Idempotency.** Every mutating request accepts `Idempotency-Key`; the hub stores
  the key with the response for 24 hours. Imports are idempotent by content hash even
  without a key. Job dispatch is idempotent by `job_id`.
- **Errors.** `application/problem+json` with `type`, `title`, `detail`, `code`,
  `request_id`. User-facing text is short and actionable; technical detail stays in
  logs and the audit event.
- **Pagination.** Cursor-based (`?cursor=&limit=`), stable ordering, no offsets.
- **Auth.** Browser: `HttpOnly`, `Secure`, `SameSite=Lax` session cookie plus a CSRF
  token for mutations. Agent: device token (bearer) plus a user token obtained
  through a device-code approval flow.

### 5.2 REST resources (v1)

| Method and path | Purpose |
|---|---|
| `POST /api/v1/auth/login`, `/logout` | Session lifecycle |
| `GET /api/v1/me` | Effective permissions and scopes |
| `GET/POST /api/v1/aircraft-types`, `/aircraft-types/{id}/revisions` | Type catalogue and history |
| `GET/POST /api/v1/aircraft`, `/aircraft/{id}/config-revisions` | Machines, composition, firmware, status |
| `GET/POST /api/v1/projects` | Grouping for non-flight results and scopes |
| `POST /api/v1/imports` | Start an upload session (name, size, aircraft) |
| `PUT /api/v1/imports/{id}/chunks` | Resumable upload |
| `POST /api/v1/imports/{id}/commit` | Verify hash, create flight, enqueue parse |
| `GET /api/v1/flights`, `/flights/{id}` | List and detail |
| `GET /api/v1/flights/{id}/signals` | Signal index |
| `GET /api/v1/flights/{id}/signals/{name}?from=&to=&res=` | Series query |
| `POST /api/v1/artifacts/uploads`, `/artifacts/{id}/content` | Manual artifact upload/download |
| `GET/POST /api/v1/plugins`, `/plugins/{id}/versions` | Registry |
| `POST /api/v1/plugins/{id}/versions/{v}/approve` | Admin approval |
| `POST /api/v1/runs` | Create a run |
| `GET /api/v1/runs/{id}`, `/runs/{id}/events` | State and live events (SSE) |
| `POST /api/v1/runs/{id}/cancel`, `/finish`, `/attach` | Control interactive runs |
| `POST /api/v1/runs/compatibility` | Check artifact → plugin compatibility |
| `GET/POST /api/v1/roles`, `/assignments` | Custom RBAC |
| `GET /api/v1/audit`, `/audit/export` | Audit search and export |
| `GET /healthz`, `/readyz`, `/metrics` | Operations |

### 5.3 Artifact descriptor

```json
{
  "artifact_id": "art_01JC9Z3K2Q",
  "sha256": "9f2c...e41a",
  "bytes": 184320,
  "media_type": "application/zip",
  "artifact_type": "uav-swarm.dataset",
  "schema_version": 1,
  "format": "directory",
  "cardinality": "one",
  "producer_run_id": "run_01JC9Z4M8T",
  "producer_plugin": "uav-swarm.bpla@1.4.0",
  "created_at": "2026-12-02T09:14:22.113Z",
  "labels": {"project": "prj_01JC8..."},
  "files": [
    {"path": "data/result.json", "role": "result", "sha256": "7c8d...", "bytes": 91422},
    {"path": "data/statistics.json", "role": "statistics", "sha256": "5e6f...", "bytes": 2280}
  ]
}
```

`artifact_type` + `schema_version` + `format` + `cardinality` is the compatibility unit.
For directory and package artifacts, `files[]` mirrors the verified inner manifest; the
role names and inner hashes come from the producer's schema, not from the platform.

The descriptor is owned by the artifact store (4.5). The hub keeps only the
`artifact_id` references needed for runs, flights and provenance. A structured result is
an ordinary JSON artifact with `format: json`; if the hub needs a searchable summary it
indexes a copy, but the bytes stay in the artifact store.

### 5.4 Plugin manifest

```json
{
  "manifest_version": 1,
  "id": "uav-swarm.bpla",
  "name": "BPLA swarm dashboard",
  "version": "1.4.0",
  "publisher": "UAV Lab",
  "license": "proprietary",
  "execution": {
    "mode": "gui_web",
    "command": ["run_bpla.bat", "{run}", "--no-open", "--port", "0"],
    "ready": {
      "type": "stdout_regex",
      "pattern": "\\[\\+\\] Live UI: (http://127\\.0\\.0\\.1:(\\d+)/)",
      "url_group": 1,
      "timeout_s": 120
    }
  },
  "inputs": [
    {
      "name": "scenario",
      "artifact_type": "uav-swarm.scenario",
      "schema_version": 1,
      "cardinality": "one",
      "format": "json",
      "schema": "schemas/scenario.schema.json",
      "required": false
    }
  ],
  "parameters": {"schema": "params.schema.json"},
  "outputs": [
    {
      "name": "dataset",
      "artifact_type": "uav-swarm.dataset",
      "schema_version": 1,
      "cardinality": "one",
      "format": "directory",
      "required": true
    },
    {
      "name": "result",
      "artifact_type": "uav-swarm.result",
      "schema_version": 1,
      "cardinality": "one",
      "format": "json",
      "schema": "schemas/result.schema.json",
      "required": false
    }
  ],
  "os": ["windows", "linux"],
  "resources": {"cpu": 2, "memory_mb": 4096, "timeout_s": 7200},
  "environment": {
    "PIP_NO_INDEX": "1",
    "PYTHONNOUSERSITE": "1",
    "PYTHONUNBUFFERED": "1"
  }
}
```

Manifest rules:

- `manifest_version` is `1`; there is no version 2 yet.
- `execution.mode` is one of `cli`, `gui_native`, `gui_web`, `manual`.
- `{run}` in `execution.command` is replaced with the descriptor path (5.5, 5.6).
- Every input and output declares `artifact_type`, `schema_version`, `cardinality` and
  `format`; `schema` is required for `format: json` when the structure is not trivial.
- A plugin with no declared inputs (a generator) is valid.
- `outputs[].required` decides whether a missing output fails the run.
- `resources` are enforced where the OS allows it: timeouts and process-tree
  termination always, memory and CPU best-effort via Job Objects (9.1).
- The package signature is detached (`signature.ed25519`), not embedded in the manifest;
  it is verified by the hub at publish and by the agent before first run.

The manifest is authored by the tool's team or, for a legacy black box, by an
administrator acting as publisher. The platform validates the manifest and the package
hashes; it does not inspect or interpret the tool's code (C3, R4).

### 5.5 Agent protocol

One persistent WSS connection per device, outbound only. All messages are JSON with
`type`, `id`, `ts`. The hub retries unacknowledged messages; the agent deduplicates by
`job_id`.

| Direction | Message | Meaning |
|---|---|---|
| Agent → Hub | `hello` | Versions, OS, installed plugins, capacity |
| Agent → Hub | `heartbeat` | Load, running jobs, clock skew |
| Hub → Agent | `job.offer` | Run id, plugin version, input artifact descriptors, params, deadline |
| Agent → Hub | `job.accept` / `job.reject` | Accepted, or reason (busy, missing plugin, runtime) |
| Agent → Hub | `job.status` | `materializing`, `running`, `awaiting_result`, `ingesting` |
| Hub → Agent | `job.cancel` | Terminate the tree, discard partial outputs |
| Agent → Hub | `job.finished` | Exit code, output artifact ids, log artifact id |
| Agent → Hub | `job.failed` | Code (`timeout`, `crash`, `output_missing`, `hash_mismatch`, `schema_invalid`), log |
| Both | `ping` / `pong` | Keepalive every 20 s; lease lost after 60 s |

Example offer:

```json
{
  "type": "job.offer",
  "id": "job_01JC9Z6A1B",
  "ts": "2026-12-02T09:20:00.000Z",
  "run_id": "run_01JC9Z5Y7C",
  "plugin": {"id": "uav-swarm.bpla", "version": "1.4.0", "package_sha256": "ab12..."},
  "inputs": [
    {
      "name": "scenario",
      "artifact_id": "art_01JC9Z3K2Q",
      "artifact_type": "uav-swarm.scenario",
      "schema_version": 1,
      "format": "json",
      "sha256": "9f2c..."
    }
  ],
  "outputs": [
    {"name": "dataset", "artifact_type": "uav-swarm.dataset", "schema_version": 1,
     "format": "directory", "required": true}
  ],
  "parameters": {"N": 50, "delta": 2.0},
  "deadline": "2026-12-02T11:20:00.000Z"
}
```

The agent materializes each input from the artifact store, writes the run descriptor, and
ingests the declared outputs after the process exits. There is no workspace handoff
between hub and agent: artifacts are addressed by id and hash, and the descriptor is the
only per-run file the plugin sees.

### 5.6 Plugin integration modes

No plugin API is required. The platform integrates at the process boundary: it
materializes input artifacts into a per-run directory, passes one `run.json` descriptor,
and ingests the declared output paths.

| Mode | How it runs | How outputs are produced | When to use |
|---|---|---|---|
| `cli` | Headless process; stdout/stderr captured | The tool writes the declared output paths; exit 0 required | Batch converters, analyzers |
| `gui_native` | Window in the user's session | The tool writes the declared output paths; if it cannot, the user attaches files explicitly | Native GUI tools |
| `gui_web` | Local HTTP server; the agent opens the printed URL | The tool writes the declared output paths; a browser download is captured into the output directory as a fallback | Tools with their own web UI (BPLA) |
| `manual` | The user runs anything, anywhere | The user attaches files and declares the artifact type; the platform ingests them | Truly opaque tools, emergency fallback |

Rules:

1. The agent materializes each input artifact into a per-run directory and writes
   `run.json`; the descriptor is the only run-time contract.
2. The tool writes only to the output paths from the descriptor. The agent ingests them,
   validates type, schema and format, and stores them in the artifact store.
3. A missing required output fails the run. Partial output stays in quarantine for
   7 days and is never registered.
4. For `gui_native` and `manual`, the user may attach a file when the tool cannot write
   to the path; the platform records the assertion.
5. The ingest method (`descriptor`, `download`, `attached`) is stored on the artifact,
   so provenance answers how the file arrived.

Native GUI windows are not embedded; the agent tracks the process and the user switches
between the tool and the browser. Web UIs are opened in an Edge app window with a per-run
profile when Edge is available; otherwise the default browser is used, and the output
path in the descriptor remains the primary capture mechanism.

**BPLA as the reference case.** `suggestion/BPLA` is a Python simulator with a local
dashboard, not a flight-log analyzer; it is a useful stress test for the generic tool
contract (and a reason for the lightweight `project` grouping, since its outputs are not
tied to a flight).

- `run_bpla.bat` starts `main.py --serve --port 0`; the adapter accepts the descriptor
  path and forwards the remaining arguments, including `--no-open`. The OS assigns a free
  port.
- `src/server.py` binds `127.0.0.1`, prints `[+] Live UI: http://127.0.0.1:<port>/`,
  and `POST /api/dataset` returns a ZIP. The adapter writes the ZIP contents to
  `outputs.dataset.path`; the browser download is not the primary path.
- The batch file may run `pip install`; the package must bundle a prebuilt `.venv` and
  set `PIP_NO_INDEX=1`. The agent preflights imports before the user sees a console.
- The tool opens a browser by default; `--no-open` lets the agent own the window.

If the tool cannot write to the descriptor paths, the fallback is `gui_native` or
`manual` attach — slower for the user, but provenance is kept.

### 5.7 Compatibility check

A handoff is allowed only when all checks pass:

1. **Type match.** The artifact's `artifact_type` equals the input's declared type.
2. **Version range.** The artifact's `schema_version` satisfies the declared range.
3. **Format and cardinality.** The artifact's `format` and `cardinality` match the input.
4. **Required roles.** For directory or package artifacts, every required role exists in
   the verified inner manifest.
5. **Validator, if registered.** The artifact store runs the type's validator (JSON
   Schema or a trusted validator) and records `validated: true/false`. Without a
   validator the artifact is `declared_only`, and the UI says so.
6. **Available.** The artifact exists in the artifact store and its hash matches; a
   missing artifact blocks the run before dispatch.

The result is a compatibility report: `compatible`, `issues[]`, each with a code and a
human-readable explanation. The UI shows it before the user confirms the run; the run
request re-checks server-side.

### 5.8 Audit event

```json
{
  "event_id": "aud_01JC9Z7C5D",
  "seq": 918273,
  "occurred_at": "2026-12-02T09:21:04.882Z",
  "actor": {"type": "user", "id": "usr_01J...", "device_id": "dev_01J..."},
  "action": "run.finished",
  "object": {"type": "run", "id": "run_01JC9Z5Y7C"},
  "outcome": "success",
  "request_id": "req_01J...",
  "summary": {"plugin": "uav-swarm.bpla@1.4.0", "outputs": 2, "ingest": "download"},
  "prev_hash": "b3d1...",
  "hash": "c4e2..."
}
```

`hash = SHA-256(prev_hash || canonical_json(event without hash))`. A daily job verifies
the chain, writes a signed export to the artifact store and the NAS, and raises an alert
on any gap. The application database role has `INSERT` only on `aud_event`; verification
uses a separate role.

### 5.9 Access control model

Custom RBAC with permissions and scopes, deny by default:

- **Permission** — a verb on a resource class: `aircraft.read`, `aircraft.write`,
  `flight.import`, `flight.read`, `project.read`, `project.write`, `tool.read`,
  `tool.publish`, `tool.approve`, `run.create`, `run.cancel`, `artifact.read`,
  `artifact.delete`, `audit.read`, `iam.manage`, `retention.manage`.
- **Role** — a named, administrator-defined set of permissions. Additive only.
- **Assignment** — `(subject, role, scope)`, where subject is a user or an IAM group
  and scope is `global`, a project, an IAM group (team), or a specific aircraft.
- **Effective access** — union of permissions from assignments; object access requires
  the permission at a scope that contains the object. Nothing is granted implicitly,
  except that a run's creator may read its outputs.
- **Enforcement** — one policy module; list endpoints apply SQL predicates so that
  filtering cannot be bypassed by pagination; object endpoints re-check; the UI hides
  what is not permitted but never relies on hiding.

The two default roles are `Administrator` (all permissions, global) and `Engineer`
(catalogue write, import, run, read within assigned projects). Analysts, tool
publishers and auditors are additional roles the organization can compose.

---

## 6. End-to-end scenarios

### 6.1 Importing a flight

```mermaid
sequenceDiagram
  autonumber
  actor U as Engineer
  participant UI as Web UI
  participant API as Hub API
  participant CAS as Artifact store
  participant DB as PostgreSQL
  participant W as Parse worker
  U->>UI: Select log file, choose aircraft
  UI->>API: POST /imports (name, size, aircraft_id)
  API-->>UI: 201 {import_id, upload URLs}
  UI->>API: PUT chunks (resumable)
  API->>CAS: Stream to temp file, hash on the fly
  UI->>API: POST /imports/{id}/commit
  API->>DB: Look up raw artifact by sha256
  alt Hash already known
    API->>CAS: Discard temp
    API-->>UI: 200 {flight_id, deduplicated: true}
  else New log
    API->>CAS: Commit temp object
    API->>DB: Insert raw artifact, import record, flight (status=parsing)
    API->>DB: Enqueue parse job
    API-->>UI: 202 {flight_id, status=parsing}
    W->>DB: Claim job (SKIP LOCKED)
    W->>CAS: Read raw log
    W->>W: Parse firmware, params, messages, signals
    W->>CAS: Write preview series (Parquet) and signal index
    W->>DB: Update flight, insert artifacts and provenance
    W->>DB: Audit import.parsed
    UI->>API: Poll or SSE until status=ready
    API-->>UI: Flight with duration, phases, signals, parameters
  end
```

Notes:

- Deduplication is by raw bytes, not file name; renaming or re-uploading the same file
  is a no-op (R2, QA1). The server always computes the hash while streaming; a client
  that can supply one cheaply (the agent or a CLI import) may skip the upload entirely.
  The audit event records the actor and the existing flight.
- One file may contain several flight segments. Each segment becomes its own flight
  with a deterministic id derived from `(raw_hash, segment_index)`, so re-import is
  still idempotent; the raw artifact is shared and stored once.
- Phases are derived from autopilot events (armed, takeoff, landing) at import, with the
  parser version recorded; a plugin can add or refine phases as an annotation, never by
  rewriting the flight.
- The aircraft binding is explicit. If the log contains a serial or board id that
  disagrees with the chosen aircraft, the flight is imported but flagged
  `identity_mismatch` for a human to resolve; the platform never silently rebinds.
- The parser version is stored on the flight. Re-parsing with a newer parser creates a
  new derived artifact version; the old one remains readable (7.3).
- If parsing fails, the raw artifact and the failed import remain; the user can retry
  after a parser update without re-uploading.

### 6.2 Running a tool

```mermaid
sequenceDiagram
  autonumber
  actor U as Analyst
  participant UI as Web UI
  participant API as Hub API
  participant AG as Agent
  participant PL as Plugin
  participant AS as Artifact store
  participant DB as PostgreSQL
  U->>UI: Choose plugin version, input artifacts, parameters
  UI->>API: POST /runs/compatibility
  API-->>UI: compatible, issues[]
  U->>UI: Confirm run
  UI->>API: POST /runs (Idempotency-Key)
  API->>AS: Resolve artifact metadata (type, schema, format)
  API->>DB: Create run (queued), audit run.created
  API->>AG: job.offer over WSS
  AG->>AG: Check plugin package, disk, clock, busy state
  AG-->>API: job.accept
  AG->>AS: Materialize inputs and plugin package by artifact id
  AG->>AG: Verify hashes, write run.json
  AG->>PL: Launch with descriptor path
  PL-->>AG: stdout/stderr, readiness signal
  AG-->>API: job.status running
  API-->>UI: SSE running
  U->>UI: Watch logs; optionally cancel
  alt User cancels
    UI->>API: POST /runs/{id}/cancel
    API->>AG: job.cancel
    AG->>PL: Terminate process tree
    AG->>AG: Discard partial outputs
    AG-->>API: job.failed canceled
    API->>DB: run.canceled, audit run.canceled
  else Normal completion
    PL-->>AG: Exit 0, outputs at descriptor paths
    AG->>AG: Hash outputs, check type, schema and format
    AG->>AS: Ingest outputs, receive artifact ids
    AG-->>API: job.finished with artifact ids
    API->>DB: Link artifacts, provenance, audit run.finished
    API-->>UI: Result page with artifacts, logs, provenance
  end
```

The run state machine is explicit and every transition is audited:

```
created → queued → dispatching → materializing → running → ingesting → finished
                    ↘ rejected                    ↘ failed
running → awaiting_result → ingesting      running → canceled
queued → expired
```

`awaiting_result` exists only for interactive modes: the tool has done its work but the
platform cannot know that a human finished. The UI then offers "Finish and capture" and
"Attach file"; a timeout (default 24 h) expires the run and deletes the run directory.

A run needs a connected agent for the requesting user. If none is available, the UI
offers to queue the run until the agent appears (within the user's stated deadline) or
to explain how to enable the agent; it never silently pretends a run is possible
without a workstation.

### 6.3 Running a GUI tool with "Save As" (BPLA variant)

This is the case the organization flagged: no API, interactive UI, output produced by
a human action.

1. The analyst starts a run of `uav-swarm.bpla@1.4.0` with parameters, an optional
   scenario artifact and an optional project. The manifest declares `uav-swarm.scenario`
   as an optional input and `uav-swarm.dataset` as a required output.
2. The agent materializes the signed package and the scenario (if any), writes
   `run.json`, and launches `run_bpla.bat <descriptor> --no-open --port 0` with
   `PIP_NO_INDEX=1`.
3. The agent matches the stdout line `[+] Live UI: http://127.0.0.1:<port>/`, waits for a
   successful `GET /`, and opens that URL in an Edge app window with a per-run profile.
   The hub UI shows the run as `running` and offers "Finish and capture".
4. The analyst works in the plugin UI. When they export, the tool writes the dataset into
   `outputs.dataset.path` from the descriptor. If the tool only offers a browser
   download, the Edge profile writes the download into that same directory and the
   platform records `capture.method=download`.
5. The analyst clicks "Finish and capture". The agent hashes the directory, validates it
   against `uav-swarm.dataset` v1 (including the inner `files[].sha256` entries), and
   ingests it into the artifact store as one artifact.
6. The hub links the artifact id to the run, the plugin version, the parameter hash and
   the project, and audits `artifact.ingested` with `capture.method=descriptor` or
   `download`.
7. If the tool wrote somewhere else, the run moves to `awaiting_result`; the user attaches
   the file and the audit records `capture.method=attached`, so weaker provenance is
   visible rather than hidden.

Fallbacks are ranked: descriptor output &gt; download capture &gt; manual attach &gt; run
without artifact (only if the manifest allows it). A run never claims an artifact it did
not verify.

### 6.4 Handing a result to the next tool

```mermaid
sequenceDiagram
  autonumber
  actor U as Analyst
  participant UI as Web UI
  participant API as Hub API
  participant AG as Agent
  participant PL2 as Second plugin
  participant AS as Artifact store
  U->>UI: Open dataset artifact, click "Use as input"
  UI->>API: GET compatible plugins for artifact_type/version
  API-->>UI: Reporter 2.1 (input uav-swarm.dataset >=1 <2)
  U->>UI: Choose Reporter, confirm compatibility report
  UI->>API: POST /runs/reporter with artifact_id
  API->>API: Re-check type, range, format, cardinality, validator
  API->>AG: job.offer (artifact_id, type, schema_version)
  AG->>AS: Materialize input by artifact_id
  AG->>PL2: Launch with descriptor
  PL2-->>AG: Report JSON + PDF at output paths
  AG->>AS: Ingest outputs, receive artifact ids
  AG-->>API: job.finished with artifact ids
  API->>API: Insert provenance edge dataset → report
  API-->>UI: Run page shows lineage: flight/log → BPLA run → report run
```

There is no copying and no conversion step: the second run consumes the same immutable
artifact by id and hash. That is what makes "the input was the same as last time"
answerable (R6, R9).

---

## 7. Data ownership and lifecycle

### 7.1 Entity map

```mermaid
flowchart TD
  AT[aircraft_type] --> ATR[aircraft_type_revision]
  AC[aircraft] --> ACR[aircraft_config_revision]
  AC --> FL[flight]
  PRJ[project] --> RN[run]
  FL --> AR[artifact]
  PV[plugin_version] --> RN
  RN -->|run_input| AR
  RN -->|run_output| AR
  RN --> EV[run_event]
  RN --> AU[audit_event]
  FL --> SIG[signal_index]
  FL --> PH[flight_phase]
```

Ownership is by module (4.3); no table is written by two modules. The `artifact` node is a
reference: artifact rows (id, hash, type, schema version, format, roles) live in the
artifact store's SQLite database; PostgreSQL stores only `artifact_id` in `run_input`,
`run_output` and `flight`. Foreign keys cross module boundaries only by identifier, never
by cascading deletes.

### 7.2 Immutability and identity rules

| Object | Rule |
|---|---|
| Raw flight log | Immutable; content-addressed; never modified or re-uploaded |
| Flight | Immutable core (aircraft, times, source hash, parser version); corrections are annotations with author and time |
| Derived series / preview | Immutable per parser version; regenerable, never overwritten |
| Artifact | Immutable bytes and metadata; a new version is a new artifact |
| Run | Immutable record of what happened; state changes are appended events, not rewrites |
| Catalogue entity | Append-only revisions with `effective_from`; "current" is a view over the latest revision effective at the requested time |
| Audit event | Insert-only, hash-chained; no update or delete by the application role |
| Plugin package | Immutable per version; re-publishing the same version is rejected |

### 7.3 Versioning

- **Catalogue.** Revisions are keyed by `(entity_id, effective_from)`. There is no
  `effective_to` update: the next revision's start closes the previous interval
  logically. Each revision also carries `recorded_at`, so a backdated correction is
  distinguishable from when it was entered. This keeps the table append-only and makes
  backdating explicit. A flight, run or report pins the revision it saw, so old results
  remain interpretable (R1, QA7). Status changes (in service, maintenance, retired) are
  events, not attributes.
- **Flights.** `parser_version` is recorded; a newer parser produces a new derived
  artifact with a new version, while the old one stays readable.
- **Plugins.** Semantic version string plus immutable package hash. A published
  version is never replaced; a fix is a new version. Manifests are versioned
  (`manifest_version`).
- **Artifact schemas.** Integer versions with JSON Schema documents registered per
  type. Adding an optional field is a minor change within the same version; a breaking
  change is a new version, and old artifacts keep validating against the old schema.

### 7.4 Flight data layout

| Data | Where | Why |
|---|---|---|
| Raw log | Artifact store | Never parsed twice unnecessarily; verifiable |
| Full-resolution series | Parquet artifact in the artifact store | Columnar, compressed, row-group pruning by time; plugins read it directly |
| Preview series (1 Hz by default) | Parquet artifact in the artifact store | Fast explorer queries without touching full resolution |
| Signal index, units, rates, ranges | PostgreSQL (`flt_signal_index`) | Small, queryable, drives the UI |
| Phases, duration, parameters | PostgreSQL | Small; computed at import and by optional plugins |
| Thumbnails/plots | Artifact store, regenerable | Expensive to compute, cheap to discard |

This split is the reason PostgreSQL stays small. It holds facts about data; it does not
hold samples or files. The artifact store's SQLite holds artifact metadata and file roles;
the bytes live in its CAS directory.

### 7.5 Provenance

Every run records:

- plugin id, version, package hash and manifest hash;
- every input artifact id, type, schema version and hash;
- normalized parameters and their hash;
- the agent device, OS, locale and time zone (environment fingerprint);
- every output artifact id, type, schema version and hash;
- start, end, exit code and ingest method.

The graph is queryable in both directions: "what produced this file" and "what does
this flight feed". A reproduction is a new run with the same inputs and parameters,
explicitly labelled `reproduction_of`; the platform does not claim determinism, because
it cannot see inside the tool.

### 7.6 Retention, deletion and legal hold

- Default retention: 5 years for flights, artifacts, runs and audit (A10), configurable
  per artifact class.
- Deletion is a two-step process: an administrator requests it, a retention job marks a
  tombstone, and bytes are removed after a 30-day grace period. Tombstones remain in
  the audit trail.
- Legal hold blocks deletion for a project or aircraft.
- Derived data may be garbage-collected if it can be regenerated from a retained raw
  log and the parser version is still available; the GC is logged.
- Plugin packages are retained while any run references them; otherwise they follow
  their own retention class.

### 7.7 Backup and restore

| Asset | Method | Frequency | RPO |
|---|---|---|---|
| PostgreSQL | WAL archiving + base backup (pgBackRest) | Continuous WAL, daily base | 1 hour |
| Artifact store SQLite | Online backup (`sqlite3 .backup`) | Hourly + before upgrades | 1 hour |
| Artifact store CAS | Incremental backup to NAS (restic repository) | Nightly | 24 hours |
| Manifests, config, secrets | Encrypted backup | On change + nightly | 24 hours |
| Audit exports | Signed daily file, replicated to NAS | Daily | 24 hours |

Restore is tested monthly on a scratch host: restore PostgreSQL and the artifact store
SQLite to a point in time, restore the CAS, verify a random sample of hashes, start the
hub read-only, then switch. Restore steps and expected timings are kept in the operations
runbook, not in this document (C4, QA6).

---

## 8. Deployment and operations

### 8.1 Topology

```mermaid
flowchart LR
  subgraph LAN
    subgraph WS[Windows 10/11 workstation]
      BR[Browser]
      AG[Agent per user]
      PC[Plugin cache]
      RUN[Run directories]
    end
    subgraph SRV[Hub host - Linux headless]
      RP[Reverse proxy TLS]
      HB[Hub + workers]
      PG[(PostgreSQL 15+)]
      AS[(Artifact store: SQLite + CAS on SSD)]
    end
    NAS[(Backup NAS)]
    CA[Internal CA]
  end
  BR -->|443| RP
  AG -->|443 outbound| RP
  AG -->|443| AS
  RP --> HB
  HB --> PG
  HB --> AS
  AS -->|nightly| NAS
  PG -->|WAL + base| NAS
  CA -. certificate .-> RP
```

The hub runs on headless Linux (preferred) or Windows Server; both are supported
because the hub is a normal service with no GUI dependency. The artifact store runs as a
separate service with its own SQLite database and CAS directory; it can stay on the hub
host or move to its own host without changing the contract. Workstations are Windows
10/11. Linux workstations can run the agent for CLI plugins but cannot host GUI plugins
(A3).

### 8.2 Server sizing

| Resource | Planning value | Rationale |
|---|---|---|
| CPU | 8 vCPU | Parsing and validation run in workers |
| RAM | 32 GB | 8 GB for PostgreSQL, rest for page cache and workers |
| Disk | 6 TB usable SSD | 5 years at 1 TB/year plus restore headroom |
| Network | 1 Gbps | Uploads and plugin packages |
| OS | Linux headless (or Windows Server) | No GUI needed |

### 8.3 Clients, launcher and agent

- The workstation-side stack is installed by a per-user launcher: a signed bootstrap
  installs a private pinned CPython, the agent's virtual environment, a local wheelhouse
  and per-plugin environments under `%LOCALAPPDATA%\UAVPlatform`. No admin, no service,
  no driver, no system PATH changes.
- The launcher supports online install from the hub and offline install from a bundle;
  updates are staged side-by-side and switched after active runs finish, with rollback.
- Autostart via `HKCU\...\Run`; tray icon shows connection, running jobs, updates.
- Device registration requires an administrator to approve the device once; tokens are
  stored with DPAPI and revoked server-side.
- The agent caches plugin packages and materialized artifacts by artifact id and hash; a
  second run of the same input does not re-download it.
- Auto-update downloads a signed agent package from the hub, verifies it, stages it and
  swaps on exit; the previous version is kept for one-step rollback.

### 8.4 Network and security baseline

| From | To | Port | Purpose |
|---|---|---|---|
| Workstation browser | Hub | 443/TCP | UI and API |
| Workstation agent | Hub | 443/TCP | WSS control |
| Workstation agent | Artifact store | 443/TCP | Materialize inputs and ingest outputs |
| Hub | PostgreSQL | 5432/TCP localhost | Database |
| Hub | Artifact store | 8443/TCP localhost or LAN | Artifact metadata and schemas |
| Hub | NAS | 445 or 22/TCP | Backups |
| Hub | Internal CA / NTP | as configured | Certificate and time |

No inbound connections to workstations. No internet egress is required by the platform;
if the organization permits it for other reasons, plugin egress is still a separate
policy and a residual risk (9.1). TLS uses a certificate from the internal CA; HTTP is
redirected, HSTS is on, and the agent pins the hub's CA.

### 8.5 Install and upgrade

1. **Server.** Offline bundle: Python runtime (or a frozen build), wheel set, static UI,
   migrations, systemd units, backup scripts. `install.sh` creates the database,
   applies migrations, writes a config file with secrets at `0600`, enables services.
2. **Upgrade.** Pre-upgrade backup, stop workers, run migrations, start, health check,
   keep the previous release directory for rollback. Migrations are forward-only and
   compatible with the previous release for one version (expand/contract).
3. **Agent.** Signed auto-update as above; a failed update rolls back and reports.
4. **Plugins.** Published versions are immutable; clients pull on demand; revocation
   blocks new runs and warns about historical ones.

The artifact store is installed from the same offline bundle: its SQLite schema is
migrated with `PRAGMA user_version`, its CAS directory is created, and it runs as a
separate systemd unit. Upgrade order is artifact store first, then hub, so the hub never
references an artifact schema it cannot read.

### 8.6 Monitoring and logs

- Structured JSON logs with `request_id`, `run_id`, `actor`; rotated daily, 30 days
  local, shipped to NAS with the backups.
- `/healthz` (process alive), `/readyz` (PostgreSQL, artifact store, queue depth), `/metrics`
  (Prometheus text format; a local scraper is optional).
- Admin dashboard: queue depth, failed runs, disk usage, backup age, audit chain
  status, agent connectivity.
- Alerts (email or syslog, no cloud): disk above 80 %, backup older than 36 hours,
  audit chain gap, parsing failure rate above 5 %, agent offline for a user with a
  queued job.
- No personal data or tokens in logs; request bodies are not logged by default.

### 8.7 Backup and disaster recovery runbook (summary)

1. Detect: `readyz` fails, disk error, or restore drill.
2. Freeze: stop workers; the hub stays read-only if possible.
3. Restore PostgreSQL and the artifact store SQLite to the last good point in time
   (target RPO 1 h).
4. Restore the artifact store CAS incrementally; verify hashes; resume ingests from
   agent outboxes.
5. Start the hub in read-only mode; run smoke checks (login, open a flight, open an
   artifact by id, run the audit verifier).
6. Re-enable writes; notify users; record the incident in the audit trail.

Expected RTO is 4 hours with the documented hardware (A4, A5). A cold standby server
is optional and out of scope for HA (S1); a spare disk and a tested restore are not.

---

## 9. Quality attributes

### 9.1 Security

**Trust model.** Users are trusted to act within their permissions. The hub is trusted.
Plugins are **approved, not sandboxed**: without containers or administrator rights
(C2), the platform cannot isolate a malicious process from the user's files. What it
can do, and does:

- verify plugin package signatures and hashes at publish and before first run;
- restrict plugin distribution to administrators or approved publishers;
- run plugins as the invoking user, in a per-run directory, with process and time
  limits, never elevated;
- record every artifact, its hash and the ingest method, so tampering after ingest is
  detectable;
- let administrators revoke a plugin version and see which runs used it.

**Residual risks, stated explicitly:** a plugin can read anything the user can read, can
write outside its run directory, and can attempt network access. The organization's
mitigations are organizational and network-level (a dedicated Windows account for
plugin work, egress filtering), not application-level. Pretending otherwise would be
worse than stating it.

**Other controls:** Argon2id password hashing; account lockout and rate limiting;
session revocation; CSRF tokens; TLS with an internal CA; least-privilege database
roles (application, migration, read-only reporting, audit verifier); secrets only in
environment files at `0600`; upload size limits, zip-bomb limits (entry count, ratio,
total uncompressed size), and path-traversal rejection; HTML sanitization for plugin
names and comments; CSP for the hub UI; no plugin content is rendered in the hub
origin.

**Threats addressed:** stolen laptop token (revocable device, expiry, audit), tampered
plugin package (signature and hash), tampered artifact (content hash), unauthorized
read (policy checks on every query and download), replay (idempotency keys, nonces),
time confusion (UTC, skew check).

### 9.2 Auditability

- Every mutation and every access to a restricted object produces an event; failed
  attempts are recorded too.
- The ledger is append-only at the database privilege level and hash-chained
  (5.8). A daily verifier writes a signed digest to the artifact store and the NAS.
- The UI shows a per-object timeline (aircraft, flight, run, artifact) and an
  administrator-wide search by actor, action, object and time.
- Export is CSV and JSON Lines with the chain proof, so an external reviewer can verify
  without the application.
- Audit survives data deletion as tombstones; retention is 5 years by default (A10).

### 9.3 Recoverability

Targets: RPO 1 hour for metadata, 24 hours for artifacts; RTO 4 hours. The platform
degrades read-only rather than corrupting data: writes are transactional, artifacts are
written before metadata commits, and uploads are resumable. Every restore is verified
by hash. The audit chain detects a restore that lost events, because a gap is a gap.

### 9.4 Performance, Python and the database question

**Load arithmetic.** At 15 workstations and 10 concurrent users, the hub sees roughly
50 requests per second at peak. A single FastAPI/Uvicorn process with async database
access handles an order of magnitude more for these CRUD endpoints; the database is the
limit long before the language is. The heavy work is elsewhere:

| Path | Volume | Where it runs | Budget |
|---|---|---|---|
| Import parse | 4/day, 500 MB | Worker processes | p95 ≤ 3 min |
| Signal preview query | ~1 MB Parquet | Hub read path | p95 ≤ 300 ms |
| Full-resolution query | Plugin | Plugin process | Not platform-bound |
| Artifact upload | 1–2 GB peak | Streaming to the artifact store | LAN speed |
| Run orchestration | 50/day | Hub + agent | < 100 ms per transition |
| Audit write | Per mutation | Same transaction | < 10 ms |

**Why Python is sufficient.** The web tier is I/O-bound; parsing runs in worker
processes and leans on native libraries (`pymavlink`'s C MAVLink implementation, NumPy
and PyArrow for `pyulog`); plugin compute is not Python's problem because plugins are
separate executables. Nothing in the request path uses pandas or loads a whole flight.
If a budget is missed, the architecture has a clean escape hatch: the parser or a query
module can be rewritten in Rust/Go/C# behind the same contract, because it is already
isolated behind a worker and an artifact boundary. A load test with recorded budgets is
a phase-1 gate (12), not an act of faith.

**One PostgreSQL instance, not sharded.** Domain metadata after five years is under
10 GB at the planning rate: roughly 5,000 flights and tens of thousands of runs, plus a
few million audit rows. Artifact metadata lives in the artifact store. PostgreSQL handles
this on modest hardware; sharding would add operational cost with no benefit (C4, S1).
Three rules keep it true:

1. **No blobs in PostgreSQL.** Logs, series, packages and outputs live in the artifact
   store: metadata in its SQLite database, bytes in the content-addressed directory.
   PostgreSQL stores hashes, sizes and artifact ids, not file content. This keeps its
   backups small and restores fast.
2. **Partition only when measured.** `aud_event` is partitioned by month from day one
   because it is append-only and grows forever; `run_event` follows if it exceeds ~50
   million rows. Signal samples are not in the database at all.
3. **Index for the queries you have.** B-tree on foreign keys and natural keys, BRIN on
   time columns, trigram indexes for search. No speculative indexes.

If the organization later needs analytical SQL across signal data, the answer is a
read-only replica or DuckDB over exported Parquet, not a second system of record. If a
single table ever exceeds the machine, the metadata model partitions cleanly by
project or aircraft; that remains a future option, not a v1 feature.

### 9.5 Operability

One server, one database, one file store, one deployable, one agent. No broker, no
cache server, no container runtime, no service mesh, no external object store. The
queue is `SELECT ... FOR UPDATE SKIP LOCKED`. Upgrades are a script and a health check.
Backups are two jobs and a monthly restore drill. This is the direct answer to C4.

### 9.6 Maintainability and evolvability

- Module boundaries are enforced by a dependency test; cross-module access goes through
  interfaces.
- Contracts are versioned and documented next to the code; JSON Schemas are the source
  of truth for manifests and artifact types.
- The parser is the first extraction candidate; the agent protocol is versioned so an
  older agent can be rejected with a clear message rather than failing strangely.
- Feature flags are not planned for v1; phases deliver working slices instead.

---

## 10. Failure modes

| Failure | Detection | User-visible behavior | Recovery | Data |
|---|---|---|---|---|
| Hub down | Agent heartbeat fails; UI unreachable | UI unavailable; running plugins continue; results wait; new runs impossible | Restart service; agents reconnect and flush outboxes | No loss; ingests resume by artifact id and hash |
| PostgreSQL down | `/readyz` fails; connection errors | Login and all writes fail closed; reads 503 | Restart; restore only if corrupt | No acknowledged write lost |
| Artifact store down | `/readyz`, connection errors, disk alert | Imports and new runs rejected with a clear message; reads of local copies still work | Restart; free space; retry | No partial artifact registered |
| Worker crash mid-parse | Job lease expires | Flight stays `parsing`, then `failed` with retry option | Requeue; parse is idempotent | Raw log retained |
| Agent offline | Heartbeat timeout | Job queued, then expired with reason | User logs in again; re-run | None |
| Plugin crash | Exit code / signal | Run `failed`, log available | Re-run or fix plugin | Partial outputs discarded |
| Plugin hangs | Timeout or user cancel | Cancel within 5 s; `canceled` | Kill process tree | Partial outputs discarded |
| Output missing | Required output absent after finish | `failed` with `output_missing`; user can attach | Attach or re-run | No artifact claimed |
| Wrong file attached | Validation fails hash/schema | Run `failed` at validation | Attach correct file | Nothing registered |
| Upload interrupted | Chunk NAK / timeout | Progress pauses, resumes | Retry from last chunk | No duplicate artifact |
| Duplicate import | Hash exists | Existing flight returned; notice shown | None needed | No duplicate |
| Concurrent catalogue edit | Revision `effective_from` conflict | Conflict message with both versions | Choose a new effective date | No lost revision |
| Clock skew > 5 min | Heartbeat | Job rejected with reason | Fix NTP | None |
| Audit chain gap | Daily verifier | Admin alert; mutations still blocked only if audit is down | Restore ledger or investigate | Possible tamper, flagged |
| NAS unavailable | Backup age alert | Platform works; RPO at risk | Restore backup target | None immediately |
| Compromised plugin | Signature/behavior/audit review | Version revoked; runs flagged | Remove, re-run with clean version | Review affected artifacts |
| Server loss | Host down | Full outage | Restore to new host (8.7) | Up to 1 h metadata, up to 24 h artifacts |

---

## 11. Decisions, open questions, assumptions

### 11.1 Decision log

| # | Decision | Alternatives considered | Why |
|---|---|---|---|
| D1 | Hub-and-agent modular monolith | Microservices + bus; shared folder + desktop app | Fewest moving parts for one team (C4); strong consistency for provenance (R9); plugin execution at the desk is required anyway (R5, C3). |
| D2 | PostgreSQL as domain system of record and job queue | SQLite, files, message broker | Transactions, constraints, `SKIP LOCKED` queue, mature backup; artifact content stays in the artifact store. |
| D3 | Separate artifact store: SQLite metadata + content-addressed files | Blobs in PostgreSQL; MinIO/S3; shared network drive | Central, immutable, deduplicated, verifiable; file-based SQLite avoids putting artifact rows and large blobs into PostgreSQL; SMB is unsafe for concurrent writes. |
| D4 | Append-only revisions and immutable artifacts | Mutable rows with history tables; event sourcing for everything | Directly satisfies R1 and R9 with far less complexity; history is a natural consequence, not a reconstruction. |
| D5 | Single hub, no HA | Clustering, active/passive with automatic failover | HA is explicitly out of scope (S1); a tested restore beats an untested cluster for this team. |
| D6 | Agent executes plugins outbound-only | Server-side execution; inbound RPC to workstations | Clients have no admin and sit behind firewalls; requirement says run on the user's computer (R5). |
| D7 | Manifest + four adapters, no plugin API | Mandatory plugin SDK; wrapping every tool | Tools are black boxes (C3); an SDK would exclude existing tools. |
| D8 | Agent-owned Edge app window with a per-run profile | WebView2; default browser; iframe in hub UI | No admin rights or extra runtime; outputs go to descriptor paths, downloads are captured there; weaker than engine-level interception, compensated by explicit confirmation and manual attach. |
| D9 | Signed packages plus administrator approval | Open self-service publishing | Limits supply-chain risk given the weak sandbox (9.1). |
| D10 | Local accounts first, LDAP optional later | LDAP-only from day one | Offline operation and a small user base (A12); avoids a hard dependency on directory availability. |
| D11 | Custom roles with permissions and scopes | Fixed admin/user pair; per-object ACLs | R8 asks for custom RBAC; permissions + scopes are simpler to reason about than per-object ACLs and cover projects, aircraft and teams. |
| D12 | Python hub, Python agent and Python launcher | .NET agent; Go; Python only on the hub | One language and one runtime on both sides; the launcher solves clean-machine provisioning and plugin isolation; .NET remains a fallback if Windows integration proves insufficient. Contracts are language-neutral. |
| D13 | No broker; PostgreSQL queue | RabbitMQ, Kafka, Redis | One less system to run; queue volume is tiny; transactional enqueue with the run row. |
| D14 | Parquet for series, PostgreSQL for metadata | All series in PostgreSQL; all in files | Keeps the database small and fast; plugins get columnar full resolution; explorer gets a 1 Hz preview. |
| D15 | One database, partition only audit | Sharding; separate databases per module | Load is two orders below the limit; sharding would violate the operability goal. |
| D16 | WAL archiving + restic to NAS | Nightly dumps only; storage snapshots | Meets RPO 1 h for metadata and 24 h for files without a second server. |

### 11.2 Open questions

| # | Question | Why it matters | Default if unanswered |
|---|---|---|---|
| Q1 | Which autopilot formats and firmware versions are mandatory at launch, and can sample logs be provided? | Drives parser choice and test corpus | ArduPilot DataFlash first, PX4 ULog second (A6) |
| Q2 | Are all client machines Windows, or are there Linux desktops? | Agent packaging and GUI plugin support | Windows only (A3) |
| Q3 | Who may publish and approve plugins? Is there a signing key per team? | Supply-chain and RBAC design | Admin approval; one organization key initially (D9) |
| Q4 | Is there a retention or regulatory requirement beyond five years? | Storage sizing, deletion policy | 5 years, configurable (A10) |
| Q5 | May plugins access the network? | Residual risk acceptance and egress policy | No by policy; not technically enforced (9.1) |
| Q6 | Is a NAS available for backups, and what is its capacity? | RPO/RTO and sizing | Yes, ≥ 2× the server data (A5) |
| Q7 | Is BPLA the pilot tool, and is a second tool available for the handoff scenario? | Phase 0 scope; compatibility needs a consumer | Yes; a small reporter is built in phase 1 (A7) |
| Q8 | Are there existing user groups or a directory to mirror? | Role assignment effort | Local accounts, small number of groups (A12) |
| Q9 | Does the server have a fixed hostname and a certificate from the internal CA? | TLS and agent trust | Yes (A11) |
| Q10 | Are flight logs allowed to contain personal data (names, notes)? | Redaction and access scope | Treated as technical data; no special handling |

### 11.3 Assumptions

| # | Assumption |
|---|---|
| A1 | 15 workstations (10–20), 30 users, 10 concurrent. |
| A2 | ~1,000 flights per year; logs 100–500 MB. |
| A3 | Clients run Windows 10/11; the hub runs headless Linux (Windows Server supported). |
| A4 | Server: 8 vCPU, 32 GB RAM, 6 TB usable SSD. |
| A5 | A NAS with at least twice the server data capacity is available for backups. |
| A6 | ArduPilot DataFlash is the first format; PX4 ULog follows. |
| A7 | `suggestion/BPLA_Копия` is representative of the tool population and is the phase-0 pilot; a second consumer tool will be provided. |
| A8 | Tools are approved by an administrator and treated as trusted code (9.1). |
| A9 | LAN capacity is at least 1 Gbps at the server and 100 Mbps per client. |
| A10 | Five-year retention for flights, artifacts, runs and audit, configurable. |
| A11 | An internal CA and NTP are available. |
| A12 | Local accounts are acceptable initially; LDAP is optional later. |
| A13 | Tool packages may bundle their runtimes and dependencies for offline use. |
| A14 | Interactive plugins run in a logged-in user session. |
| A15 | A single hub host is acceptable; no server-side execution fallback in v1. |
| A16 | Time is synchronized to within 5 minutes on all hosts. |
| A17 | No classified data; access control is by role and project, not by data classification. |
| A18 | The organization can enforce network egress policy outside the platform. |

---

## 12. Roadmap

| Phase | Duration | Scope | Exit criteria |
|---|---|---|---|
| 0. Prove the hard parts | 3–4 weeks | BPLA spike end-to-end: bundle the runtime, discover the port, embed the UI, ingest a dataset, verify hashes; DataFlash parse of three real logs; artifact store + provenance + audit skeleton; benchmark baseline. No RBAC beyond login. | BPLA output registered and re-openable by hash; re-import of a log is a no-op; parse p95 within budget; a written note on what failed and the fallback used. |
| 1. Single source of truth | 8–10 weeks | Catalogue with revisions; idempotent import; flight explorer (duration, phases, signals, parameters); tool registry with manifests and approval; CLI and GUI runs; handoff with compatibility check; custom RBAC; audit search; backups and restore drill. | Three real flights, two real tools, ten users in daily use; a result can be traced to its log, aircraft revision and tool version in under a minute; restore drill passes. |
| 2. Operate and trust | 6–8 weeks | Plugin signing and revocation; validators for the main artifact types; retention and GC; admin dashboards; load tests against budgets; packaging and upgrade automation; agent auto-update; documentation and runbooks. | 30 days without unplanned downtime; all QA scenarios pass; a new engineer can install a server and an agent from the bundle without help. |
| 3. Evolve | ongoing | PX4 support; search across provenance; optional LDAP; optional server-side runner for headless CLI tools; partitioning if measurements demand it; API tokens for external tools. | Driven by measured demand, not by this document. |

The configurator (4.13) is delivered in parallel: C0 catalogue and import, C1 builds and
estimates, C2 test curves and comparison, C3 digital shadow.

Deliberately deferred: multi-tenancy, HA/clustering, automatic pipelines, simulation in
the platform, mobile clients, cloud storage, and a public plugin marketplace.

---

## 13. Appendices

### 13.1 Traceability

| Requirement | Where satisfied |
|---|---|
| R1 catalogue with readable history | 4.3, 7.2, 7.3, 6.1 |
| R2 idempotent flight import | 5.1, 5.2, 6.1, QA1 |
| R3 flight exploration | 4.6, 7.4, 5.2 |
| R4 tool registration | 4.7, 5.4 |
| R5 local run, watch, cancel, results | 4.8, 4.9, 5.5, 5.6, 6.2 |
| R6 handoff with compatibility | 5.7, 6.4 |
| R7 who did what | 4.11, 5.8, 9.2 |
| R8 custom access levels | 5.9, 9.1 |
| R9 aircraft ↔ flight ↔ run ↔ result | 7.5, 6.4 |
| R10 find and explain | 4.3 search, 7.5, 9.2 |

### 13.2 Glossary

| Term | Meaning |
|---|---|
| Hub | The server-side application: API, UI, workers, database. The artifact store is a separate service. |
| Agent | Per-user workstation component that runs plugins and materializes/ingests artifacts |
| Plugin / tool | A third-party engineering program registered with a manifest |
| Artifact | Immutable bytes plus a typed descriptor; identified by id and SHA-256 |
| Artifact store | Separate service with a SQLite metadata database and a content-addressed directory |
| CAS | Content-addressed directory inside the artifact store: files named by their hash |
| Artifact type | Namespaced semantic type, e.g. `uav-swarm.dataset`; compatibility unit with `schema_version` |
| Run descriptor | `run.json` passed to the plugin with input/output paths, parameters and run id |
| Run | One execution of one plugin version on a fixed set of input artifacts and parameters |
| Provenance | The recorded edges from input artifacts through a run to output artifacts |
| Revision | An append-only version of a catalogue entity, effective from a date |
| Compatibility | Type, version range, format, cardinality, roles and validator all pass |
| Run directory | Per-run directory where inputs are materialized and outputs are written |
| Ingest | The method by which outputs were stored: descriptor path, download or attached |
| Project | Lightweight grouping for results not tied to a single flight, and a scope for RBAC |

### 13.3 Dependency licence check (gate for phase 0)

New dependencies require a licence and size check before adoption. The expected set and
licences to verify:

| Component | Licence (verify before adoption) |
|---|---|
| PostgreSQL | PostgreSQL License |
| FastAPI, Pydantic, SQLAlchemy, Alembic | MIT |
| Uvicorn | BSD-3-Clause |
| psycopg | LGPL-3.0 |
| pymavlink | LGPL-3.0 (dynamic import; internal use) |
| pyulog | BSD-3-Clause |
| pyarrow / Parquet | Apache-2.0 |
| pgBackRest | MIT (verify) |
| restic | BSD-2-Clause |
| python-build-standalone | PSF-2.0 |
| pystray | LGPL-3.0 |
| Pillow | MIT-CMU |
| watchdog | Apache-2.0 |
| psutil | BSD-3-Clause |
| cryptography | Apache-2.0 / BSD-3-Clause |
| httpx | BSD-3-Clause |
| websockets | BSD-3-Clause |
| uPlot | MIT |
| React, Vite | MIT |
| Caddy or nginx | Apache-2.0 / BSD-2-Clause |

Edge is used as an already installed browser and is not redistributed.

No dependency may require internet access at runtime (C1).
