# Telemetry Log Service

Status: draft for implementation · Version 1.0 · 3 December 2026

Scope: **flight-log files only**. No live/streaming telemetry in v1. The store does not
parse logs; it stores bytes and metadata. Parsing belongs to the flight ingest/worker.

## 1. Ownership

| Data | Owner |
|---|---|
| Raw log bytes, hash, format, upload metadata, retention state | Telemetry store |
| Flight record, aircraft binding, phases, signal index, derived Parquet | Flight ingest / hub |
| Run, provenance, audit | Hub |

The flight record references `telemetry_log_id` and `sha256`. The telemetry store never
knows about runs or plugins.

The telemetry store is a **separate service from day one**. It has its own code repository and
deployable, its own PostgreSQL database/schema and its own CAS directory. The hub is a client
through a `TelemetryGateway`. This is one supporting service, not a microservices mesh; the
hub remains a modular monolith.

### Why separate

- It is a shared log repository that can outlive the platform.
- Upload/download load and retention differ from the hub's.
- Other systems may need to write or read logs without going through the hub.
- A clean boundary keeps raw data ownership out of the domain modules.

The cost is one more deployable and one more backup target. For a service this small that is
acceptable; the alternative (a module inside the hub) is simpler but couples a shared
repository to the platform's release cycle.

## 2. Storage

- Raw bytes: the service's content-addressed store, path `sha256/ab/cd/<hash>`, immutable.
- Metadata: the service's PostgreSQL table `tel_log`.
- Deduplication: unique index on `sha256`; uploading the same bytes twice returns the
  existing log and writes an audit event `telemetry.deduplicated`.
- No blobs in PostgreSQL; no log bytes in the database.

```sql
tel_log(
  id            text primary key,          -- tel_...
  sha256        char(64) not null unique,
  bytes         bigint not null,
  format        text not null,             -- ardupilot.dataflash, px4.ulog, unknown
  source        text,                      -- upload, import, agent
  original_name text,
  aircraft_id   text,                      -- optional binding
  captured_at   timestamptz,               -- from the log or user
  uploaded_by   text not null,
  uploaded_at   timestamptz not null,
  status        text not null,             -- stored, verified, quarantined, deleted
  retention     text not null,             -- default_5y, legal_hold
  notes         text
)
```

`tel_log_alias(id, log_id, name, source, seen_at)` keeps original names when the same bytes
arrive under different names.

## 3. API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/v1/telemetry/logs` | Start upload; returns upload id and URL |
| `PUT` | `/api/v1/telemetry/logs/{id}/chunks` | Resumable upload |
| `POST` | `/api/v1/telemetry/logs/{id}/commit` | Verify hash, deduplicate, store |
| `GET` | `/api/v1/telemetry/logs` | List/filter by aircraft, format, date, hash |
| `GET` | `/api/v1/telemetry/logs/{id}` | Metadata |
| `GET` | `/api/v1/telemetry/logs/{id}/content` | Download (Range supported) |
| `GET` | `/api/v1/telemetry/logs/by-hash/{sha256}` | Deduplication lookup |
| `DELETE` | `/api/v1/telemetry/logs/{id}` | Tombstone (retention/permission) |
| `POST` | `/api/v1/telemetry/logs/{id}/verify` | Re-hash and verify |

Errors use `application/problem+json`. Every call is audited; download is audited for
restricted logs.

## 4. Import flow

1. User selects a log and an aircraft.
2. `POST /telemetry/logs` creates an upload session.
3. Bytes stream to a temp file; SHA-256 is computed on the fly.
4. On commit, the hash is looked up:
   - exists → return the existing `log_id`; no duplicate bytes;
   - new → move into CAS, insert `tel_log`, status `stored`.
5. Flight ingest creates a flight referencing `telemetry_log_id` and `sha256`.
6. The parser reads the log through `TelemetryStore.open(log_id)` and writes derived
   artifacts to the hub CAS.
7. Audit: `telemetry.uploaded` or `telemetry.deduplicated`, then `flight.imported`.

The import is idempotent by content hash. Re-uploading the same file changes nothing.

## 5. Integration contract

```python
class TelemetryStore:
    def put(stream, *, name, format, aircraft_id, actor) -> LogRef: ...
    def get(log_id) -> LogMeta: ...
    def open(log_id) -> BinaryIO: ...
    def find_by_hash(sha256) -> LogRef | None: ...
    def tombstone(log_id, *, reason, actor) -> None: ...
```

`LogRef` contains `log_id`, `sha256`, `bytes`, `format`.

The methods are the service's HTTP API; the hub does not read its tables. The flight record
keeps `log_id` + hash, so provenance survives an outage.

## 6. Security and audit

- Permissions: `telemetry.read`, `telemetry.write`, `telemetry.delete`.
- TLS on the wire; store on server disk; NAS backup.
- Size and format checks; no execution of uploaded content.
- Quotas per user and per day; configurable.
- Audit for upload, download, dedupe, tombstone, verify.
- Retention: 5 years by default; legal hold blocks deletion; tombstone then bytes removed
  after a grace period.

A log is data, not code. Nevertheless, treat it as sensitive: it may contain GPS traces,
mission routes or equipment identifiers.

## 7. Sizing

The provided sample is 16.3 MB. At 1,000 flights/year:

```text
16.3 MB × 1,000 = 16.3 GB/year
5 years         ≈ 82 GB
```

Even at 500 MB per log, 5 years is ~2.5 TB, within the 6 TB server disk. Derived Parquet
and previews are additional; monitor and apply retention.

## 8. Failure behaviour

| Failure | Behaviour |
|---|---|
| Store/disk unavailable | Upload rejected before commit; existing flights readable; retry |
| CAS full | Upload rejected with clear error; no metadata row |
| Hash mismatch | Upload rejected; temp file discarded |
| Parse fails | Raw log stays stored; flight `failed`; retry possible |
| Telemetry service down | Hub returns 503 for new imports; existing flight metadata and derived data remain readable; uploads queue in the hub outbox |
| Duplicate upload | Existing log returned; audit event; no new bytes |

## 9. Repository and deployment

- **Code:** separate repository `telemetry-service`, or a `services/telemetry` directory in
  the platform monorepo. Use a separate repository if the service has its own release cycle
  and owner; a monorepo is fine for a small team.
- **Runtime:** Ubuntu headless, systemd unit, dedicated low-privilege user.
- **Database:** its own PostgreSQL database (or schema with a separate role), not the hub's
  tables.
- **Storage:** its own CAS directory on server disk, backed up to NAS.
- **API:** HTTPS, service token or mTLS; no public exposure.
- **Backup:** database WAL/base backup plus CAS restic; restore verifies hashes.

The hub calls the service through `TelemetryGateway`; it does not read its tables. If the
service is unavailable, new imports fail with a clear 503 and retry from the outbox; existing
flights and derived artifacts remain readable.

This is a service extraction by design, not a microservices redesign: one supporting service
with a narrow contract, not a mesh of domain services.

## 10. Acceptance criteria

- Uploading the sample twice returns one log and one hash.
- A flight references the log by id and hash.
- The parser reads the log without copying it.
- Deleting a log is a tombstone; the audit trail remains.
- A database dump contains metadata, not log bytes.
- Restore verifies the hash.
