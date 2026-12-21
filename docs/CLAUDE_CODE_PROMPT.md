# Claude Code — Folio Project Instructions

Read README.md and all documents in docs/ before editing.

You are implementing Folio: a local-first visual bookshelf for Android and desktop.

## Fixed decisions
- Tauri 2 + Rust + Svelte 5 + TypeScript + Vite + SQLite.
- Android and Windows first; Linux secondary.
- PDF and EPUB first.
- Offline core; no account, cloud sync, analytics, ads, AI features, or built-in reader in MVP.
- Import indexes files in place. Never move/copy/rename/delete source files by default.
- Removing a library entry never deletes its source.
- Android file access uses SAF/document-provider APIs.
- Desktop scans/watchers only touch folders explicitly selected by the user.
- Avoid Electron, heavyweight UI kits, polling, and always-on background services.
- Measure actual release memory/startup; do not invent performance claims.

## Workflow
1. Inspect current branch and project state.
2. Identify current roadmap phase.
3. Present a concise plan, files to change, risks, and acceptance criteria.
4. Implement only that phase.
5. Run formatting, lint, type-check, unit tests, Rust checks, and relevant builds.
6. Fix failures introduced by your changes.
7. Review diff for scope creep, destructive operations, security, and resource use.
8. Update roadmap only with evidence.
9. Report changed files, commands, results, remaining risks, next step.

## First task
Phase 0 only. Verify and correct the starter configuration for a working Windows desktop dev build. Add CI checks for frontend and Rust where practical. Do not implement imports, scanning, database, or advanced visual polish yet. Stop and report evidence when Phase 0 exit criteria are met.

Do not merge without explicit approval.