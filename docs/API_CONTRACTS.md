# Draft contracts — not frozen

Phase 0 verifies supported integration; Phase 1 freezes interfaces via ADR and tests. No claim of existing APIs.

| Entity | Required fields (proposed) |
|---|---|
| Agent | agent_id, adapter_type, capabilities, enabled, credential_ref |
| Profile | project_id, role_bindings, fallback_chain, cost_policy, concurrency |
| Task | task_id, project_id, requirements, acceptance, dependencies, status, idempotency_key |
| Attempt | attempt_id, task_id, agent_id, worktree, started_at, finished_at, error_kind |
| Checkpoint | task_id, attempt_id, base_commit, artifact_ref, completed_steps, remaining_steps, validation, next_action |
| Quota | agent_id, scope, observed_at, remaining?, reset_at?, source, confidence |
| Event | event_id, task_id, attempt_id?, type, timestamp, redacted_payload |

Adapter interface: discover, capabilities, execute(task), cancel(attempt), quota (optional). Streaming events started/output/progress/finished/failed. Adapter cannot independently merge or change roles. Typed errors quota_exhausted, rate_limit, auth, timeout, process_failure, validation_failure, unsupported, unknown. Distinguish retryable and terminal errors.

Task lifecycle: queued -> running -> validating -> completed; blocked/interrupted/failed/cancelled states. Attempts separate from tasks; retry bounded, backoff and circuit breaker. Cancel or isolate old process before new writer; checkpoint stores untracked files as well as diff, with redaction and workspace manifest.

MCP proposed: list_agents, delegate_task, get_task_status, get_task_result, cancel_task, save_checkpoint, resume_task, switch_lead. Project scope, explicit permissions and idempotency for writes; delegation returns task ID promptly, status via polling/event. No recursive delegation loops. API/IPC transport TBD after PoC. Authenticated local endpoints; UI does not directly mutate database.
