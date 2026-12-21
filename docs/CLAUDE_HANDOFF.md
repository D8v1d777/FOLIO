# Folio — Claude Code Handoff

> Update this file after every implementation/research task. Do not claim work that was not performed.

## Current repository snapshot
- Repository: `D8v1d777/FOLIO`
- Branch: `chore/folio-foundation`
- Head observed immediately before this handoff update: `3a11012c32d8bfcf672e759aec09e14f3c7737e4`
- Pull request: #1, draft/open, not merged.
- Base branch: `main`; its observed base SHA is `da77c14cae9ae636fc28769ee2079c120e5b31fa`.
- The handoff update itself creates a subsequent commit; re-read the live branch head before relying on this snapshot.
- Starter status: scaffold only. It is not a feature-complete application.
- Import, SQLite catalogue/migrations, scanning, metadata extraction, desktop watcher, and Android SAF must not be assumed implemented.
- Build/CI status must be checked live. This documentation-only task did not run application builds or CI.

## Most recent documentation governance task
- Status: DONE for repository documentation writes and remote file-existence verification; NOT a code/build verification.
- Objective: strengthen Claude Code adherence, anti-hallucination, design fidelity, agent research, licensing, and phase control.
- Added:
  - `CLAUDE.md` — permanent project constitution and required workflow.
  - `docs/DECISION_LOG.md` — accepted product/architecture decisions and phase boundaries.
  - `docs/ACCEPTANCE_GATES.md` — mandatory engineering, design, data-safety, research, and completion gates.
  - `docs/RESEARCH_AND_ASSET_WORKFLOW.md` — bounded subagent workflows, source verification, licensing, and asset provenance.
  - `docs/CLAUDE_HANDOFF.md` — persistent session/task handoff.
- Updated:
  - `README.md` — links to governance and design documentation.
  - `docs/CLAUDE_CODE_PROMPT.md` — delegates permanent rules to root instructions and constrains first task to Phase 0.
  - `docs/ROADMAP.md` — resolves Phase 0 conflict by moving SQLite and UI implementation into Phase 1.
- Remote verification: all eight listed paths were fetched successfully from `chore/folio-foundation`.
- No application source code was changed in this task.

## Verification evidence
| Command / method | Result | Evidence / notes |
|---|---|---|
| GitHub fetch of eight updated/created paths | PASS | All returned file content and blob SHAs |
| Fetch PR #1 | PASS | Open, draft, not merged; head observed before this handoff update: `3a11012c32d8bfcf672e759aec09e14f3c7737e4` |
| Frontend typecheck/build | NOT RUN | Documentation-only task |
| Rust format/check | NOT RUN | Documentation-only task |
| Unit/integration tests | NOT RUN | Documentation-only task |
| CI workflow | NOT RUN | No workflow execution initiated |

## Open issues and blockers
- The documentation has been tightened, but Claude Code compliance is not proven until the instructions are used and its work is reviewed against the gates.
- Existing product/architecture scaffold has not been compiled or tested by this documentation task.
- CI state must be checked live before claiming green.
- No external visual research or image assets were fetched in this task; therefore no research log or asset register entries were fabricated.

## Next safe action
1. Pull the latest `chore/folio-foundation` branch and inspect the full diff.
2. Have Claude Code read root `CLAUDE.md` and the mandatory documents.
3. Ask it to perform only Phase 0 foundation verification.
4. Require the plan before edits, then exact command evidence and an updated handoff.
5. Do not begin Phase 1 or merge PR #1 until the Phase 0 evidence is reviewed and the user explicitly approves.


## 2026-12-21 — Planning, architecture, and language audit

- Status: documentation updates committed; application code and platform compatibility remain UNVERIFIED.
- Audit findings corrected:
  - Previous architecture listed a technology stack but did not define strict frontend/IPC/domain/persistence/platform boundaries.
  - Android SAF was named without specifying the native Kotlin plugin bridge, opaque URI contract, persisted grant lifecycle, or restart/provider tests.
  - SQLite ownership was ambiguous; frontend SQL access could bypass domain rules.
  - Phase 1 combined too many unrelated capabilities; Android and Windows architecture risks were not proven before feature implementation.
  - Product brief and roadmap disagreed about whether desktop folder scanning was MVP; this is now post-MVP Phase 2.
  - UX copy contained “Kiwi” instead of “kawaii” and described square cover cropping inconsistently.
- Updated architecture: Tauri 2 modular monolith; Svelte/TypeScript presentation; Rust-owned domain, import and SQLite repository; Windows Rust adapter; Kotlin Tauri mobile plugin for Android SAF; typed IPC; bounded foreground workers and cache; explicit parser, cancellation, migration, and recovery requirements.
- Database choice: rusqlite + bundled SQLite selected behind a Rust repository, but Windows and Android build proof is mandatory before relying on it. If Android cross-compilation fails, keep the Rust-only repository boundary and record a reviewed alternative.
- Roadmap now has Phase 0 build/CI, Phase 0.5 mandatory architecture proof, then small Phase 1 vertical slices. Desktop scanning/watchers and collections/tags are explicitly later work.
- Added architecture, reliability/resource-bound, and planning/change-control acceptance gates. Root Claude instructions now require a real plan with module map, API evidence, data flow, error states, tests, and bounded slices.
- Language corrections: corrected “Kiwi/Chibi” to “kawaii/chibi”; clarified cover aspect-ratio behaviour; clarified MVP/post-MVP boundaries.
- Official technical references checked:
  - Tauri mobile plugins: https://v2.tauri.app/develop/plugins/develop-mobile/
  - Tauri architecture: https://v2.tauri.app/concept/architecture/
  - Tauri SQL plugin platform support: https://v2.tauri.app/plugin/sql/
  - Tauri capabilities: https://v2.tauri.app/security/capabilities/
  - Android document selection: https://developer.android.com/training/data-storage/use-cases
  - Android document URI contract: https://developer.android.com/reference/android/provider/DocumentsContract
  - rusqlite bundled SQLite guidance: https://github.com/rusqlite/rusqlite
- Repository branch head verified from GitHub API: `015c7d3a565c8b126ace8e92ae6c02219a2e96fc`.
- PR #1 remains open and draft, not merged; base is `main` at `da77c14cae9ae636fc28769ee2079c120e5b31fa`.
- Workflow runs for this head: none returned. No frontend build, Rust checks, Android build, Windows build, or device test was run in this documentation task.
- Next safe action: have Claude Code re-read the updated docs, inspect the real scaffold, and perform Phase 0 only. After that, separately approve Phase 0.5 architecture proof. Do not begin feature implementation or merge until proof and CI are reviewed.
