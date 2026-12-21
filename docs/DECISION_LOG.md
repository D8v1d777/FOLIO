# Folio — Accepted Decisions and Conflict Resolution

This file records accepted project decisions. New decisions require explicit user approval when they change product scope, architecture, privacy, data ownership, or platform permissions.

## Product identity
- Name: Folio.
- Purpose: local-first visual bookshelf for personal PDF and EPUB files.
- Platforms: Windows desktop and Android first; Linux secondary.
- Primary user outcome: discover, search, organise, and open books already on the device.

## Technical baseline
- Tauri 2 + Rust + Svelte 5 + TypeScript + Vite.
- SQLite for the local catalogue, introduced in Phase 1.
- PDF and EPUB are the first supported formats.
- Do not replace the stack without demonstrating a concrete blocker and obtaining approval.

## Data ownership and privacy
- Import means indexing a source file in place by default.
- Removing a book from Folio removes only the catalogue record.
- Never mutate source files by default.
- Desktop discovery is limited to folders the user explicitly selects.
- Android uses SAF/document-provider APIs and opaque URIs.
- No account, mandatory sync, telemetry, ads, AI feature, or remote book-content processing in MVP.

## Product boundaries
- No built-in reader in MVP; open the original with the system's available reader.
- Collections and tags are planned organisation features, not permission to invent fake production content.
- Real imported book covers are the production library artwork.
- Development fixtures must be clearly identified and never presented as user data.

## Visual direction
- Spotify-inspired library clarity, Pinterest-inspired visual discovery, restrained kawaii/chibi details, and mature editorial finish.
- Never copy competitor branding or screens.
- Covers dominate; UI chrome supports browsing.
- Botanical/sage green is the primary accent over warm paper neutrals.
- Kawaii details are sparse micro-details, not a childish theme.
- Original Folio mark: open book with subtle vinyl-record/page silhouette.
- Lucide icons are the default interface icon family.

## Phase boundaries
- Phase 0: foundation verification only. Get the existing starter compiling and baseline CI reliable. No SQLite, import, scanning, watcher, metadata pipeline, Android SAF, or advanced UI polish.
- Phase 1: visual foundation and manual library. Introduce SQLite migrations and real PDF/EPUB multi-file import, cover extraction/fallback, search, sort, favourites, details, and open-with-system-reader.
- Phase 2: desktop selected-folder discovery, watcher, reconciliation, missing-file/relink, progress/cancellation.
- Phase 3: Android SAF import and permission persistence/revocation handling.
- Phase 4: collections/tags and remaining UX/accessibility/theme polish.
- Phase 5: profiling, scale/reliability, backup/export, packaging/signing.

## Conflict resolution
- This file and `CLAUDE.md` supersede stale or contradictory older phase notes.
- The initial `docs/CLAUDE_CODE_PROMPT.md` Phase 0 instruction is still valid: foundation verification only.
- If new user instructions conflict with permanent decisions, obey the latest user instruction only after identifying whether it changes a protected decision. Ask before changing architecture, privacy, or data-safety rules.
- Update this log when the user explicitly approves a material change.
