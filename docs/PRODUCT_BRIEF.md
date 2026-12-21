# Folio — Product Brief

## Vision
Folio is a local-first personal digital bookshelf for Android and desktop. It turns scattered PDF and EPUB downloads into a searchable visual collection of square, album-cover-like book cards.

## Problem
Books land in Downloads, browser folders, desktop folders, and external drives. File Explorer exposes paths, not a coherent reading library.

## Core jobs
1. Import individual or multiple PDF/EPUB files.
2. Discover books inside folders explicitly selected by the user.
3. Display books as cover-first square tiles.
4. Search by title, author, filename, and tags.
5. Open the original file in the system's preferred reader.
6. Organise books into collections without changing their physical location.
7. Optionally copy or move books into a managed folder after explicit confirmation.

## MVP
- Manual multi-file import for PDF and EPUB on Windows and Android.
- Rust-owned local SQLite catalogue with versioned migrations.
- Cover-first library grid and generated fallback covers.
- Search, sorting, favourites, book details, and open with the system reader.
- Remove a catalogue entry without deleting the source file.
- Responsive desktop and Android layouts with honest loading, empty, and error states.

## Post-MVP
- Desktop selected-folder scanning and folder watching.
- Collections and tags.
- Missing-file reconciliation and relinking.
- Reading progress, backup/export, and optional sync only after separate privacy and data-format decisions.

## Non-goals
No mandatory account, cloud sync, telemetry, ads, social features, AI summaries, DRM circumvention, or full reader in MVP.

## Safety and ownership
Core features work offline. Import indexes a file in place; it never moves, copies, renames, or deletes source files by default. Removing a book from Folio only removes its catalogue record. Android uses the Storage Access Framework and document-provider URIs rather than assuming broad filesystem access.

## Success criteria
- Import 100 books, restart, and retain the catalogue.
- Search 2,000 records responsively.
- Missing files are marked unavailable and can be relinked.
- No destructive operation without explicit confirmation.
- Metadata work never blocks UI rendering.
- Release memory/startup measurements are recorded on target devices.