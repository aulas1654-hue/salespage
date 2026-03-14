# Design Model 2 — Vercel.com/workflow

## Source
Screenshot: `screenshoots_pages/vercel.com_workflow.png`
URL: https://vercel.com/workflow
CSS tokens provided by user (verbatim)

---

## Color System

### Backgrounds
- Page bg: `#000` (var: `--geist-background`, `--ds-background-200: hsl(0,0%,0%)`)
- Card bg: `hsl(0, 0%, 4%)` (var: `--ds-background-100`)
- Slightly elevated card: `hsl(0, 0%, 10%)` (var: `--ds-gray-100`)
- Navbar: pure `#000` with border-bottom `#ffffff1a`

### Text Hierarchy
- Primary: `#fff` (var: `--geist-foreground`, `--ds-gray-1000: hsl(0,0%,93%)`)
- Secondary: `#888` (var: `--accents-5`)
- Muted: `#666` (var: `--accents-4`)
- Very muted: `#444` (var: `--accents-3`)

### Borders
- Default border: `#ffffff1a` (var: `--ds-shadow-border-inset` / `--header-border-bottom`)
- Alpha borders: `--ds-gray-alpha-200: #ffffff17`
- Cards border: `0 0 0 1px #ffffff25` (var: `--ds-shadow-border-base`)

### Accent Color Gradients (Develop / Preview / Ship)
- Develop: `oklch(59.59% .24 255.092)` → `oklch(81.58% .189 190.74)` (blue → cyan)
- Preview: `oklch(49.07% .272 300.45)` → `oklch(64.53% .292 2.47)` (purple → pink)
- Ship: `oklch(67.3% .266 25.0397)` → `oklch(85.82% .201 91.19)` (orange → yellow)
- Develop text: `oklch(57.49% .249 257.84)` (blue)
- Preview text: `oklch(59.93% .274 352.55)` (pink)
- Ship text: `oklch(68.79% .25 27.76)` (orange)

### Blue
- `--ds-blue-900: oklch(71.7% .1648 250.794)` — primary interactive blue
- `--ds-blue-700: oklch(57.61% .2321 258.23)` — deeper blue

---

## Typography

### Font Stack
- Primary: `Geist` (var: `--font-sans`), fallback: `Inter, -apple-system, ...`
- Mono: `Geist Mono` (var: `--font-mono`)
- Special headings: `Space Grotesk` (var: `--font-space-grotesk`)

### Sizes
- Body: `0.875rem` (14px), line-height `1.25rem`
- H1 (hero): ~52–64px, font-weight 700, Geist
- H2 (section): ~32–40px, font-weight 700
- Small label: 12–13px, muted color, uppercase or regular
- Card body text: 14px
- Caption / muted: 12px, `#666`

### Text Gradient (hero)
```css
background: linear-gradient(180deg, #fff 0%, rgba(255,255,255,0.75) 100%);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
```
(var: `--geist-text-gradient`)

---

## Layout System

### Container
- Max-width: `1200px` (var: `--geist-page-width`)
- Wide container: `1400px` (var: `--ds-page-width`)
- Side padding: `24px` (var: `--geist-page-margin`)
- Centered: `margin: 0 auto`

### Spacing Scale (geist-space system)
- 4px base
- Common gaps: 8px, 12px, 16px, 24px, 32px, 40px, 48px, 64px, 96px, 128px

---

## Navigation

### Structure
- Height: `64px` (var: `--header-height`)
- Z-index: `75`
- Background: `#000`
- Border-bottom: `0 1px 0 0 #ffffff1a`
- Layout: flex, space-between
  - Left: Vercel triangle logo (white)
  - Center: nav links (Products, Solutions, Resources, Enterprise, Docs, Pricing) — 14px, color `#888`
  - Right: "Log In" text link + "Start Deploying" white filled button

### CTA Button (navbar)
- Background: `#fff`
- Color: `#000`
- Border-radius: 6px (`--geist-radius`)
- Padding: 6px 12px
- Font: 14px, font-weight 500

---

## Hero Section

### Layout
- Centered (text-align: center)
- Padding top: ~96–128px
- Max-width for text: ~700–800px, centered

### Elements (top to bottom)
1. **"New" badge pill**: small tag, border `#ffffff17`, bg subtle dark, text colored
2. **H1**: Multi-line heading — "Build and deploy long running [colored inline badge] with WDK on Vercel"
   - White text with gradient fade
   - Inline badge/highlight for the product name (colored, pill or underline)
   - Font: Geist ~56px, weight 700
3. **Subtitle**: 2 lines, ~16px, color `#888`, max-width ~560px centered
4. **Integration row**: 3–4 small logos/icons in a flex row (Next.js, Stripe, Supabase)
   - Bordered pill chips with icon + name, ~32px tall
5. **Code/terminal cards**: 2 side-by-side dark panels below
   - Each ~460px wide, dark bg `#000` or `--ds-background-100`
   - Border: `0 0 0 1px #ffffff25`
   - Border-radius: 8px (`--geist-marketing-radius`)
   - Code content with syntax highlighting

---

## Feature Sections

### General pattern
- Heading centered or left-aligned depending on section
- Features in 2-column or 3-column grids
- Much tighter spacing than Railway — more information-dense

### Section 1: "Reliability as code"
- 2-column layout
- Left: text block (small label + H2 + description + bullet list)
- Right: dark card showing a list/tree UI
- Card style: `--ds-shadow-border` shadow, `--ds-background-100` bg, radius 8px

### Section 2: "Build reliable AI workflows, natively on Vercel"
- Centered H2 heading
- Below: 2-column feature comparison or list
  - Left: "Deep integration with WDK" — title + description + icon list
  - Right: "Durable agents by default" — title + description + icon list
- Below that: another feature block with code

### Section 3: "Inspect every run end-to-end"
- Centered heading
- Large full-width dark card with horizontal timeline visualization
  - Colored bars (blue/purple/orange/green) showing pipeline stages
  - Labels: "fetch", "transform", "embed", etc.
  - Time measurements on right

### Section 4: "Deploy and scale"
- Centered H2
- Below: 2×2 or 2-column grid of feature cards
  - Each: dark card, small icon, title, description ~14px
  - "Zero-infrastructure management", "Deploy confidently", "No timeout limits", "Pay for what you use"
  - Cards have border, rounded corners, subtle bg

### Section 5: Testimonials — "What builders say about WorkFlow DevKit"
- Centered H2
- 3-column grid of quote cards
  - Each: dark card with border
  - Avatar + name + company
  - Quote text ~14px
  - "Learn more →" or product badge at bottom

### Section 6: "Get started"
- 3 columns of action cards
  - "Start now" — primary CTA
  - "Read the docs"
  - "Try for yourself"
  - Each has icon + title + short desc + CTA button

---

## Card Pattern
- Background: `hsl(0,0%,4%)` to `hsl(0,0%,10%)`
- Border: `0 0 0 1px #ffffff25` or `1px solid rgba(255,255,255,0.1)`
- Border-radius: 8px (`--geist-marketing-radius`)
- Padding: 16–24px
- Shadow: `--ds-shadow-border-medium`

---

## Code Block Style
- Background: `#000` or `hsl(0,0%,4%)`
- Font: `Geist Mono`, 13px
- Line numbers: muted `#444`
- Syntax colors: using standard dark theme (blue keywords, green strings, etc.)
- Border: same as card
- Border-radius: 6px

---

## Timeline/Trace Visualization (Inspect section)
- Horizontal bar chart style
- Colored bars per workflow step
- Colors per stage type (blue, green, purple, orange)
- Dark background card
- Small text labels left, time duration right
- Very minimalist, monospaced labels

---

## Footer
- Background: `#000`
- Border-top: `1px solid #ffffff1a`
- Multi-column grid: Vercel logo + 6+ link columns
- Columns: Products, Solutions, Resources, Company, Legal, etc.
- Text: `#666` for links, `#888` for column headers
- Font: 13px
- Bottom bar: copyright + social icons (GitHub, X, LinkedIn)

---

## Spacing Rhythm
- Based on 4px (`--geist-space`)
- Section padding: 96–128px (24×4 – 32×4)
- Card padding: 16–24px
- Column gap: 24px (`--geist-gap`)
- Row gap: 16–24px
- Label margin-bottom: 8–12px
- H2 margin-bottom: 16px
- Description margin-bottom: 24px

---

## Key Visual Differences from Railway (Model 1)
- Pure black `#000` vs deep purple `#13111C`
- More information-dense layout (more text per section)
- Smaller typography overall
- Geist font vs Inter
- Barely visible card borders (more subtle)
- No large hero dashboard mockup — smaller code panels side by side
- Testimonials section
- "Get started" 3-column CTA cards before footer

---

## CSS Tokens (use verbatim)
All `--var` names from the user's provided token list must be used exactly as given in the generated HTML.
