# Folio — Delivery Roadmap

Move quickly through small, complete vertical slices. A phase is not complete because code exists; its exit criteria must pass and evidence must be recorded in `docs/CLAUDE_HANDOFF.md`.

## Phase 0 — Establish a trustworthy build
- [ ] Inspect the actual scaffold, scripts, dependencies, lockfiles, Tauri configuration, Android project generation, and CI.
- [ ] Verify clean Windows desktop development build and production build.
- [ ] Verify Android toolchain configuration and build a minimal debug APK.
- [ ] Run frontend type-check/lint/build and Rust format/check/test commands.
- [ ] Add CI for checks that can run reliably on hosted runners; document device-only checks.
- [ ] Record exact Node, Rust, Tauri CLI, Android SDK/NDK, JDK, Gradle, and target versions.
Exit: clean Windows build and Android debug build, baseline CI green, no unexplained scaffold failures. No product features.

## Phase 0.5 — Architecture proof (mandatory before product implementation)
- [ ] Verify Tauri mobile plugin bridge with a minimal Kotlin command.
- [ ] Verify Android SAF pick + persist grant + reopen after process restart + open with external reader on a physical device.
- [ ] Verify Windows native picker and safe open-with-system-reader.
- [ ] Verify bundled SQLite crate builds and migrates on Windows and Android.
- [ ] Verify the document-source abstraction works without converting Android URIs to paths.
- [ ] Record measured build size, cold start, idle memory, and one import memory baseline on target devices.
Exit: all critical architecture choices are proven or explicitly revised in an approved ADR. No full feature implementation.

## Phase 1 — Foundation and real manual library
Deliver in reviewable vertical slices:
1. **1A — Domain and persistence:** domain types, repository interface, SQLite migrations, migration tests, typed DTOs/errors.
2. **1B — Real library UI:** design tokens, app shell, responsive navigation, empty/loading/error states, paginated book grid backed by the real repository, original app icon.
3. **1C — Windows manual import:** native multi-file picker, in-place indexing, metadata/cover pipeline, cancellation, truthful outcomes, open original, safe catalogue removal.
4. **1D — Android manual import:** Kotlin SAF adapter, persisted grants, bounded document reads, metadata/cover extraction, restart recovery, open original with external reader.
5. **1E — Core library interactions:** search, sort, favourites, details, format filters, accessibility and keyboard/touch behaviour.
Exit: on Windows and Android, import PDF and EPUB, restart, see retained records, search/sort/favourite/open, and remove catalogue entries without changing source files. Demonstrate 100 books. Every visible control is real or truthfully disabled.

## Phase 2 — Desktop selected-folder discovery
- [ ] User-selected root management and recursive scan.
- [ ] Symlink/reparse-point policy and cycle prevention.
- [ ] Debounced watcher active only while Folio is open.
- [ ] Reconciliation, duplicate detection, missing-file and relink states.
- [ ] Progress, cancellation, manual rescan, watcher recovery after app restart.
Exit: selected-root scan and watcher correctly reconcile added, renamed, moved, removed, and inaccessible files without escaping selected roots or mutating source files.

## Phase 3 — Organisation
- [ ] Collections and tags with transactional updates.
- [ ] Collection create/rename/delete and book assignment/removal.
- [ ] Collection mosaics use only actual local book covers.
Exit: organisation persists across restart; deleting a collection never deletes books or source files.

## Phase 4 — UX and accessibility polish
- [ ] Cover replacement and cache invalidation.
- [ ] Light/dark themes.
- [ ] Accessibility, keyboard, touch target, reduced-motion, screen-reader, and contrast pass.
- [ ] Empty-state illustrations and final visual consistency review.
Exit: complete documented screen/state matrix passes on desktop and Android.

## Phase 5 — Reliability and release
- [ ] Profile on low-memory Android and 8 GB Windows laptop.
- [ ] Test 2,000+ records, large/corrupt files, provider failures, storage exhaustion, and migrations.
- [ ] Backup/export and restore only after a user-data format is specified.
- [ ] Packaging, signing, update strategy, reproducible release workflow.
Exit: measured performance with methodology, no known data-loss defects, reproducible signed release artifacts, and completed release checklist.

## Non-negotiable execution rules
- One phase and one vertical slice per task.
- Before each slice, inspect and produce a short plan with exact files, dependencies, risks, tests, and exit criteria.
- Implement the smallest end-to-end path; avoid broad speculative scaffolding.
- Run checks after each layer, then the full affected suite after integration.
- No phase checkbox is checked until its exit criteria pass.
- Do not merge until all required checks are green and the user explicitly approves.
- Never claim a build/test passed without evidence.
- Never mutate source books without explicit user action.
- Update the handoff after every task.
