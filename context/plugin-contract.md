# Plugin Contract

Version 1.0 · 4 December 2026

This page is for the team that builds a tool and wants to run it alongside the others. The
tool declares which **artifacts** it consumes and produces. The platform stores artifacts
centrally, gives the tool local copies for the run, and stores the outputs it produces.
The tool never connects to the platform database.

## 1. What you hand over

One folder, zipped for delivery:

```text
my-plugin/
  plugin.json              required
  LICENSE                  required
  params.schema.json       optional: JSON Schema for parameters
  schemas/                 optional: JSON Schemas for artifact types
    scenario.schema.json
    result.schema.json
  bin/                     the program and everything it needs
```

Put everything the program needs in `bin/`. At run time it must not install or download
anything; the network is loopback only, for a local UI.

## 2. plugin.json

You do not have to write this by hand: the same fields are in the **Add plugin** form,
which generates `plugin.json`. A ready file can still be attached and will be parsed into
the form.

```json
{
  "manifest_version": 1,
  "id": "com.example.flight-report",
  "name": "Flight report",
  "version": "1.0.0",
  "publisher": "Example Lab",
  "license": "proprietary",
  "description": "Builds a PDF report from a flight log",
  "lifecycle_stages": ["operation"],
  "execution": {
    "mode": "cli",
    "command": ["bin/flight-report", "{run}"]
  },
  "inputs": [
    {
      "name": "flight",
      "artifact_type": "uav.flightlog.dataflash",
      "schema_version": 1,
      "cardinality": "one",
      "format": "binary",
      "required": true
    }
  ],
  "outputs": [
    {
      "name": "report",
      "artifact_type": "uav.flight.report",
      "schema_version": 1,
      "cardinality": "one",
      "format": "binary",
      "required": true
    }
  ],
  "os": ["linux"],
  "resources": {"cpu": 2, "memory_mb": 2048, "timeout_s": 1800}
}
```

| Field | Meaning |
|---|---|
| `id` | Permanent identifier, never reused |
| `version` | Semver; a fix is a new version |
| `publisher` | Who signs the package and owns it |
| `license` | License name; the text goes in `LICENSE` |
| `lifecycle_stages` | Navigation tags: `concept`, `design`, `production`, `operation`, `maintenance`, `retirement` |
| `execution.mode` | `cli`, `gui_native`, `gui_web` or `manual` (section 7) |
| `execution.command` | Argument array, relative to the package root, no shell; `{run}` is replaced with the descriptor path |
| `inputs[]` | Artifact contracts the tool consumes (section 3) |
| `outputs[]` | Artifact contracts the tool produces (section 4) |
| `os` | What you actually support: `linux`, `windows` |
| `resources` | Timeout is enforced; CPU and memory are best-effort |

`command` is an argument array. If Linux and Windows need different files, pass an object
keyed by `linux` and `windows`:

```json
"command": {
  "linux": ["bin/tool", "{run}"],
  "windows": ["bin/tool.exe", "{run}"]
}
```

`lifecycle_stages` are search and filter tags only. They grant no access.

If the tool has a local web UI, add readiness detection:

```json
"execution": {
  "mode": "gui_web",
  "command": ["bin/tool", "{run}", "--no-open", "--port", "0"],
  "ready": {
    "type": "stdout_regex",
    "pattern": "http://127\\.0\\.0\\.1:(\\d+)/",
    "timeout_s": 120
  }
}
```

## 3. Inputs

An input is an artifact contract. It says what kind of artifact the tool expects, not
where the file is stored. The path is resolved by the platform for each run.

```json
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
]
```

| Field | Meaning |
|---|---|
| `name` | Key used in the run descriptor; unique within inputs |
| `artifact_type` | Semantic type; this is the compatibility unit |
| `schema_version` | Integer version of the artifact type |
| `cardinality` | `one` or `many` |
| `format` | `json`, `csv`, `text`, `binary` or `directory` |
| `schema` | Optional path to a JSON Schema, used for `format: json` |
| `required` | Whether the run can start without this input |

`cardinality: many` means the input is a collection of artifacts of the same type: the
descriptor contains an array, and each element has its own path. `format` describes one
element.

The platform validates the artifact against the declared type and, if given, the schema
before the run. A required input must be present and valid.

## 4. Outputs

An output is also an artifact contract. The tool writes the artifact to the path in the
descriptor; the platform ingests it into the central store after the run.

```json
"outputs": [
  {
    "name": "result",
    "artifact_type": "uav-swarm.result",
    "schema_version": 1,
    "cardinality": "one",
    "format": "json",
    "schema": "schemas/result.schema.json",
    "required": true
  }
]
```

| Field | Meaning |
|---|---|
| `name` | Key used in the run descriptor; unique within outputs |
| `artifact_type` | Semantic type |
| `schema_version` | Integer version |
| `cardinality` | `one` or `many` |
| `format` | `json`, `csv`, `text`, `binary` or `directory` |
| `schema` | Optional path to a JSON Schema, used for `format: json` |
| `required` | Whether the run fails if the output is missing |

- Write only to the output paths in the descriptor.
- For `format: directory`, write files inside the given directory.
- The platform hashes and validates the output, then stores it. A required missing output
  fails the run.

## 5. Run descriptor

For every run the platform writes one JSON file and passes its path where `{run}` appears
in `command`. `{run}` is a placeholder, not a fixed flag: put it wherever your program
expects the descriptor path. The descriptor is the only run-time contract between the
platform and the tool.

```json
{
  "run_id": "run_01JC9Z5Y7C",
  "inputs": {
    "scenario": {
      "artifact_id": "art_01JC9Z3K2Q",
      "artifact_type": "uav-swarm.scenario",
      "schema_version": 1,
      "format": "json",
      "path": "/runs/run_01JC9Z5Y7C/in/scenario.json",
      "sha256": "9f2c..."
    }
  },
  "outputs": {
    "result": {
      "path": "/runs/run_01JC9Z5Y7C/out/result.json",
      "format": "json"
    }
  },
  "params": {"N": 50, "delta": 2.0}
}
```

- `inputs` keys are the `name` values from the manifest.
- For `cardinality: many`, the value is an array of the same shape.
- `outputs` keys are the `name` values from the manifest.
- `path` is an absolute path to a local copy; it is valid only for this run.
- `params` is present only if the manifest declares parameters.
- The descriptor file itself is read-only.

The tool does not write to the central store and does not need its credentials. It reads
the input paths and writes the output paths.

## 6. Parameters and result schemas

Parameters are passed in `params`, already validated against `params.schema.json`.

Example `params.schema.json`:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Flight report parameters",
  "type": "object",
  "properties": {
    "N": {"type": "integer", "minimum": 1, "maximum": 1000},
    "delta": {"type": "number", "exclusiveMinimum": 0}
  },
  "required": ["N", "delta"],
  "additionalProperties": false
}
```

Example `schemas/scenario.schema.json` for an input artifact:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Swarm scenario",
  "type": "object",
  "properties": {
    "N": {"type": "integer", "minimum": 1},
    "delta": {"type": "number", "exclusiveMinimum": 0},
    "seed": {"type": "integer"}
  },
  "required": ["N", "delta"],
  "additionalProperties": true
}
```

Example `schemas/result.schema.json` for a JSON output:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Swarm result",
  "type": "object",
  "properties": {
    "runs": {"type": "integer", "minimum": 0},
    "collision_rate": {"type": "number", "minimum": 0},
    "warnings": {"type": "array", "items": {"type": "string"}}
  },
  "required": ["runs"],
  "additionalProperties": true
}
```

These are shapes, not a required vocabulary. Use the fields your tool actually produces.
The platform validates JSON artifacts against the schema before storing them.

## 7. Execution modes

| Mode | How it runs |
|---|---|
| `cli` | No window; stdout and stderr are captured; exit 0 means success |
| `gui_native` | A desktop window; the result is written to the output paths |
| `gui_web` | A local HTTP server; the UI is opened at the printed URL |
| `manual` | The user runs the tool and attaches the result |

For `gui_web`:

- bind to the literal `127.0.0.1`, not `localhost`, on port `0` (the OS picks a free port);
- `localhost` may resolve to `::1`, and the printed URL must match the bound address;
- print the URL to stdout, for example `http://127.0.0.1:<port>/`;
- accept `--port 0` and `--no-open`; do not open a browser yourself.

If a run is cancelled, the process gets `SIGTERM`. After 5 seconds it and its children are
terminated. Stop cleanly and leave no child processes behind.

## 8. Artifacts and pipelines

Every output becomes a first-class artifact in the central store:

- `artifact_id` — stable identifier;
- `sha256` — content identity;
- `artifact_type` and `schema_version` — compatibility unit;
- `format` and `cardinality`;
- `producer_run_id` and `producer_plugin`.

To consume another plugin's output, declare an input with the same `artifact_type` and a
compatible `schema_version`. The platform checks the match, materializes the artifact and
puts its path in the run descriptor. No one copies files between tools by hand.

If the artifact is incompatible, the run does not start and the UI explains which type or
version is expected.

## 9. Handing over

1. Zip the folder.
2. If you have a publisher key, sign the package and put `signature.ed25519` next to
   `plugin.json`. Without a key, the administrator signs it.
3. Send the zip to the administrator.
4. The administrator validates the manifest, the artifact contracts and the package,
   checks the signature and tags, then approves the version.
5. Run a smoke test on sample artifacts. The version is then usable.

Until the version is approved, the package is not run. The signature, the package SHA-256
and the manifest are checked; the code is not reviewed.

## 10. Versions

- A published version is immutable; a change is a new `version`.
- A revoked version cannot start new runs.
- `manifest_version` changes only with the manifest format; this document is version 1.0.
- `schema_version` changes when the artifact structure changes; old versions stay
  readable and are never silently upgraded.

## 11. Checklist

- [ ] `plugin.json` with `manifest_version: 1`, `id`, `version`, `execution`, `inputs`,
  `outputs`, `os`.
- [ ] Every input and output declares `artifact_type`, `schema_version`, `cardinality`
  and `format`.
- [ ] JSON artifacts have a JSON Schema in `schemas/` and declare it in `schema`.
- [ ] `command` uses `{run}` and reads the descriptor path from it.
- [ ] The tool reads only the input paths and writes only the output paths.
- [ ] For `gui_web`: `127.0.0.1`, `--port 0`, URL printed, `--no-open` honoured.
- [ ] No network, no installs, no absolute paths in the package.
- [ ] Exit 0 on success, non-zero on failure; clean stop on `SIGTERM`.
- [ ] Dependencies in `bin/`; `LICENSE` present.
- [ ] Package validated and signed.
- [ ] Tested with an optional input absent, a `many` input, and a cancel mid-run.
