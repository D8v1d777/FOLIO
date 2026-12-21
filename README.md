# Folio

**Every book deserves a place.**

Folio is a local-first personal digital bookshelf for Android and desktop. It turns scattered EPUB and PDF downloads into a calm, visual library of square, album-cover-like book cards.

> Planning-first starter scaffold. Core import, scanning, metadata, and database features are not implemented yet.

## Stack
Tauri 2 + Rust + Svelte 5 + TypeScript + Vite + SQLite.

| Layer | Choice |
|---|---|
| App shell | Tauri 2 |
| Core | Rust |
| UI | Svelte 5 + TypeScript |
| Bundler | Vite |
| Catalogue | SQLite |
| Desktop discovery | Rust `notify` crate |
| Android access | Storage Access Framework |
| Initial formats | PDF, EPUB |

## Product rules
- Local-first and offline-capable.
- Import indexes files in place; no moving/copying/deleting by default.
- Removing a catalogue entry never deletes the source.
- Scan only folders explicitly selected by the user.
- Android uses SAF/document-provider URIs, not broad filesystem assumptions.
- No account, mandatory sync, analytics, ads, or AI features in MVP.
- Low overhead: no Electron, no polling loop, no always-on background service.

## Documentation
- [Product brief](docs/PRODUCT_BRIEF.md)
- [Architecture](docs/ARCHITECTURE.md)
- [UX specification](docs/UX_SPEC.md)
- [Roadmap](docs/ROADMAP.md)
- [Claude Code instructions](docs/CLAUDE_CODE_PROMPT.md)

## Development
Prerequisites: Node.js LTS, Rust stable, Tauri 2 prerequisites for your OS, Android Studio + Android SDK for Android builds.

```bash
npm install
npm run tauri:dev
```

## Current status
Phase 0 scaffold: visual placeholder UI and project configuration. This is not yet a complete installable app. The import engine, SQLite migrations, desktop watcher, Android SAF bridge, and production reader integration remain to be implemented.
