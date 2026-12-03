# Contributing

Two humans share one GitHub repo; each may use their own coding agents/accounts. Proposed split: A core/runtime/macOS; B adapters/Windows/CI/extension. Both agree contracts and review PRs. Assign real owners in issues.

1. Sync main: `git switch main` then `git pull --ff-only origin main`.
2. Create branch `git switch -c feat/12-agent-registry` (issue number and short name).
3. Implement only assigned scope. Review `git status` and `git diff`; stage explicit files; `git commit -m "feat: add agent registry"`.
4. `git push -u origin feat/12-agent-registry`; open PR linked to issue.
5. Other member reviews diff, tests and docs; CI passes; squash merge by authorized human. No direct main commits after bootstrap, no force push main, no self approval. If branch protection unavailable, enforce manually.

Use Conventional Commits (feat, fix, docs, test, chore, refactor). Do not commit secrets, credentials, private logs, local DBs, build binaries. Never reset another person's edits. Update ADR for architecture changes and PROJECT_STATUS on accepted milestones.

Definition of Done: acceptance fulfilled, tests and OS evidence, CI pass or explicitly blocked/not applicable, reviewed diff, no secret, docs/contract updated, blockers stated, human approval. License pending; do not redistribute until agreed.
