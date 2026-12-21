# Folio

**Every book deserves a place.**

Folio is a local-first personal digital bookshelf for Android and desktop. It turns scattered EPUB and PDF downloads into a calm, visual library of cover-first book cards.

> Planning-first starter scaffold. Core import, scanning, metadata, and database features are not implemented yet.

## Stack
Tauri 2 + Svelte 5 + TypeScript + Vite + Rust-owned SQLite.

| Layer | Choice |
|---|---|
| App shell | Tauri 2 |
| Core | Rust |
| UI | Svelte 5 + TypeScript |
| Bundler | Vite |
| Catalogue | SQLite via Rust repository (rusqlite + bundled SQLite; platform build proof required) |
| Android native access | Kotlin Tauri mobile plugin + Storage Access Framework |
| Application boundary | Typed Tauri IPC; no frontend SQL or direct filesystem access |
| Desktop discovery | Rust `notify` crate |
| Android access | Kotlin Tauri plugin using Storage Access Framework |
| Initial formats | PDF, EPUB |

## Product rules
- Local-first and offline-capable.
- Import indexes files in place; no moving/copying/deleting by default.
- Removing a catalogue entry never deletes the source.
- Scan only folders explicitly selected by the user.
- Android uses SAF/document-provider URIs, not broad filesystem assumptions.
- No account, mandatory sync, analytics, ads, or AI features in MVP.
- Low overhead: no Electron, no polling loop, no always-on background service.

## Project instructions
Claude Code must read the root [`CLAUDE.md`](CLAUDE.md) before making changes. It defines permanent constraints, required workflow, anti-hallucination rules, agent boundaries, and completion contract.

## Documentation
- [Product brief](docs/PRODUCT_BRIEF.md)
- [Decision log](docs/DECISION_LOG.md)
- [Architecture](docs/ARCHITECTURE.md)
- [UX specification](docs/UX_SPEC.md)
- [Visual design direction](docs/VISUAL_DESIGN_DIRECTION.md)
- [Roadmap](docs/ROADMAP.md)
- [Engineering/design acceptance gates](docs/ACCEPTANCE_GATES.md)
- [Research and asset workflow](docs/RESEARCH_AND_ASSET_WORKFLOW.md)
- [Claude Code entry prompt](docs/CLAUDE_CODE_PROMPT.md)
- [Claude Code handoff](docs/CLAUDE_HANDOFF.md)

## Architecture and delivery

The normative architecture is in [Architecture](docs/ARCHITECTURE.md). The delivery plan includes a mandatory architecture proof phase before product implementation; see [Roadmap](docs/ROADMAP.md). Android SAF, database cross-compilation, and Windows file access must be proven on target platforms rather than assumed.

## Development
Prerequisites: Node.js LTS, Rust stable, Tauri 2 prerequisites for your OS, Android Studio + Android SDK for Android builds.

```bash
npm install
npm run tauri:dev
```

## Current status
Phase 0 scaffold: visual placeholder UI and project configuration. This is not yet a complete installable app. The import engine, SQLite migrations, desktop watcher, Android SAF bridge, and production reader integration remain to be implemented.
