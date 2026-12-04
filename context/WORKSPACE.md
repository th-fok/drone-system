# Workspace layout

Approved project context lives in `context/`. The rest of the tree is either unapproved
material or a handover bundle. These files are project documentation first and agent
context second: write them as clear prose with headings and examples, so a person can read
them without decoding agent shorthand.

| Path | Role | Rule |
|---|---|---|
| `context/` | Approved project knowledge | Read before changing a design; update when a decision changes. This is the source of truth. |
| `suggestion/` | Proposals and unapproved material | Never treat as a decision. Do not copy into `context/` without explicit approval. |
| `to_send/` | Current handover bundles | Each subdirectory must be self-contained. Edit the handover copy here. |
| `data/`, `pgsql/` | Local runtime data | Not versioned; never use as the source of truth. |
| `todo.txt` | Original product brief | Reference, not a specification to edit. |
| `AGENTS.md` | Working rules | Applies to every task. |

## context

- `architecture.md` — canonical platform architecture.
- `architecture-ru.docx` — not present. Do not create, edit or regenerate it until
  explicitly asked. The English architecture may change independently.
- `telemetry.md` — telemetry service design.
- `plugin-contract.md` — external plugin contract, English source.

## suggestion

Unapproved ideas, drafts and third-party material. `plugin-form.md` is a proposal for the
plugin registration UI; the BPLA project is external code kept for reference. Nothing here
is implemented or approved.

## to_send

Each bundle has one `.docx` for transfer and the Markdown sources it is built from.

- `to_send/bpla/` — `bpla-plugin.docx` (transfer), `bpla-brief.md`, `plugin-contract-ru.md`.
- `to_send/students/` — `catalog-task.docx` (transfer), `task.md`, `schema.md`.

Do not add project design notes here. If a handover file needs a design change, change the
source in `context/` first, then update the handover copy.

## data

`data/catalog.db` is the working catalogue database and the approved exception to the
no-databases rule. It is not part of the student handover; the students create their own
`catalog.db` from `schema.md`.

## Creation rules

- Do not create scripts or databases without explicit approval. The catalogue database is
  the current exception.
- Do not add files to `context/` unless they are approved project knowledge.
- Do not edit `suggestion/` or `to_send/` as if they were the architecture.
