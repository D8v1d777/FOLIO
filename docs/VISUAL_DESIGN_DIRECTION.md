# Folio — Visual Design Direction

> Product UI reference brief for Claude Code. This document is the source of truth for the visual direction of Folio. Build a real, usable library interface—not a static Dribbble concept.

## 1. The design idea

**Spotify's library clarity + Pinterest's visual discovery + a quiet kawaii stationery shop.**

Folio is a personal digital bookshelf for finding, organising, and opening books already stored on a device. The interface should make a large library feel inviting and easy to browse.

Borrow interaction principles, not layouts or branded assets:

- From Spotify: persistent navigation, clear active states, familiar search, compact utility controls, strong hierarchy, and a library that feels like a place you return to.
- From Pinterest: an image-led browsing experience, cover-first discovery, flexible responsive grids, and collections that feel curated.
- From kawaii stationery / chibi illustration: tiny moments of personality, soft shapes, warm details, and restrained character accents.

The result should feel like a thoughtfully designed reading product—not Spotify recoloured, not Pinterest cloned, and not a generic AI-generated dashboard.

**Emotional target:** calm, cosy, clever, slightly playful, organised, and grown-up. Cute details should reward attention rather than compete with the books.

## 2. Visual principles

1. **Books are the artwork.** Give covers the largest visual emphasis. The application chrome must frame the library, not overpower it.
2. **Cute, not childish.** Use small mascot-like details, tiny sparkles, rounded corners, and friendly microcopy sparingly. Avoid babyish fonts, oversized cartoon faces, and decorative clutter.
3. **Editorial before decorative.** Strong typography, spacing, alignment, and clear hierarchy do most of the design work.
4. **Warm and tactile.** Use paper-like neutrals, soft ink colours, and a restrained botanical accent. Surfaces may feel like quality stationery, never fake 3D plastic.
5. **Dense enough to browse.** Show many covers without making the interface cramped. Keep titles readable and controls easy to find.
6. **Quiet motion.** Interactions should feel responsive, not animated for animation's sake.

## 3. Colour and type direction

Use semantic design tokens. Start with this light theme:

| Token | Suggested value | Use |
|---|---|---|
| Canvas | `#F7F5F0` | Main warm paper background |
| Surface | `#FFFEFB` | Cards, popovers, panels |
| Surface muted | `#EEECE5` | Subtle grouped areas |
| Ink | `#292B28` | Main text |
| Muted ink | `#777970` | Secondary text |
| Line | `#E5E2D9` | Dividers and quiet borders |
| Botanical | `#71866D` | Primary accent / selected states |
| Botanical deep | `#536B50` | Hover and active emphasis |
| Blush | `#E9C9C5` | Rare kawaii accent |
| Butter | `#E9DCA9` | Rare highlight / empty-state detail |

Do not use all accent colours at once. Botanical green is the primary accent; blush and butter are occasional supporting notes.

Dark mode should resemble a dim, warm reading room: charcoal-brown canvas, lifted warm surfaces, soft cream text, and a muted sage accent. Do not use pure black backgrounds or neon accents.

**Typography**
- Use a clean, highly legible sans-serif for interface text. Prefer a locally available/system stack or a small, reliable font asset; do not add a large font-loading dependency.
- Use a restrained editorial serif for selected page headings only if it improves the result and renders consistently.
- Book titles and authors must remain readable at grid sizes.
- Avoid novelty, handwritten, bubble, or overly rounded display fonts.

## 4. App icon and icon system

Claude Code must make an intentional icon choice. Do not leave the app with a default Tauri/Vite icon, emoji, or an unrelated generic book glyph.

### Folio app mark

Create a simple, original, vector-friendly mark:

**A small open book whose two pages subtly form the silhouette of a vinyl record / circular page.** It should communicate books and a curated collection at a glance. Keep it recognisable at 16–24 px.

- Primary version: warm cream mark on a botanical-green rounded square.
- Alternate version: botanical mark on a warm paper background.
- Use a simple silhouette / geometric construction with 2–3 shapes maximum.
- No text inside the icon, no gradients, no tiny detail, no glossy 3D, no mascot face in the primary app icon.
- Provide a clean SVG source and generate platform icon assets from it using the project's supported Tauri icon workflow. Do not merely display the SVG in the UI and forget the actual app icon files.

### Interface icons

Use **Lucide icons via `lucide-svelte`** for consistent, crisp interface iconography. Install only if not already present and keep the dependency lightweight. Use named icons, not emoji or random Unicode symbols.

Suggested mapping:
- Library: `Library`
- Recent: `Clock3`
- Favourites: `Heart`
- Collections: `FolderHeart` or `Folders`
- Search: `Search`
- Add/import books: `Plus` or `FolderPlus`
- Sort: `ArrowDownUp`
- Filter: `ListFilter`
- Grid/list toggle: `Grid2X2` / `List`
- More actions: `MoreHorizontal`
- Details: `Info`
- Open book: `BookOpen`
- Remove from library: `LibraryX`
- Settings: `Settings2`
- Back: `ArrowLeft`
- Close: `X`
- Missing/offline file: `FileWarning`
- Empty state: a small custom line illustration, not a large stock graphic.

Keep icon size, stroke width, and alignment consistent. Use labels or accessible names for icon-only buttons. Never use an icon as the only indication of a destructive action.

## 5. Desktop: primary library screen

Target the 13-inch laptop viewport first, then scale up gracefully. The interface should feel composed at 1280×800 and remain useful at narrower desktop widths.

### Layout

- **Left navigation rail:** fixed-width, approximately 220–240 px. Show the Folio mark and wordmark at the top. Main destinations: Library, Recent, Favourites, Collections. Use a quiet active pill/rail treatment, not a giant coloured block.
- **Main content:** flexible area with a clear page header, search and utility actions, then the book grid.
- **Optional details inspector:** only appears when a book is selected or when the user explicitly opens details. It must not permanently squeeze the grid.
- **Top-level import action:** prominent but not oversized. Label it “Add books” or “Import books”; never use an unexplained plus icon as the only cue.

### Library home content

1. Header: “Your library” with a small dynamic count such as “24 books”.
2. Search field: placeholder “Search books or authors”. Search should be easy to reach and have a visible keyboard shortcut hint on desktop if implemented.
3. Toolbar: sort menu, filter menu, grid/list toggle. Keep controls compact and aligned.
4. Optional horizontal collection shortcuts only when the user has collections; do not fill the page with invented recommendations.
5. Responsive cover grid. Use consistent square cover tiles with sensible gaps. Aim for 5–6 columns at a wide desktop viewport and reduce columns naturally as space narrows.

### Book tile

- Square cover image is the focal point, treated like a carefully displayed record sleeve.
- Use `object-fit: cover` only when it does not cut off important cover text; preserve the original aspect ratio inside a square sleeve where possible, using a subtle surface behind portrait covers.
- Rounded corners should be gentle (roughly 10–14 px), not pill-shaped.
- Show title and author below the cover. Clamp long text neatly, but make the full value available to assistive technology and in the details view.
- On hover: slight lift or surface change, reveal a small favourite control and/or overflow menu. Do not zoom the cover aggressively.
- On click: open the book or show its detail view according to the product interaction model. Do not make hover the only way to access actions.
- On right-click / context menu: Open, View details, Add to collection, Toggle favourite, Remove from library.
- Selected state: clear outline or soft accent surface; never rely on colour alone.

Do not use fake disc artwork on top of every book. The *sleeve presentation* is the metaphor; real book cover art remains the content.

## 6. Android layout

Adapt the same design language instead of shrinking the desktop screen.

- Top app bar with Folio mark, page title, search action, and a clear add/import action.
- Two-column grid on narrow phones; three columns only when the available width supports readable covers and labels.
- Bottom navigation for Library, Recent, Favourites, and Collections.
- Import action may be a floating action button, but it must not cover book titles or system navigation.
- Book details should open as a full-screen page or a well-spaced bottom sheet.
- Use touch targets of at least 44×44 CSS px where practical.
- Support Android system back navigation and safe areas.
- Keep the interface responsive on modest hardware: no continuous animated backgrounds, large blur layers, expensive shadows, or huge image grids rendered all at once.

## 7. Key screens and behaviour

### A. Library
- Shows all indexed books, with useful empty, loading, and error states.
- Default sort: recently added or title; choose one and make it predictable.
- Search filters the local catalogue; debounce input.
- Sort menu: Recently added, Title A–Z, Author A–Z, Recently opened.
- Filter menu: All formats, PDF, EPUB, Favourites, Missing files (only show filters supported by actual data).
- Grid/list toggle is a real layout change, not a decorative button.

### B. Add books / import flow
- Clicking “Add books” opens a clear source choice: select files, or select a folder on supported desktop platforms.
- Explain that Folio indexes files in place and does not move or copy them by default.
- Show progress, imported count, skipped duplicates, unsupported files, and failures.
- Provide Cancel where the underlying operation supports cancellation.
- Do not show a fake progress bar or pretend a file was imported if the backend has not confirmed it.

### C. Book details
- Larger cover, title, author, format, file size, location/status where appropriate, last opened.
- Main action: Open book.
- Secondary actions: favourite, add to collection, show file location (desktop where supported), remove from library.
- Explain that “Remove from library” removes the catalogue entry only; it does not delete the original file. A destructive delete-file action must not be introduced casually.

### D. Collections
- Pinterest-like curated visual grouping, but with clear collection names and book counts.
- Collection tiles can use a tasteful mosaic of actual book covers.
- Create collection flow should be short: name, create.
- Avoid fake user-generated content, fake stats, or recommendation panels.

### E. Recent and Favourites
- Reuse the same book tile component and toolbar.
- Empty states should be helpful and concise, with one small, charming illustration or icon.

### F. Settings / watched folders
- Clear list of user-selected folders, enabled state, last scan, and manual rescan.
- Explain platform-specific limitations. Do not imply Android has desktop-style folder watching.
- Use plain language for permission and missing-file states.

## 8. Kawaii / chibi personality

The personality should live in micro-details, not in the entire interface.

Good examples:
- A tiny chibi book character peeking from an empty-library illustration.
- A tiny bookmark-shaped accent near a collection heading.
- One small sparkle beside a successful import message.
- Gentle copy such as “Your shelf is ready” or “No books here yet”.
- A small mascot sticker in onboarding/help, never blocking a core control.

Rules:
- Use no more than one small decorative illustration in a given view.
- Keep decorative assets out of the primary navigation and book-cover grid.
- Do not put cartoon faces on every card, button, or icon.
- Do not use random pastel gradients, floating blobs, glassmorphism, glossy 3D, or generated character art as filler.
- Do not invent a mascot system unless a real, consistent asset can be made and reused. Simple vector line art is preferable to a pile of inconsistent illustrations.

## 9. Interaction and motion

- Use 140–220 ms transitions for hover, selection, menus, and sheets.
- Prefer opacity, colour, and small positional changes. Avoid springy overshoot on every interaction.
- Respect `prefers-reduced-motion`.
- Keyboard: logical tab order, visible focus rings, Enter/Space activation, Escape to close popovers/sheets, and sensible shortcuts only where implemented.
- Menus and dialogs must have proper focus handling and accessible labels.
- Include clear hover, focus, pressed, disabled, selected, loading, and error states.
- Avoid layout shifts when covers load. Reserve image dimensions and use restrained placeholders.

## 10. Component inventory

Build reusable components rather than a monolithic page:

- `AppShell`
- `SidebarNavigation`
- `MobileBottomNavigation`
- `PageHeader`
- `LibraryToolbar`
- `SearchField`
- `BookGrid`
- `BookList`
- `BookCard`
- `BookCover`
- `BookContextMenu`
- `BookDetailsPanel` / `BookDetailsSheet`
- `ImportDialog`
- `CollectionCard`
- `EmptyState`
- `Toast`
- `ConfirmDialog`

Use the existing Svelte 5 + TypeScript + Tauri 2 stack. Do not add a heavy component framework just to get rounded buttons and dialogs. Prefer accessible, small components and CSS tokens.

## 11. Quality bar and anti-patterns

**The result should look like a real product designed by a strong product-design team.**

Do not:
- Clone Spotify or Pinterest screens pixel-for-pixel.
- Use Spotify's logo, Pinterest's logo, or their proprietary artwork.
- Use emoji as primary interface icons.
- Add gratuitous gradients, glass panels, giant shadows, excessive blur, or random floating decorations.
- Put every control in a pill.
- Use a dashboard template with fake analytics, charts, or recommendation carousels.
- Add a huge hero banner that pushes the actual books below the fold.
- Fill empty space with invented books, fake authors, or fake user data in production.
- make the entire UI pastel pink or childish.
- sacrifice readability or performance for visual effects.

**Do:**
- Make the first screen immediately communicate “this is my book library”.
- Prioritise cover browsing and fast search.
- Make import, sort, filter, favourites, collections, and details easy to discover.
- Keep layouts balanced, responsive, accessible, and fast.
- Use real data and honest states as backend functionality becomes available.

## 12. Implementation instruction for Claude Code

Treat this as a visual product specification, not permission to rewrite the architecture.

Before implementing:
1. Inspect the current repository, current branch, existing Svelte components, dependencies, and UX/architecture docs.
2. Report the current UI state and propose a concise component plan.
3. Identify which interactions are currently backed by real functionality and which need placeholder-safe disabled states.
4. Keep the existing Tauri 2 + Svelte 5 + TypeScript architecture unless a concrete compatibility issue is demonstrated.

Then implement the UI in small, testable phases:
- First establish the design tokens, app shell, navigation, responsive library grid, and book-card component.
- Next add coherent search/toolbar states and book details.
- Then implement import and collection surfaces only to the extent supported by the real backend. Do not fake completed imports or persistent actions.
- Add the app mark and platform icon assets as part of the visual foundation.

After each phase, run the available checks and inspect the UI at desktop and mobile widths. Report changed files, commands run, and actual results. Do not claim a feature works unless it has been exercised. Do not merge the pull request or change unrelated architecture without explicit approval.
