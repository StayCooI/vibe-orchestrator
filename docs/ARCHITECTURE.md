# Architecture

```mermaid
flowchart TD
  U[Project Owner] --> L[Dynamic AI Lead]
  UI[VS Code / optional Desktop] <--> R[Rust Runtime]
  L <-->|MCP / CLI| R
  R <--> S[(SQLite state)]
  R --> A[Universal adapters]
  A --> W[Cloud coding agents]
  W --> G[Isolated Git worktrees]
  G --> V[Validation and human review]
  V --> R
```

## Layering
Core domain: IDs, roles, capability, task/attempt state, errors. Runtime: scheduler, process manager, policy, checkpoint, role lease, fallback. Storage: SQLite transactions/migrations. Adapters: per-agent supported CLI/SDK/API, capability probe, streaming events, cancel, optional quota. Platform abstraction: macOS process groups / Windows Job Objects, OS credentials, paths. Interfaces: MCP/CLI and optional local API. UI never writes SQLite directly.

## Adaptive strategy
| Pattern | Use when |
|---|---|
| Single | tightly coupled sequential work |
| Delegated | clear bounded task, one worker |
| Centralized | independent modules after contract agreed |
| Independent review | separate evaluator when risk warrants |
| Controlled hybrid | only after MVP and benchmark |
Lead decides; runtime enforces DAG dependencies, permissions, budgets and concurrency. No extra LLM orchestrator. Deterministic tools first, free cloud second, premium only as policy permits.

## Handoff
```mermaid
flowchart TD
  A[Running attempt] --> B{Error or quota?}
  B -->|No| C[Validate output]
  B -->|Yes| D[Stop or isolate old writer]
  D --> E[Persist checkpoint and artifacts]
  E --> F{Eligible fallback?}
  F -->|No| G[Blocked / notify owner]
  F -->|Yes| H[Reconcile workspace and grant lease]
  H --> I[Resume with new agent]
  I --> C
```
Role handoff is separate from task fallback. One active Lead lease per project; revoke old authority transactionally, retain valid running workers and task IDs. No simultaneous writers. Process restart must reconcile attempts before retry. Worktree isolation is not a security sandbox. Avoid external secret exposure and unauthorized shell commands.

Reference hypothesis: https://arxiv.org/abs/2512.08296 and https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/ ; not proof of effectiveness in coding workloads.
