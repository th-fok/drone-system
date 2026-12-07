# AGENTS.md — working rules for AI agents

Applies to any agent working in this repository, regardless of language, stack or
domain. This file contains rules only; project knowledge belongs elsewhere.

## 1. Before work

- Read this file in full before the first command.
- Inspect the repository: tree, documentation, configuration, current branch and the
  state of the working tree.
- If the working tree contains changes you did not make, stop and report instead of
  overwriting or reverting them.
- Restate the task and list your assumptions. Ask only when a decision is
  irreversible or genuinely ambiguous; otherwise choose the simplest option that
  satisfies the request and record the choice.

## 2. Work in small steps

- One logical change at a time; keep the project runnable after every step.
- Keep a short plan outside tracked files, for example in the chat or a scratch
  directory. Do not add planning artifacts to the repository.
- Do not refactor beyond the task and do not delete work you did not create.
- Prefer the simplest solution that satisfies the requirement.

## 3. Verify before claiming done

- Run the project's build, tests, type checks and linters.
- Never weaken, skip or delete tests to make checks pass.
- If a check fails, fix it or revert the step and report; never commit a red state.
- For documentation- or configuration-only changes, name the checks that are not
  applicable and why.

## 4. Dependencies, secrets, safety

- New dependencies require justification and a license and size check; prefer the
  standard library.
- No secrets, tokens, keys or personal data in the repository or in logs. Use
  environment variables or a secret store.
- Access control fails closed: deny by default, allow explicitly.
- Destructive or irreversible actions (data deletion, history rewrite, force push,
  dropping databases) require a verified backup and explicit confirmation.

## 5. Contracts and documentation

- Document non-obvious contracts where they live: APIs, configuration, data formats,
  statuses, permissions.
- When behavior changes, update the documentation in the same change.
- Record decisions with context, alternatives considered and the reason for the
  choice.
- User-facing errors must be understandable; technical details belong in logs.

## 6. Commits

- Commit only coherent, verified changes.
- The message states what changed and why.
- Do not rewrite shared history and do not push without approval.

## 7. Communication

- Report what changed, how it was verified, the risks, and the next step.
- Be concise and evidence-based; never invent facts or test results.
- State uncertainty explicitly.

## 8. Temporary files

- Use an approved scratch directory outside the repository; do not leave temporary
  artifacts in the working tree.

## 9. Definition of done

- The change works end to end, checks are green, documentation is updated, no secrets
  were introduced, and the report is delivered.
