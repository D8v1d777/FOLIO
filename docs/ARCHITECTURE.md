# Folio — Technical Architecture

## 1. Architecture decision

Use a **single Tauri 2 application with a shared Svelte 5 + TypeScript UI, a Rust-owned application core, and thin native platform adapters**.

This is a modular monolith, not a microservice system. It keeps the app small, offline-first, testable, and free of unnecessary processes while allowing Android and Windows to use their correct file APIs.

### Fixed layer boundaries

```text
Svelte UI
  -> typed frontend services / DTOs
    -> Tauri IPC commands (narrow, validated API)
      -> Rust application services
        -> domain models + import orchestration
        -> repository interface
          -> SQLite repository (Rust only)
        -> document-source interface
          -> Windows desktop adapter (Rust)
          -> Android SAF adapter (Kotlin Tauri mobile plugin)
        -> metadata / cover workers
        -> bounded local thumbnail cache
```

- **Frontend:** presentation, navigation, user interaction, view state. No direct filesystem access, SQL, path construction, or platform permission logic.
- **Tauri IPC:** explicit typed commands and serialisable DTOs. No generic command router, arbitrary shell execution, or broad filesystem API exposed to the WebView.
- **Rust core:** domain rules, validation, import orchestration, metadata extraction, deduplication, catalogue operations, cache policy, and platform-independent logic.
- **Platform adapters:** only platform-specific picker, file/document access, permission persistence, and open-with-system-reader behaviour.
- **Persistence:** SQLite and migrations are owned by Rust. The frontend never receives a database connection.

Do not split this into microservices, multiple processes, a web backend, or a permanent background daemon.

## 2. Platform strategy

### Windows desktop

- Use native file/folder pickers and Rust filesystem APIs.
- Canonicalise selected paths and keep all scanning constrained to explicitly selected roots.
- Treat paths as platform-specific source identifiers, not portable book IDs.
- Use a desktop file-event watcher only in the later discovery phase. It runs only while Folio is open and watches only roots the user selected.
- Opening a book delegates to the OS default application. Never construct shell command strings from user-controlled paths.

### Android

- Implement a small **Tauri mobile plugin with Kotlin** for Storage Access Framework integration. Tauri's mobile plugin model explicitly supports Kotlin native implementations and a Rust-facing shared interface; do not try to emulate SAF with ordinary Rust paths. See the official [mobile plugin guide](https://v2.tauri.app/develop/plugins/develop-mobile/).
- Use `ACTION_OPEN_DOCUMENT` for PDF/EPUB selection, request only read access, and persist URI grants only when the returned flags permit it. Handle grant failure, provider removal, revoked access, renamed documents, and unavailable providers.
- Treat `content://` URIs as opaque identifiers. Never convert them into guessed filesystem paths or request broad all-files access for normal import.
- The Kotlin adapter owns ContentResolver operations and exposes a narrow contract to Rust: select documents, inspect document metadata, read document bytes through a bounded stream/staging contract, persist/release grants, and open the original through an Android intent with the required URI permission.
- Before implementing the full bridge, prove the smallest end-to-end vertical slice on a physical Android device: pick one PDF and one EPUB, read metadata/bytes, persist permission, restart the app, read again, and open externally. Test at least one third-party document provider. If the bridge cannot meet these requirements, stop and revise the adapter design rather than introducing path hacks.
- Do not add Android folder traversal or background scanning to the first Android import slice.

### Shared document contract

Define a platform-neutral Rust `DocumentSource` abstraction. It must expose a stable opaque source key, display name, MIME/format hint, optional size/modified metadata, permission/access status, and a bounded read operation. The Windows implementation reads a canonical path; Android delegates to the Kotlin SAF plugin. Domain and import code must not branch on raw paths or URI strings except inside adapters.

A source reference is not a guarantee that the file remains available. Every read/open operation must handle missing, moved, revoked, offline, and provider-error states.

## 3. Database and persistence

- Use SQLite in the app's private application-data directory.
- **Selected design:** Rust owns SQLite through `rusqlite` with the bundled SQLite build, behind a repository interface. Do not use the Tauri SQL plugin to expose SQL directly to the frontend; that would bypass the intended domain/service boundary.
- Keep the database implementation replaceable behind repository traits. Do not leak rusqlite types into commands, DTOs, or UI.
- Use ordered, versioned, transactional migrations from the first schema. Store schema version and reject unsupported future versions safely.
- Enable foreign keys, a bounded busy timeout, and WAL only after verifying filesystem/platform behaviour. Use prepared/parameterised statements and explicit transactions.
- Keep writes serialised. Run synchronous SQLite and parser work on a bounded blocking worker path; never hold a database lock across an `await`.
- Do not introduce a connection pool, ORM, sync engine, or database abstraction framework without measured need.
- Prove the selected `rusqlite` + bundled SQLite configuration builds for Windows and Android before feature work depends on it. If Android cross-compilation fails, evaluate alternatives while keeping the Rust-only repository boundary; do not silently move SQL into the UI.

## 4. Domain and data model

Keep internal domain models separate from database rows and frontend DTOs.

Minimum entities:
- `Book`: stable internal ID, opaque source key, display name, optional extracted title/authors, format, optional size/modified time, import time, availability, favourite flag, optional cover key, optional last-opened time.
- `Collection` and join table: add only in the organisation phase.
- `WatchedRoot`: desktop-only selected root, enabled state, last reconciliation time; add only in the desktop discovery phase.

Rules:
- A source key identifies a location/provider reference; it is not a content identity.
- Deduplicate repeated imports of the same source key. Do not hash every large book by default.
- Content hashing, if later justified, must be optional, cancellable, and measured.
- Store timestamps in UTC ISO-8601 or integer epoch consistently; choose one representation in the first migration and document it.
- Use foreign keys and explicit delete semantics. Removing a catalogue record must never invoke source deletion.
- Keep source locations private; never transmit catalogue data or file paths externally.

## 5. Import and metadata pipeline

Import is an explicit, cancellable foreground operation. No startup-wide scan and no always-on worker.

1. User chooses one or more documents.
2. Adapter returns validated document references and available metadata.
3. Validate supported format using extension **and** MIME/content signature where feasible; never trust filename alone.
4. Check access and detect an already-catalogued source key.
5. Create/update the catalogue record transactionally.
6. Extract metadata and cover using bounded workers; failure to extract metadata must not prevent indexing the book.
7. Store generated thumbnails/fallback covers in the app cache, not beside the source document.
8. Return truthful per-file outcomes: imported, already present, unsupported, inaccessible, failed, cancelled.
9. Clean temporary files on success, failure, cancellation, and next-start recovery.

Metadata parsers must treat files as untrusted input. Bound archive entry count, decompressed size, image dimensions, metadata string lengths, and processing time. EPUB is a ZIP container; reject path traversal entries and decompression bombs. Do not extract arbitrary archive paths to disk. PDF/EPUB parsing failures are recoverable per file and must not crash the import batch.

Do not read entire books into RAM. Prefer streaming or bounded temporary staging. If a library requires random access, use a size-limited temporary file in app cache and always clean it up.

## 6. Concurrency, responsiveness, and memory

- Keep all filesystem I/O, SQLite calls, parsing, hashing, and image decoding off the UI thread.
- Use a bounded work queue; start with at most **one active metadata/cover job on Android** and **two on desktop**. Tune only from measurements.
- Cancellation must be cooperative and checked between file reads, parser stages, and database writes.
- Use paginated catalogue queries (initial page 40 records), lazy cover loading, fixed image dimensions, and list virtualisation only if profiling shows it is needed.
- Use a bounded LRU thumbnail cache. Initial ceiling: 48 MiB on Android and 128 MiB on desktop; record cache hits, misses, evictions in development diagnostics only. No telemetry.
- Prefer WebView-native CSS transitions and simple transforms. No continuous animation, large blur, or full-library eager image decoding.
- Do not add polling, a foreground service, or background processing after the user closes the app.
- Performance claims require release-build measurements on a named device/OS and a repeatable method. Establish baselines before tightening budgets.

## 7. Tauri IPC and error contract

- Define a small set of use-case commands; do not expose internal repository methods or generic filesystem operations.
- Validate every command input at the Rust boundary. Use typed request/response DTOs and stable error codes.
- Return actionable domain errors (permission revoked, file missing, unsupported format, duplicate, provider unavailable, parse failed, storage full, cancelled) rather than raw OS errors.
- Never return absolute local paths to the UI unless a specific user-visible feature requires them.
- Emit progress events only for a real operation ID and real backend progress. Events are advisory; the catalogue remains the source of truth.
- Tauri capabilities must be least-privilege and explicitly enumerated. Do not enable broad plugin permissions by default.

## 8. Cover cache and file opening

- Extract embedded covers locally. Generate deterministic fallback covers from local metadata when no cover exists.
- Cache only derived thumbnails; never duplicate entire source books into the cache.
- Bound dimensions, decoded pixel count, file size, and cache disk usage. Recreate missing cache entries on demand.
- Preserve portrait cover aspect ratio inside a square sleeve; do not crop titles or author text merely to fill the square.
- Windows: open through a vetted OS-integration library/API using an argument-safe path.
- Android: use an ACTION_VIEW intent with the original content URI and grant read permission to the receiving app. Handle no compatible reader and revoked access clearly.

## 9. Test architecture

- Rust unit tests for domain rules, source-key deduplication, validation, repository, migrations, cache eviction, cancellation, and error mapping.
- Migration tests from empty database and every supported prior schema; verify rollback on failure.
- Import tests with tiny valid PDF/EPUB fixtures, malformed files, huge metadata, corrupt ZIPs, duplicate sources, permission failures, and cancellation.
- Adapter contract tests shared by Windows and Android implementations.
- Frontend component/service tests for loading, empty, error, pagination, and disabled states.
- End-to-end smoke tests on Windows and a physical Android device. Android tests must include a third-party document provider and process restart.
- CI must run formatting, lint/type checks, unit tests, and production builds for every supported CI target. Device-only tests must be explicitly marked as manual release gates, not silently omitted.

## 10. Deferred until evidence or explicit approval

No built-in reader, cloud sync, account, telemetry, ads, AI, DRM circumvention, full-text indexing, automatic whole-device scan, Android background service, Android folder watcher, remote cover fetching, or arbitrary file management. Do not add architecture for hypothetical future features.
