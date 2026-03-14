# Multi-Variation Pipeline

## Phase 1 — Collect Design Models (one at a time)
For each Design Model received (screenshot + optional CSS + optional URL):
1. Analyze layout: grid, hero alignment, sections, spacing, colors, typography
2. If URL provided → visit with Playwright → detect animations
3. Save full analysis to `model-{N}-spec.md`
4. Confirm: "Model {N} saved. Send next screenshot, or say 'done' to proceed."

Spec file must capture:
- Layout system (grid columns, flex direction, alignment per section)
- Visual patterns (cards, blocks, separators, label tags)
- Typography (font, sizes, weights per element type)
- Colors (backgrounds, text hierarchy, accents, borders — exact hex)
- Spacing rhythm and container dimensions
- CSS custom properties / tokens (if provided)
- Animations detected (if URL provided)

## Phase 2 — Request Content Source
> "All Design Models saved. Now send me the Content Source — the site or content to extract text and images from."

## Phase 3 — Extract Content (once, reused across all variations)
1. Extract text, images, links, forms from Content Source
2. Save to `content.md`
3. Download images to `assets/`
4. Map real URLs to CTA buttons and nav links
5. This content feeds ALL variations identically

## Phase 4 — Generate Variations
For each Design Model:
1. Read `model-{N}-spec.md` for layout rules
2. Read `content.md` for text and image references
3. Build `variation-{N}.html`
4. Execute the full verification loop (minimum 2 rounds)
5. Save final screenshot as `variation-{N}-final.png`

## Phase 5 — Comparison Summary

```
| Variation | Design Model  | Screenshot               | Key traits                     |
|-----------|---------------|--------------------------|--------------------------------|
| 1         | [site name]   | variation-1-final.png    | e.g. "editorial, left-aligned" |
| 2         | [site name]   | variation-2-final.png    | e.g. "centered, card-heavy"    |
| 3         | [site name]   | variation-3-final.png    | e.g. "minimal, full-width"     |
```

## Output structure
```
model-1-spec.md           <- Layout analysis, Design Model 1
model-2-spec.md           <- Layout analysis, Design Model 2
model-3-spec.md           <- Layout analysis, Design Model 3
content.md                <- Extracted content (shared)
assets/                   <- Downloaded images (shared)
variation-1.html          <- HTML: Model 1 layout + content
variation-1-round-1.png   <- Screenshot after first build
variation-1-round-2.png   <- Screenshot after first fix pass
variation-1-final.png     <- Final clean screenshot
variation-2.html
variation-2-round-1.png
variation-2-round-2.png
variation-2-final.png
variation-3.html
variation-3-round-1.png
variation-3-round-2.png
variation-3-final.png
```
