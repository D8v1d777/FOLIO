# Folio — Accepted Decisions and Conflict Resolution

This log is the single record of approved product and architecture decisions. Update it when an authorised decision changes scope, platform behaviour, persistence, privacy, or data ownership.

## Product identity
- Name: Folio.
- Purpose: local-first personal digital bookshelf for PDF and EPUB.
- Platforms: Windows desktop and Android first; Linux secondary.
- Primary outcome: import, discover, organise, search, and open books already on the device.

## Accepted architecture
- Tauri 2 shell; Svelte 5 + TypeScript UI; Vite tooling; Rust application/domain core.
- Modular monolith. No microservices, web backend, multiple app processes, or permanent daemon.
- Rust owns domain rules, import orchestration, metadata processing, repository, SQLite, and cache policy.
- SQLite is accessed only by Rust through a repository boundary. The frontend must not execute SQL directly.
- Selected database implementation: rusqlite with bundled SQLite, subject to the mandatory Windows + Android build proof in Phase 0.5. If it fails, retain the Rust-only repository boundary and record an approved alternative.
- Windows file access is implemented in a Rust desktop adapter.
- Android SAF is implemented in a small Kotlin Tauri mobile plugin. URIs remain opaque; no path conversion.
- Shared Rust `DocumentSource` abstraction hides platform-specific source details.
- Tauri IPC exposes narrow typed use cases and DTOs, not generic filesystem or database access.
- Bounded foreground workers; no polling, always-on service, or background processing after app close.
- See `docs/ARCHITECTURE.md` for the normative component and failure-handling design.

## Data ownership and privacy
- Import indexes the original file in place. Temporary bounded cache/staging files may be used only when required by a parser and must be cleaned on all exit paths.
- Removing a book removes only its catalogue record and derived cache entry; it never deletes the source.
- Desktop scanning is limited to explicitly selected roots.
- Android uses SAF/document-provider URIs and persisted grants where available.
- No account, mandatory sync, telemetry, ads, AI feature, or remote book-content processing in MVP.

## Product boundaries
- No built-in reader in MVP; open the original using the platform's available reader.
- Manual multi-file import is MVP. Desktop selected-folder scanning and watching are a later phase.
- Collections and tags are post-MVP organisation work.
- Real imported covers are production artwork; fixtures are labelled development-only.

## Visual direction
- Spotify-inspired library clarity + Pinterest-inspired cover-led discovery + restrained kawaii/chibi stationery details + mature editorial design.
- These are interaction/visual influences, not permission to clone competitor layouts or branding.
- Warm paper neutrals, botanical/sage green accent, readable typography, gentle corners, subtle depth.
- Kawaii details are sparse; covers remain the primary visual content.
- Original open-book/vinyl Folio mark; Lucide icons.
- Preserve portrait cover aspect ratio within square sleeves; never crop important cover text to force a square.

## Delivery phases
- Phase 0: reliable Windows and Android starter builds + baseline CI.
- Phase 0.5: mandatory architecture proof spikes on Windows and physical Android device.
- Phase 1: domain, database, real library UI, Windows import, Android SAF import, core library interactions.
- Phase 2: desktop selected-folder scanning and watcher.
- Phase 3: collections and tags.
- Phase 4: accessibility and visual polish.
- Phase 5: profiling, scale/reliability, backup/export, packaging/signing.

## Conflict resolution
- Latest explicit user instruction controls the current task.
- This log and root `CLAUDE.md` supersede stale roadmap notes.
- Do not resolve a material technical or product contradiction by guessing.
- If a protected decision must change, state impact and request approval before implementation.
