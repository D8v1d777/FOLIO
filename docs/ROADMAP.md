# Folio — Roadmap

## Phase 0 — Foundation
- [ ] Verify Tauri 2 + Svelte 5 starter on Windows.
- [ ] Verify Android build toolchain.
- [ ] Add formatting, lint, type-check, and Rust checks.
- [ ] Establish app shell and design tokens.
- [ ] Add SQLite and migration framework.
Exit: clean desktop dev build, CI passes, database initialises.

## Phase 1 — Manual library
- [ ] PDF/EPUB native file picker.
- [ ] SQLite records and migrations.
- [ ] Responsive cover grid and fallback covers.
- [ ] Search, sort, favourites, details.
- [ ] Open original with system reader.
- [ ] Remove catalogue entry without deleting source.
Exit: import 100 books, restart, search, open, safely remove.

## Phase 2 — Desktop discovery
- [ ] Selected-folder management and recursive scan.
- [ ] Debounced folder watcher.
- [ ] Duplicate detection and reconciliation.
- [ ] Missing-file/relink states.
- [ ] Progress and cancellation.
Exit: new supported files appear from selected folders while app runs.

## Phase 3 — Android
- [ ] SAF multi-file picker.
- [ ] Persisted URI permission handling.
- [ ] Provider edge-case tests and permission revocation handling.
- [ ] Share-to-Folio import if reliable.
Exit: import from Downloads and a third-party document provider, then reopen after restart.

## Phase 4 — Organisation and polish
- [ ] Collections, tags, cover replacement.
- [ ] Light/dark themes and empty states.
- [ ] Accessibility and reduced-motion pass.
Exit: coherent phone and desktop UX.

## Phase 5 — Hardening
- [ ] Profile on low-memory Android and 8 GB Windows laptop.
- [ ] Test 2,000+ records, corrupt files, and migrations.
- [ ] Backup/export and restore.
- [ ] Packaging, signing, release workflow.
Exit: measured performance, no known data-loss defects, reproducible release build.

## Working rules
Plan before implementation. Keep scope to the current phase. Do not merge until checks are green. Never claim a build passed without evidence. Never move/delete source books without explicit user action.