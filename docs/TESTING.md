# Testing and review

## Phase 0 evidence
Record OS/architecture, CLI version, source URLs and license, supported auth (no secrets), exact sanitized commands, exit codes, test fixture, resulting diff, logs, blocked items. A real Lead invokes real Worker via supported interface without copying prompts. Use disposable Git repo. Test path spaces and cancellation. If account quota unavailable, record blocked; never present mock as real.

## Later test matrix
Unit: role capability/lease, DAG cycles, retry budget, quota unknown, cost guard, redaction, task transitions. Integration: real/mock adapter distinguished, cancellation and process tree, worktree concurrency, SQLite migration, crash/restart reconciliation, partial output and untracked files, fallback to different agent, no duplicate task dispatch, validation failure. Cross-platform: macOS ARM64 and Windows x64 native. UI: profile/role/task views, reconnect to runtime after closure. Security: malicious task content, unauthorized operations, secret leakage, paths outside workspace; worktree is not sandbox.

Proposed CI once Rust code exists: cargo fmt --all -- --check; cargo clippy --workspace --all-targets -- -D warnings; cargo test --workspace. Add frontend checks once frontend exists. Report skipped tests with reason. No CI workflow pretending to test non-existent code.

Benchmark identical tasks/inputs and acceptance: single vs centralized vs adaptive, quality, premium usage, cost, duration, rework, interventions, resume success. Do not fabricate quota estimates; record unavailable data. Human reviewer confirms acceptance and scope before merge.
