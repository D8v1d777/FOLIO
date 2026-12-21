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
