# Folio — Research, Subagents, and External Asset Workflow

## Purpose

Claude Code does not need an image-generation integration to make Folio visually strong. It can study real interfaces, use properly licensed visual assets where they genuinely help, and create original UI elements with code/SVG. This workflow prevents invented references, unlicensed scraping, and random image filler.

## 1. Research before design implementation

When the task requires external visual references:

1. Inspect the current UI and identify the exact question to research (for example: cover-grid density, library navigation, collection mosaics, search/filter controls, import progress, mobile navigation).
2. Check which research tools are actually available in the current Claude Code session: built-in web search/fetch, configured browser MCPs, or other approved connectors.
3. If a capable browser/search tool exists, use it. If subagents are available, delegate bounded, independent research tasks.
4. Prefer primary sources in this order:
   - Official Spotify product/help/design-system pages for library and navigation behaviour.
   - Official Pinterest product/help/design resources for image-led discovery and collections.
   - Official Lucide documentation for icon names and usage.
   - Original creator/owner pages for candidate illustrations, textures, or other assets.
   - Reputable design case studies for supplementary interaction examples.
5. Open and inspect source pages. A search-result title or thumbnail alone is not sufficient proof of a pattern or licence.
6. Record the exact source URL, page title, access date, relevant observation, and any limitations in `docs/DESIGN_RESEARCH.md`.
7. Translate observations into Folio-specific design decisions. Never copy a competitor's screen or treat a reference as a requirement without explaining the useful pattern.

If no internet-capable tool is available, report that limitation and continue only with the existing project specification and original implementation. Do not fabricate research, URLs, screenshots, or agent findings.

## 2. Required bounded agent workflow

Use agents only if Claude Code's current environment supports subagents. Do not invent a tool name or claim an agent ran when it did not.

### Agent A — Interface reference researcher

**Task:** Research 3–5 real examples relevant to the assigned Folio screen. Focus on one or two specific interaction questions, not a broad moodboard.

**Must return:**
- Product/site and exact source URL.
- Date accessed.
- Screenshot or page evidence if the available tool permits it; do not claim a screenshot exists otherwise.
- One or two observable patterns worth adapting.
- What Folio should change rather than copy.
- Any uncertainty.

**Must not:** implement code, download assets, copy competitor branding, or make unsupported claims about hidden UI behaviour.

### Agent B — Asset rights researcher

**Task:** Evaluate candidate assets only when the implementation genuinely needs an external asset.

**Must return for each asset:**
- Original owner/author and canonical source page.
- Exact asset URL and local file format/dimensions if verified.
- Licence name and canonical licence URL.
- Whether commercial use, modification, redistribution, and inclusion in a compiled desktop/mobile app are permitted.
- Attribution requirements and required notices.
- Retrieval date and any ambiguity.

**Must not:** assume “free download”, “publicly visible”, “open source”, or “found on Pinterest/Google Images” means redistributable. If any material right is unclear, mark REJECT / UNVERIFIED and do not bundle.

### Agent C — Design implementation reviewer

**Task:** Review a specified UI diff against `docs/VISUAL_DESIGN_DIRECTION.md` and `docs/UX_SPEC.md`.

**Must return:**
- Findings ranked Critical / Major / Minor.
- Exact file and line/component evidence.
- Deviations from the visual system.
- Missing interaction/accessibility states.
- Performance risks.
- Concrete correction suggestions.

**Must not:** broaden scope or silently edit files.

### Agent D — Platform/API verifier

**Task:** Verify a named technical claim against authoritative Tauri, Rust crate, Android, or Svelte documentation.

**Must return:** official source URL, relevant API/version, platform support, permissions/limitations, and a minimal validation suggestion.

**Must not:** invent APIs or treat blog posts as authoritative where official docs exist.

The primary Claude Code agent owns integration, verifies important source claims, and decides what to implement. Parallel agents do not get to modify shared files unless explicitly assigned a separate, non-overlapping task.

## 3. Asset policy — no image-generation dependency

Use this priority order:

1. Real book covers extracted locally from imported PDF/EPUB files.
2. Original small SVG illustrations/icons created in the repository.
3. Properly licensed assets from their original source pages.
4. CSS-only shapes or neutral placeholders where artwork is not needed.

Do not make external artwork a dependency of core navigation or essential functionality.

### Allowed external sources

Only use assets whose original source and licence can be verified. Potential sources to investigate include:
- Openverse, with the individual original-source licence checked.
- Wikimedia Commons, checking the specific file page and licence.
- unDraw, checking current licence terms and any restrictions.
- Open-source icon sets such as Lucide, following their current licence and attribution requirements.

These are candidate discovery sources, not blanket approval. Every individual asset must pass the checks above.

### Prohibited asset practices

- No downloading images from Google Images, Pinterest, Spotify, or random blogs and assuming they are free.
- No copying competitor screenshots, logos, illustrations, or proprietary artwork into Folio.
- No hotlinking remote images in the shipped application.
- No scraping image search result thumbnails as final assets.
- No bundling images with unknown authorship/licensing.
- No random AI-looking stock art, unrelated anime art, or inconsistent mascot packs.
- No downloading real book covers to populate the user's library.
- No remote runtime image requests in MVP.

### Asset register

If any external asset is added, create or update `docs/ASSET_REGISTER.md` with:

| Field | Required value |
|---|---|
| Asset | Exact filename and purpose |
| Creator | Verified author/owner |
| Source | Canonical page URL |
| Direct file | Exact download URL, if available |
| Licence | Exact licence name and URL |
| Rights check | Commercial use / modification / redistribution |
| Attribution | Required credit and placement |
| Retrieved | ISO date |
| Changes | Crop, recolour, trace, resize, etc. |
| Verification | Who/what checked it and remaining uncertainty |

If a licence cannot be verified, do not add the asset. A missing register entry blocks acceptance of any commit that adds external art.

## 4. Research notes format

Create `docs/DESIGN_RESEARCH.md` only when actual research is performed. Use this structure:

```markdown
# Folio — Design Research

## Research question
...

## Sources
### [Product / page]
- URL:
- Accessed:
- Observed pattern:
- Folio adaptation:
- What not to copy:
- Evidence / uncertainty:

## Decisions
- [Decision] — [source evidence] — [reason]
```

Do not pre-fill fake research or citations. If research was not needed, do not create an empty research log.

## 5. Visual implementation rule

References inform decisions; they do not replace implementation. The shipped app must use Folio's own components, design tokens, app mark, and original interaction design. Every visible control must have a real action, a truthful disabled state, or be omitted. No dead buttons.

Use original SVG/CSS for the Folio mark and simple kawaii details wherever possible. Keep source assets small, local, and optimised. Respect reduced motion and avoid expensive effects.

## 6. Completion gate

External-reference or asset work is not complete until:
- Source pages were actually opened/inspected.
- Every claim is traceable to its source.
- Asset rights are verified for the intended redistribution.
- Files are local and optimised; no runtime hotlinks.
- Asset register is updated where required.
- The visual implementation remains consistent with Folio's visual specification.
- The primary agent reports exactly what it verified and what remains uncertain.
