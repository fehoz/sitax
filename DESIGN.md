# sitax design notes

Scope: patch stat for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Commit dates and author dates differ after a rebase, so the parser treats that case explicitly.
