# Design Model 3 — Linear.app

## Source
Screenshot: `screenshoots_pages/linear.app.png`
URL: https://linear.app/
CSS tokens provided by user (verbatim)

---

## Color System

### Backgrounds
- Page bg: `#08090a` (var: `--color-bg-primary`, `--color-bg-marketing: #010102`)
- Secondary bg (cards): `#1c1c1f` (var: `--color-bg-secondary`)
- Tertiary bg: `#232326` (var: `--color-bg-tertiary`)
- Quaternary: `#28282c` (var: `--color-bg-quaternary`)
- Panel bg: `#0f1011` (var: `--color-bg-panel`)
- Header: `rgba(11,11,11,0.8)` (var: `--header-bg`) + backdrop-filter: blur(20px)

### Text
- Primary: `#f7f8f8` (var: `--color-text-primary`, `--color-fg-primary`)
- Secondary: `#d0d6e0` (var: `--color-text-secondary`, `--color-fg-secondary`)
- Tertiary: `#8a8f98` (var: `--color-text-tertiary`, `--color-fg-tertiary`)
- Quaternary: `#62666d` (var: `--color-text-quaternary`, `--color-fg-quaternary`)

### Borders
- Primary: `#23252a` (var: `--color-border-primary`)
- Secondary: `#34343a` (var: `--color-border-secondary`)
- Tertiary: `#3e3e44` (var: `--color-border-tertiary`)
- Translucent: `rgba(255,255,255,0.05)` (var: `--color-border-translucent`)
- Strong translucent: `rgba(255,255,255,0.08)` (var: `--color-border-translucent-strong`)
- Lines: `--color-line-primary: #37393a`

### Accent / Brand
- Brand color: `#5e6ad2` (var: `--color-indigo`, `--color-brand-bg`)
- Accent: `#7170ff` (var: `--color-accent`)
- Accent hover: `#828fff` (var: `--color-accent-hover`, `--color-link-primary`)
- Accent tint bg: `#18182f` (var: `--color-accent-tint`)

### Other brand colors (for product status/tags)
- Red: `#eb5757`
- Green: `#27a644`
- Orange: `#fc7840`
- Yellow: `#f0bf00`
- Teal: `#00b8cc`

### Shadows
- Low: `0px 2px 4px rgba(0,0,0,0.1)`
- Medium: `0px 4px 24px rgba(0,0,0,0.2)`
- High: `0px 7px 32px rgba(0,0,0,0.35)`

---

## Typography

### Font Stack
- Primary: `Inter Variable` (var: `--font-regular`): `"Inter Variable","SF Pro Display",-apple-system,...`
- Mono: `Berkeley Mono` (var: `--font-monospace`)
- Display serif: `Tiempos Headline` (var: `--font-serif-display`) — used in some headings

### Size Scale (verbatim from tokens)
- micro: 0.75rem (12px)
- mini: 0.8125rem (13px)
- small: 0.875rem (14px)
- regular: 0.9375rem (15px) ← body text
- large: 1.125rem (18px)

### Title Scale (verbatim from tokens)
- title-1: 1.0625rem (17px), semibold (590), line-height 1.4, letter-spacing -0.012em
- title-2: 1.25rem (20px), semibold, line-height 1.33, letter-spacing -0.012em
- title-3: 1.5rem (24px), semibold, line-height 1.33
- title-4: 2rem (32px), semibold, line-height 1.125, letter-spacing -0.022em
- title-5: 2.5rem (40px), semibold, line-height 1.1, letter-spacing -0.022em
- title-6: 3rem (48px), semibold, line-height 1.0, letter-spacing -0.022em
- title-7: 3.5rem (56px), semibold, line-height 1.1, letter-spacing -0.022em
- title-8: 4rem (64px), semibold, line-height 1.06, letter-spacing -0.022em
- title-9: 4.5rem (72px), semibold, line-height 1.0, letter-spacing -0.022em

### Hero H1
- ~title-8 to title-9 range (64–72px)
- font-weight: 590 (semibold)
- letter-spacing: -0.022em
- Color: `#f7f8f8`

### Body text
- 0.9375rem (15px), line-height 1.6, letter-spacing -0.011em
- Color: `#8a8f98` (tertiary) for descriptions

### Font features
- `font-feature-settings: "cv01","ss03"` — ligatures, stylistic sets

---

## Layout System

### Container
- Homepage max-width: `calc(1344px + 46px * 2)` = 1436px (var: `--homepage-max-width`)
- Outer padding: 46px (var: `--homepage-outer-padding`)
- Padding inset: 32px (var: `--homepage-padding-inset`)
- Grid: 12 columns (var: `--grid-columns: 12`)
- Prose max-width: 624px (var: `--prose-max-width`)

### Spacing Scale (verbatim)
- Page padding block: 64px
- Page padding inline: 24px
- Header height: 72px

---

## Navigation

### Structure
- Height: `72px` (var: `--header-height`)
- Background: `rgba(11,11,11,0.8)` with `backdrop-filter: blur(20px)`
- Border-bottom: `1px solid rgba(255,255,255,0.08)`
- z-index: 100 (var: `--layer-header`)
- Layout: flex, space-between
  - Left: Linear logo (small, minimalist)
  - Center: nav links (Changelog, Customers, Pricing, etc.) — 13–14px, color `#8a8f98`
  - Right: GitHub stars count + "Get Linear" button

### "Get Linear" button
- Background: `#5e6ad2` (brand indigo) or white fill
- Border-radius: 6px (`--radius-6`)
- Padding: `6px 12px` (var: `--x18pfyxa`)
- Font: 13px, white, font-weight 510 (medium)

---

## Hero Section

### KEY DIFFERENCE — Left-aligned, not centered
- Text is left-aligned (unlike Railway and Vercel)
- Heading starts from the left side, description on the right OR below

### Layout
- Full width with outer padding (46px)
- H1 left-aligned, ~2 columns wide
- Short subtitle may appear to the right of or below the H1
- NO CTA buttons in the traditional hero sense — product-forward

### Hero H1
- "The product development system for teams and agents"
- ~64–72px (title-8 to title-9), font-weight 590
- letter-spacing: -0.022em
- Color: `#f7f8f8`
- Multi-line, left-aligned
- No gradient or colored inline badge (cleaner than Vercel)

### Hero App Screenshot
- Full-width dark panel immediately below the heading
- Shows the actual Linear app UI (issue tracker, dark theme)
- Border-radius: 12px (`--radius-12`)
- Border: `1px solid #23252a`
- Fills most of the viewport width
- This is the hero "image" — the product itself

---

## Integration Logos Bar
- Row of small company logos (Figma, GitHub, GitLab, etc.)
- Flex row, centered or left-aligned
- Grayscale, muted
- Small text below or pill badges with name

---

## Feature Text Section
- "A new species of product tool. Purpose-built for modern teams with AI workflows at its core..."
- Larger body text (~18px), centered or left, max-width ~700px
- Slightly lighter/secondary color

### Feature icon grid (below paragraph)
- 3–4 columns
- Each item: dark circular/geometric icon + short label
- Icon shape: abstract diamond/polygon outlines in white on dark bg
- Label: 13–14px, `#8a8f98`
- No card borders visible — just icons + labels floating on dark bg

---

## Feature Sections (repeating pattern)

### Layout
- 2-column grid: text LEFT (~40%), UI mockup RIGHT (~60%)
- This is the DOMINANT pattern — consistent throughout
- NOT alternating like Railway — text is always on the LEFT

### Text block (LEFT column)
```
[H2 section heading]         ← ~40–48px (title-5 to title-6), white, left-aligned
[Description paragraph]      ← 15px, color #8a8f98, max-width ~400px
```
- NO label tags above headings (unlike Railway)
- Direct H2 → paragraph, no bullet lists in most sections

### UI Mockup (RIGHT column)
- Large dark app screenshot
- Appears as a rectangular card/frame
- Background: `#0f1011` (panel bg) or `#1c1c1f`
- Border: `1px solid #23252a`
- Border-radius: 8–12px
- Shows actual Linear app screens with real UI

### Sub-feature row (below each main screenshot)
- Small horizontal strip below the main mockup
- 3 columns of mini features: icon/image + short text
- Very small text (13px), muted color

### Sections identified (top to bottom)
1. **"Make product operations self-driving"**
   - Left text, right: issue/task list UI mockup
   - Sub-row: 3 mini features with icons

2. **"Define the product direction"**
   - Left text, right: roadmap/project UI

3. **"Move work forward across teams and agents"**
   - Left text, right: team workspace UI with agents

4. **"Review PRs and agent output"**
   - Left text, right: code diff/PR review UI
   - Shows colored code lines (red/green for changes)

5. **"Understand progress at scale"**
   - Left text, right: analytics/metrics charts UI

---

## Border Radius Values (verbatim from tokens)
- `--radius-4: 4px`
- `--radius-6: 6px`
- `--radius-8: 8px`
- `--radius-12: 12px`
- `--radius-16: 16px`
- `--radius-24: 24px`
- `--radius-32: 32px`
- `--radius-rounded: 9999px` (pill)

---

## Card / UI Mockup Frame Pattern
- Background: `#0f1011` (`--color-bg-panel`) or `#1c1c1f` (`--color-bg-secondary`)
- Border: `1px solid #23252a` (`--color-border-primary`)
- Border-radius: `--radius-12` (12px) for large mockups
- Shadow: `--shadow-medium: 0px 4px 24px rgba(0,0,0,0.2)`
- Content: high-fidelity app screenshots with Linear's own dark UI

---

## Code Diff Visualization (Review PRs section)
- Two panels side by side
- Left panel: removed lines (red tint bg)
- Right panel: added lines (green tint bg)
- Line numbers visible
- Font: Berkeley Mono, 12–13px

---

## Key Visual Differences from Models 1 & 2
- Near-black `#08090a` vs Railway's `#13111C` vs Vercel's `#000`
- Inter Variable with very tight letter-spacing (-0.022em) on headings
- **Left-aligned hero** (not centered)
- NO hero CTA buttons — product screenshot IS the hero
- NO label tags above section headings
- Text always LEFT, mockup always RIGHT (not alternating)
- Much larger H2 headings relative to descriptions (more visual impact)
- Sub-feature strips below each main mockup
- Backdrop blur on header

---

## Footer
- Dark background `#08090a`
- Multi-column layout
- Border-top: `1px solid #23252a`
- Linear logo top-left or center
- Link columns + social icons
- Text: `#62666d` (quaternary) for links

---

## CSS Tokens (use verbatim)
All `--var` names from the user's provided token list must be used exactly as given in the generated HTML.
