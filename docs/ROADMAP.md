# Folio — Roadmap

Work one phase at a time. A checkbox is not complete until its exit criteria have been exercised and evidence recorded in `docs/CLAUDE_HANDOFF.md`.

## Phase 0 — Foundation verification
- [ ] Verify Tauri 2 + Svelte 5 starter on Windows.
- [ ] Correct minimum build/configuration issues only.
- [ ] Add reliable frontend type-check/build CI.
- [ ] Add Rust format/check CI where supported.
- [ ] Record platform prerequisites and known limitations.
Exit: clean Windows desktop development build; relevant CI checks pass. No database or product feature implementation in this phase.

## Phase 1 — Visual foundation and manual library
- [ ] Establish design tokens, app shell, responsive navigation, and Folio app icon.
- [ ] Build cover-first book grid, reusable book cards, details, and honest empty/loading/error states.
- [ ] Add SQLite and versioned migrations.
- [ ] PDF/EPUB native multi-file picker and safe in-place indexing.
- [ ] Extract title, author, and embedded cover; provide clearly-marked fallback covers.
- [ ] Search, sort, favourites, details, and open original with system reader.
- [ ] Remove catalogue entry without deleting source.
Exit: import 100 books, restart, search, open, favourite, and safely remove catalogue entries. UI actions are backed by real local data.

## Phase 2 — Desktop discovery
- [ ] Selected-folder management and recursive scan.
- [ ] Debounced folder watcher, active only while app runs.
- [ ] Duplicate detection and reconciliation.
- [ ] Missing-file/relink states.
- [ ] Progress and cancellation.
Exit: supported files added to selected folders appear while app runs; missing files and rescans behave correctly.

## Phase 3 — Android
- [ ] SAF multi-file picker.
- [ ] Persisted URI permission handling.
- [ ] Provider edge-case tests and permission revocation handling.
- [ ] Share-to-Folio import only if reliable and permission-safe.
Exit: import from Downloads and a third-party document provider, then reopen after restart.

## Phase 4 — Organisation and polish
- [ ] Collections and tags.
- [ ] Cover replacement.
- [ ] Light/dark themes and restrained empty-state illustrations.
- [ ] Accessibility, keyboard, touch-target, and reduced-motion pass.
Exit: coherent and accessible phone and desktop UX.

## Phase 5 — Hardening and release
- [ ] Profile on low-memory Android and 8 GB Windows laptop.
- [ ] Test 2,000+ records, corrupt files, and migrations.
- [ ] Backup/export and restore.
- [ ] Packaging, signing, reproducible release workflow.
Exit: measured performance with methodology, no known data-loss defects, and reproducible release build.

## Non-negotiable working rules
- Plan before implementation; one phase per task.
- Do not merge until checks are green and the user explicitly approves.
- Never claim a build/test passed without evidence.
- Never move, copy, rename, overwrite, or delete source books without explicit user action.
- Update the handoff after every task.
