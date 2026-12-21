# Folio — Architecture

## Stack
- Tauri 2: Android + desktop shell.
- Rust: file access, indexing, metadata workers, platform adapters.
- Svelte 5 + TypeScript: UI.
- Vite: frontend tooling.
- SQLite: local catalogue and migrations.
- Rust `notify` crate: desktop file events, only for user-selected roots and while app is active.

## System shape
Svelte UI → typed service layer → Tauri commands → Rust core → SQLite / platform file adapters / metadata workers.

Keep platform-specific file access behind a Rust service boundary. The UI must not assume every platform exposes ordinary filesystem paths.

## File access
### Desktop
User selects folders via native picker. Persist selected roots. Scan supported extensions on demand. Watch only selected roots while app is running; debounce event bursts and reconcile renames/moves. Always offer manual rescan.

### Android
Use Android Storage Access Framework (SAF) and system document picker. Persist URI permissions where supported. Treat document URIs as opaque identifiers. Do not request broad all-files access for normal MVP. Start with multi-file import; add folder traversal after provider behaviour is tested.

## Data model
### books
- id TEXT PRIMARY KEY
- source_uri TEXT NOT NULL
- platform_file_key TEXT nullable
- display_name TEXT NOT NULL
- title TEXT nullable
- authors_json TEXT nullable
- format TEXT NOT NULL
- file_size INTEGER nullable
- modified_at TEXT nullable
- imported_at TEXT NOT NULL
- cover_cache_key TEXT nullable
- availability TEXT NOT NULL DEFAULT 'available'
- content_fingerprint TEXT nullable
- last_opened_at TEXT nullable
- is_favorite INTEGER NOT NULL DEFAULT 0

### collections
id, name, created_at, sort_order.

### book_collections
book_id, collection_id; composite primary key.

### tags / book_tags
Local tag catalogue and many-to-many assignments.

### watched_roots
Desktop-only selected root URI, enabled state, last scan time.

Use migrations from the first database commit.

## Import pipeline
1. User selects files.
2. Validate type and access.
3. Resolve stable URI/path key.
4. Detect duplicates.
5. Read file size and basic metadata.
6. Extract title, author, and embedded cover on a background worker.
7. Generate clearly-marked fallback cover if needed.
8. Upsert catalogue record and report result.

Import must be cancellable and must not block UI.

## Candidate commands
`import_files`, `scan_selected_root`, `list_books`, `get_book`, `remove_from_library`, `relink_book`, `open_book`, `create_collection`, `assign_book_to_collection`, `set_favorite`.

Never expose arbitrary shell execution to the frontend.

## Performance
Paginate queries, debounce search, decode thumbnails off the main thread, bound cover cache, virtualise large grids if profiling requires it. Avoid polling and persistent background services. Benchmark release builds, not dev mode.

## Reliability/security
Validate paths and URIs at Rust boundary, parameterise SQL, prevent path traversal, handle revoked permissions/corrupt files/missing files, and do not follow symlinks outside selected roots without an explicit policy.