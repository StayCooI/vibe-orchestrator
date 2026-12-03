# Technology stack (provisional)

Rust + Tokio + Clap for independent core and CLI. rmcp for MCP. SQLite + SQLx + Serde for durable local state. tracing, thiserror/anyhow for observability/errors. Axum only if local HTTP chosen. Git CLI for worktrees. Rust PathBuf and platform-specific process/credential interfaces. Adapters may use TypeScript/Python sidecars if official SDK requires; language-neutral protocol, no extra dependencies without evidence.

VS Code extension: TypeScript, React webview where useful. Vite, Tailwind/shadcn, Zustand/TanStack Query only when warranted. Optional desktop: Tauri 2 + React/TypeScript. GitHub Actions CI on macOS ARM64 and Windows x64; Rust unit/integration tests, Vitest/Playwright for UI when present. Pin versions after verification.

Reuse candidates (not endorsements or verified integrations): Vibe Kanban, LiteLLM (API routing only), OpenCode, Kilo, Goose, Codex CLI, Claude Code, Antigravity. Check upstream docs, license, release activity, auth, platform support, supported MCP/CLI execution, machine-readable output, quota sources and provider policy. Avoid requiring LiteLLM when native adapters suffice.

P0 OS: macOS ARM64, Windows 10/11 x64 subject to supported OS versions. P1 Mac Intel; P2 Windows ARM/Linux. Distribution: CLI/runtime binaries and .vsix; optional .dmg/.exe/.msi. Validate signing/notarization/SmartScreen and dependency redistribution before release. No assumption that every agent supports every OS.
