# Folio — UX & Visual Specification

## Design concept
A quiet, tactile digital bookshelf. Book covers are the primary content, like physical record sleeves. Playful kawaii/chibi-inspired details belong in empty states and small illustrations, while the overall interface remains editorial and polished.

## Visual language
- Rounded square cover tiles.
- Warm paper neutrals, restrained botanical accent, ink-like typography.
- Thoughtful spacing and subtle shadows.
- Smooth short transitions, no continuous motion.
- Dark mode should feel like a dim reading room, not pure black.
- Avoid excessive gradients, blur, and heavy 3D effects.

## Desktop layout
Left navigation rail: Library, Recent, Favourites, Collections.
Main header: page title, search, import.
Content: responsive cover grid.
Optional inspector: selected book details.
Status: indexing and missing-file feedback.

## Android layout
Top app bar, responsive two/three-column cover grid, bottom navigation, floating import action, full-screen detail view or bottom sheet.

## Book tile
Present each cover inside a square sleeve while preserving its original aspect ratio; do not crop important title/author text. Show format label when useful. Title and author below. Selection state must be accessible. Long-press/right-click actions: Open, Details, Add to collection, Remove from library.

## Screens
1. Library home
2. Search results
3. Book details
4. Import flow
5. Collections
6. Settings / watched folders
7. Missing-file / relink

## Motion and accessibility
Use 140–220ms CSS transitions. Respect prefers-reduced-motion. Keyboard navigation, visible focus rings, semantic controls, adequate contrast, accessible cover labels, and suitable touch targets.