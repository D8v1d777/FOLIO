# Folio — Engineering and Design Acceptance Gates

These gates are mandatory. A task does not pass because the interface looks plausible or Claude Code says it is complete.

## Gate 0 — Repository and scope integrity

- [ ] Correct repository and intended branch verified.
- [ ] Git status and recent history inspected before editing.
- [ ] Existing user changes preserved.
- [ ] Current roadmap phase and approved task identified.
- [ ] No unrelated files, dependencies, or architecture changed.
- [ ] Plan and acceptance criteria stated before implementation.
- [ ] No unapproved merge, push, force-push, reset, or destructive operation.

**Fail condition:** unreviewed user changes overwritten, task scope expanded without approval, or wrong branch modified.

## Gate 1 — Product truth and data safety

- [ ] Every displayed book record comes from actual catalogue data or is visibly labelled development fixture.
- [ ] No fake progress, fake import success, fake counts, fake analytics, or invented metadata in production.
- [ ] Import indexes files in place by default.
- [ ] Remove-from-library never deletes the original source.
- [ ] Source files are never moved, copied, renamed, overwritten, or deleted without explicit user intent and confirmation.
- [ ] Scanning is restricted to user-selected roots.
- [ ] Android uses SAF/document-provider URIs and handles permission revocation.
- [ ] No user file content or paths are sent to external services.
- [ ] External data and documents are treated as untrusted input.

**Fail condition:** any silent source-file mutation, broad disk scan, or untruthful product state.

## Gate 2 — Visual fidelity

Evaluate against `docs/VISUAL_DESIGN_DIRECTION.md` and `docs/UX_SPEC.md`.

- [ ] Spotify influence appears in information architecture and library usability, not copied branding/layout.
- [ ] Pinterest influence appears in cover-first discovery and collection curation, not a copied masonry clone.
- [ ] Book covers are the visual focus.
- [ ] Warm paper/ink palette and restrained botanical accent are used consistently.
- [ ] Kawaii/chibi details are subtle and limited to appropriate moments.
- [ ] Typography, spacing, alignment, and hierarchy are coherent.
- [ ] Folio mark is original and legible at small sizes.
- [ ] Lucide interface icons are consistent; no emoji-as-icons.
- [ ] Hover, focus, pressed, selected, disabled, loading, empty, and error states are considered.
- [ ] No generic dashboard, fake recommendations, decorative hero, gratuitous gradients, glassmorphism, or visual filler.
- [ ] Desktop and mobile layouts are both inspected at practical viewport sizes.
- [ ] Reduced-motion and keyboard/touch accessibility are respected.

**Fail condition:** attractive screenshot but missing real interaction states, visual direction drift, inaccessible core controls, or unlicensed art.

## Gate 3 — Functional integrity

For each visible control, record its behaviour.

- [ ] Button/link/menu has a real implemented action, a truthful disabled state, or is removed.
- [ ] Search, sort, filters, grid/list toggle, favourite, details, collection, and import controls do not pretend to work.
- [ ] Error and empty states explain what happened and the next safe action.
- [ ] Loading and progress reflect backend state.
- [ ] UI remains responsive during file and metadata work.
- [ ] Keyboard and touch interaction work where applicable.
- [ ] No console errors or unhandled promise failures in tested flows.

**Fail condition:** dead controls, fake persistence, or unhandled failure paths.

## Gate 4 — Performance and dependency discipline

- [ ] No heavyweight UI framework added without a written, evidence-based need.
- [ ] No unbounded image/metadata cache or eager rendering of arbitrarily large libraries.
- [ ] Search is debounced and data queries are bounded/paginated where needed.
- [ ] Image dimensions are reserved to prevent layout shift.
- [ ] Cover decoding and metadata extraction do not block UI rendering.
- [ ] No continuous animation, expensive blur, or persistent polling.
- [ ] New dependencies have a documented reason and maintenance/size cost.
- [ ] Performance claims include actual measurements, target device, build mode, and method.

**Fail condition:** unsupported “fast/lightweight” claims or obvious unbounded resource use.

## Gate 5 — Code and platform correctness

- [ ] Svelte/TypeScript checks pass.
- [ ] Frontend production build passes.
- [ ] Rust formatting and checks pass.
- [ ] Relevant unit/integration tests pass.
- [ ] Tauri permissions/capabilities are least-privilege.
- [ ] Platform-specific code is isolated behind a service boundary.
- [ ] Android SAF and Windows file access are validated on target platform or explicitly marked unverified.
- [ ] Migrations are versioned and tested before persistent schema changes.
- [ ] Error handling covers missing files, revoked permissions, corrupt documents, duplicates, and provider failures as applicable.

**Fail condition:** checks not run, failures hidden, or unverified platform behaviour reported as working.

## Gate 6 — External research and asset rights

- [ ] Any claimed web reference has an exact source URL and was actually inspected.
- [ ] Search thumbnails are not treated as source evidence.
- [ ] External assets have verified creator, canonical source, licence, redistribution rights, and attribution requirements.
- [ ] Asset register is complete for every external asset.
- [ ] No competitor logo, proprietary artwork, unlicensed screenshot, or hotlinked image is shipped.
- [ ] If browsing was unavailable, that is stated and no fake research is recorded.

**Fail condition:** uncertain licence, fabricated source, or unverified image provenance.

## Gate 7 — Handoff and completion

- [ ] Full diff reviewed.
- [ ] TODOs/placeholders/stubs are disclosed.
- [ ] Roadmap checkboxes changed only when their exit criteria are met.
- [ ] `docs/CLAUDE_HANDOFF.md` updated with task, evidence, blockers, and next safe action.
- [ ] Exact commands and actual results recorded.
- [ ] Branch and commit SHA recorded from Git.
- [ ] Final status is DONE only if every applicable gate passes; otherwise PARTIAL or BLOCKED.

## Required verification report

| Check | Command / method | Result | Evidence |
|---|---|---|---|
| Type check | Exact command | PASS / FAIL / NOT RUN | Output summary |
| Frontend build | Exact command | PASS / FAIL / NOT RUN | Output summary |
| Rust format/check | Exact command | PASS / FAIL / NOT RUN | Output summary |
| Tests | Exact command | PASS / FAIL / NOT RUN | Counts/output |
| Platform test | Device/OS and steps | PASS / FAIL / NOT RUN | Observed result |
| Visual review | Viewports/screens | PASS / FAIL / NOT RUN | Screenshots/path if actually created |
| Diff review | Git command | PASS / FAIL / NOT RUN | Files reviewed |


## Gate 8 — Architecture and platform boundaries
- [ ] Rust is the sole owner of domain rules, persistence, import orchestration, and metadata processing.
- [ ] Frontend uses typed services/DTOs and cannot issue SQL or arbitrary filesystem operations.
- [ ] Android SAF is implemented by a Kotlin Tauri mobile plugin; content URIs remain opaque.
- [ ] Windows and Android implementations satisfy the same documented document-source contract.
- [ ] No microservices, permanent daemon, polling loop, or unnecessary process is introduced.
- [ ] SQLite crate/configuration is proven on Windows and Android before product work depends on it.
- [ ] Platform-specific APIs have official-source evidence and a minimal proof test.

**Fail condition:** platform paths are guessed, Android content URIs are treated as filesystem paths, or architecture boundaries are bypassed.

## Gate 9 — Reliability and resource bounds
- [ ] Every import/parser/cache operation has explicit size, concurrency, and memory bounds.
- [ ] Cancellation and cleanup are tested on success, failure, and cancellation paths.
- [ ] Corrupt, malformed, oversized, and adversarial PDF/EPUB inputs fail safely per file.
- [ ] ZIP/EPUB extraction prevents path traversal and decompression/resource exhaustion.
- [ ] Database migrations are transactional and tested from supported prior versions.
- [ ] Database writes are serialised; no synchronous database/parser/file work blocks the UI thread.
- [ ] Cache is bounded and regenerable; source files are never used as cache storage.
- [ ] Startup, idle memory, import peak memory, and large-library behaviour are measured on target hardware before performance claims.
- [ ] No background work continues after app close unless explicitly approved as a product requirement.

**Fail condition:** unbounded work, unhandled cancellation/cleanup, data corruption, UI-thread blocking, or unsupported performance claims.

## Gate 10 — Planning and change control
- [ ] Plan names the user outcome, in-scope/out-of-scope work, impacted modules, dependencies/API versions, data flow, and failure states.
- [ ] Plan lists exact files/modules expected to change and identifies risky migrations or platform changes.
- [ ] Acceptance criteria are observable and testable; tests are mapped to each criterion.
- [ ] Work is split into small vertical slices with explicit stop conditions.
- [ ] New dependencies have a written necessity and platform-support check.
- [ ] Architecture or data-model changes include an ADR/decision-log update before implementation.
- [ ] No speculative future-proofing, unrelated refactor, or silent scope expansion.

**Fail condition:** coding begins without a reviewable plan, or implementation diverges from the approved plan without reconciliation.
