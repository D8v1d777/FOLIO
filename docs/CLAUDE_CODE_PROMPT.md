# Claude Code — Folio Implementation Entry Point

This is a short task entry point. The permanent rules live in the root `CLAUDE.md`.

## Mandatory start
1. Read `CLAUDE.md` completely.
2. Read every document listed in its `mandatory_reading` section.
3. Inspect current Git branch, status, recent commits, project files, scripts, and CI state.
4. Read `docs/CLAUDE_HANDOFF.md`; verify its statements against the repository rather than assuming they remain current.

## Fixed implementation objective
Build Folio as a local-first visual bookshelf for Windows desktop and Android using the accepted Tauri 2 + Rust + Svelte 5 + TypeScript + Vite + SQLite architecture. The product and visual constraints in `CLAUDE.md`, `docs/DECISION_LOG.md`, `docs/PRODUCT_BRIEF.md`, `docs/ARCHITECTURE.md`, `docs/UX_SPEC.md`, and `docs/VISUAL_DESIGN_DIRECTION.md` are binding.

## Mandatory working method
Use the full Context → Reconcile → Plan → Implement → Test → Review → Fix → Retest → Handoff loop from `CLAUDE.md`. Present the plan and acceptance criteria before code changes. Work on only the current roadmap phase. Do not start the next phase automatically.

## First authorised task — Phase 0
Phase 0 is foundation verification only:
- Verify the existing Tauri 2 + Svelte 5 starter on Windows.
- Correct only configuration/build issues required for a reliable development build.
- Verify or repair baseline frontend and Rust CI checks.
- Record the exact commands, outputs, and platform/toolchain limitations.
- Do not implement SQLite, imports, scanning, folder watching, metadata extraction, Android SAF, or advanced UI polish in Phase 0.
- Do not merge the PR or modify `main`.

Stop after Phase 0 and report the evidence. Ask before beginning Phase 1.

## Hard completion rule
Never claim “done”, “working”, “verified”, “green”, or “production-ready” without direct evidence. Use `docs/ACCEPTANCE_GATES.md`. Update `docs/CLAUDE_HANDOFF.md` after the task. If any applicable gate is unmet, report PARTIAL or BLOCKED.
