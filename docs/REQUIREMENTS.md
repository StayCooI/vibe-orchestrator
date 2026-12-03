# Requirements and acceptance

| ID | Requirement | Acceptance evidence |
|---|---|---|
| FR-01 | Agent registry and capabilities | Add/configure agent without core edits; disabled/unavailable excluded |
| FR-02 | Dynamic role profiles | Reject incapable role assignments; one active Lead lease |
| FR-03 | Delegation | Real Lead calls real Worker; stable task ID, output/diff/test, no manual prompt copy |
| FR-04 | Task state and cancel | Cancel process tree; restart reconciles interrupted attempts |
| FR-05 | Checkpoint/resume | Uncommitted changes and new files survive; another agent resumes; no duplicate writer |
| FR-06 | Lead handoff | Old lease invalid; new Lead receives tasks/context; no duplicate dispatch |
| FR-07 | Isolation/validation | Worktree per write task/attempt policy; dependency checks; no failed validation merge |
| FR-08 | Policy | Unknown price blocked in free-only; no secret leakage; sensitive commands approved |
| FR-09 | Cross-platform | Tests on Mac ARM64 and Windows x64; spaces in paths; process cancellation |
| FR-10 | Quota dashboard (P1) | Account/agent/model scope, timestamp, source, reset when known; honest unknown/estimated |
| FR-11 | Adaptive DAG (P1) | Dependency-aware scheduler; bounded concurrency; avoid needless workers |
| FR-12 | UI and profiles (P1/P2) | Extension changes role via runtime; state survives UI closure; desktop optional |

NFR-01: No local LLM or external DB server. NFR-02: redact secrets. NFR-03: process cancellation cross-platform. NFR-04: durable audit of attempts and role/fallback. NFR-05: migration and restart safety. NFR-06: explicit provider policy and cost guard, fail closed for unknown paid status in free-only. NFR-07: least privilege; authenticated local interfaces; user approval for sensitive commands. NFR-08: benchmark RAM/latency before setting numeric targets. NFR-09: packaging/license/signing reviewed before distribution.

Acceptance requires actual evidence, not AI statements. All items are planned, not implemented.
