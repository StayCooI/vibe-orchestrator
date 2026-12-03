# ADR-0001: Initial direction
Status: proposed baseline, team review pending.

Choose independent Rust runtime, interchangeable roles, cross-platform first, CLI/MCP before IDE, optional Tauri; state in SQLite. AI Lead decides, deterministic runtime executes, no separate LLM orchestrator. Rationale: avoid lock-in, survive Lead failure, reuse editor features, share state across interfaces. Tradeoffs: Rust learning curve, agent SDK diversity, platform-specific cancellation, incomplete quota APIs. Revisit after real PoC; do not assume native integration. Alternatives: extension-only, Node.js-only runtime, full IDE fork, fixed Lead; rejected as default due to independence/maintenance goals, but implementation choices can change via ADR evidence.
