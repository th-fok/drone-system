# Telemetry and flight logs

Status: baseline v2.0 · 7 December 2026 · implemented as a module inside the hub.

This document describes how raw flight logs and their derived data are stored. It does not
define the configurator catalogue (`catalog.db`) or plugin artifacts; those are separate
registries.

## 1. Ownership

| Data | Owner |
|---|---|
| Raw log bytes, hash, format, upload metadata, retention | Telemetry module |
| Flight record, aircraft binding, build proposal, phases, signal index, parameters | Telemetry module |
| Build revision confirmed from a flight | Configurator |
| Derived Parquet series, plugin outputs | Artifact registry |
| Runs, provenance, audits | Hub |

Raw logs never go into the artifact store. Artifacts never go into the log store. They are
linked by identifiers: a flight references `aircraft_id`, `build_revision_id` and
`log_id` + `sha256`.

**Deployment.** In v1 telemetry is a module of the hub with its own PostgreSQL schema
(`telemetry`) and its own CAS namespace (`cas/logs/`). It has no separate process and no
separate database server. The module interface is deliberately narrow (`put`, `get`,
`open`, `find_by_hash`, `tombstone`), so it can be extracted into a service later without
changing callers.

## 2. Storage

- Raw bytes: content-addressed store `cas/logs/sha256/ab/cd/<hash>`, immutable.
- Metadata: PostgreSQL schema `telemetry`, table `tel_log`.
- Deduplication: unique `sha256`; uploading the same bytes twice returns the existing log
  and records `telemetry.deduplicated`.
- No blobs in PostgreSQL; no log bytes in the database.

```sql
tel_log(
  id            text primary key,          -- log_...
  sha256        char(64) not null unique,
  bytes         bigint not null,
  format        text not null,             -- ardupilot.dataflash, px4.ulog, unknown
  source        text,                      -- upload, import, agent
  original_name text,
  captured_at   timestamptz,
  uploaded_by   text not null,
  uploaded_at   timestamptz not null,
  status        text not null,             -- stored, verified, quarantined, deleted
  retention     text not null,             -- default_5y, legal_hold
  notes         text
)
```

`tel_log_alias(id, log_id, name, source, seen_at)` keeps original names when the same bytes
arrive under different names.

A flight row keeps `log_id`, `sha256`, `aircraft_id`, `build_revision_id`, parser version,
status, duration, start time and the phase index. Series are stored as Parquet artifacts in
`cas/artifacts/`; the telemetry database keeps only their index and preview metadata.

## 3. API

The UI talks to the hub; telemetry endpoints are part of the hub API under `/api/v1`.
They are not exposed as a separate public service.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/v1/imports` | Start upload, returns import id and chunk URL |
| `PUT` | `/api/v1/imports/{id}/chunks` | Resumable upload |
| `POST` | `/api/v1/imports/{id}/commit` | Verify hash, deduplicate, create flight |
| `GET` | `/api/v1/logs` | List/filter by aircraft, format, date, hash |
| `GET` | `/api/v1/logs/{id}` | Metadata |
| `GET` | `/api/v1/logs/{id}/content` | Download (Range supported) |
| `GET` | `/api/v1/logs/by-hash/{sha256}` | Deduplication lookup |
| `DELETE` | `/api/v1/logs/{id}` | Tombstone under retention rules |
| `POST` | `/api/v1/logs/{id}/verify` | Re-hash and verify |

Errors use `application/problem+json`. Every call is audited; downloads of restricted logs
are audited as well.

## 4. Import flow

1. The user selects a log and an aircraft.
2. `POST /imports` creates an upload session.
3. Bytes stream to a temporary file; SHA-256 is computed while streaming.
4. On commit the hash is looked up:
   - exists → return the existing `log_id`; no duplicate bytes;
   - new → move into `cas/logs/`, insert `tel_log`, status `stored`.
5. A flight row is created, referencing `log_id` and `sha256`, status `parsing`.
6. A parser worker reads the log through the telemetry module and writes derived Parquet
   artifacts and the signal index.
7. The flow ends with `flight.imported` in the audit trail. Re-importing the same file is a
   no-op.

One log may contain several flight segments. Each segment becomes its own flight with an id
derived from `(sha256, segment_index)`; the raw log is stored once.

## 5. Build proposal from a log

A log carries enough information to propose how the aircraft was built, but never enough to
prove it. The parser extracts:

- board and firmware from `MSG`;
- frame class and type, motor count, battery cells and capacity, ESC protocol, hover
  throttle and other relevant `PARM` values;
- measured behaviour (power, current, RPM where available) for later comparison.

The result is a **build proposal**: a JSON object with every field marked `measured`,
`derived` or `unknown`, plus the source parameter names. The engineer reviews it in the
configurator, corrects it, and confirms a `build_revision`. Only then does the flight link
to that revision. Proposals are audited and never write the catalogue automatically.

This is what allows the configurator to start from a real drone: replace a motor or an ESC,
recalculate weight, thrust, current and flight time, and compare revisions.

## 6. Parser

- First format: ArduPilot DataFlash (`.bin`, header `A3 95`), parsed generically from FMT
  records. The phase-0 corpus contains ArduCopter 4.7.0-dev and 4.8.0-dev logs, 7–16 MB,
  from three different boards.
- Sparse logs are normal: one corpus log has no IMU/GPS/BARO records. The parser must not
  require a fixed message set.
- PX4 ULog is a later format; the flight record keeps the parser version so old results
  remain interpretable.
- Parsing runs in a worker process, not in the request path. A failed parse leaves the raw
  log stored and the flight `failed`; re-parsing is possible without re-uploading.
- No external converter is needed: the parser reads `.bin` directly and produces Parquet
  and JSON.

## 7. Security and audit

- Permissions: `telemetry.read`, `telemetry.write`, `telemetry.delete`.
- The telemetry module uses its own database role; other modules do not read its tables.
- TLS on the wire; the server disk is encrypted.
- Size and format checks; uploaded content is never executed.
- Quotas per user and per day.
- Audit: upload, deduplicate, download, verify, tombstone, build proposal confirmed.
- Treat logs as sensitive: they contain GPS traces, mission routes and equipment ids.

## 8. Sizing and retention

The phase-0 corpus is 7–16 MB per log. At 1,000 flights per year and 500 MB worst case,
five years is roughly 2.5 TB; the server disk is sized for it. Raw logs, derived Parquet and
artifact bytes are separate namespaces with separate retention policies.

Default retention: five years for logs, flights and artifacts; legal hold blocks deletion.
A tombstone removes bytes after a grace period but keeps the audit trail.

## 9. Failure behaviour

| Failure | Behaviour |
|---|---|
| Disk or CAS unavailable | Upload rejected before commit; existing flights readable; retry |
| Hash mismatch | Upload rejected; temporary file discarded |
| Parse fails | Raw log kept; flight `failed`; retry possible |
| Telemetry module unavailable | New imports refused with 503; existing flights readable |
| Duplicate upload | Existing log returned; audit event; no new bytes |
| Build proposal rejected | Flight stays linked to no revision; can be proposed again |

## 10. Acceptance criteria

- Uploading the same log twice returns one log and one hash.
- All three corpus logs parse; sparse logs do not fail the import.
- A flight references the log by id and hash and the aircraft by id.
- A build proposal can be generated, reviewed and confirmed; the flight then references the
  build revision.
- A database dump contains metadata, not log bytes.
- Restore verifies the hash of every log and artifact.
