# Pull requests

Write the title and description in Spanish. Review the complete diff against
the target branch before drafting. Include pending changes when preparing a
draft for uncommitted work. Never include secrets or personal financial data.

## Title

Use Conventional Commits with a concise scope and an infinitive verb.
Choose the type that best describes the main change from `feat`, `fix`,
`refactor`, `test`, `perf`, `ci`, `docs` or `chore`.

- `fix(balance): evitar que un movimiento duplicado altere el saldo`
- `docs(agents): organizar las instrucciones por tipo de tarea`

Mark breaking changes with `!` before the colon and explain the migration.

## Description

Start from [.github/pull_request_template.md](../../.github/pull_request_template.md).
Keep **Objetivo**, **Cambios realizados**, **Impacto y riesgos** and
**Verificación**. Remove unused optional sections, guidance comments and
irrelevant checklist items. Link a real issue with `Closes #123` only when
the PR resolves it.

- For documentation, one sentence per required section usually suffices.
- For financial changes, describe the affected invariants and regression
  scenarios. For changes to persisted data, migrations or risky deployments,
  include compatibility, rollback and any irreversible effects.
- Explain significant design decisions. Add synthetic examples or screenshots
  for visible changes and direct reviewers to the most consequential diff.
- Record only observed results. Distinguish local checks from CI, link the
  relevant run when available and explain failures or unverified checks.
  Leave pending items unchecked. Never reuse metrics from an earlier commit.
- Never attach raw Stryker output. Use the sanitized CI reports.
