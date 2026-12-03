# Roadmap and gates

| Phase | Deliverable / gate |
|---|---|
| 0 | Discovery: verified OS, CLI/MCP, licensing and policy, real delegation PoC, documented blockers |
| 1 | Minimal core, registry/roles, adapter contract, mock and real adapter, tests |
| 2 | Runtime process/lifecycle, MCP and CLI; Lead actually calls Worker and cancels |
| 3 | SQLite/checkpoint/worktree/validation; restart preserves uncommitted changes |
| 4 | Quota/timeout failover, cross-agent resume and Lead handoff with no duplicates |
| 5 | Adaptive DAG/single/delegated/centralized; dependencies and bounded concurrency |
| 6 | Quota sources/unknown, cost guard, profiles, VS Code extension/setup wizard |
| 7 | Optional Tauri, branding, installers, security review, benchmark, release |

No dates promised; estimate after PoC. No GUI-first development. Each gate requires reviewed PR, test evidence and known limitations; critical failures block progression. If no supported Antigravity headless mechanism, document capability restriction rather than reverse-engineer auth. If free worker unavailable, pause integration, do not silently use paid API.
