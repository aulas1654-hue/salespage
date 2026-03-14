# Design Model 1 — Railway.com

## Source
Screenshot: `screenshoots_pages/railway.com_.png`
CSS tokens provided by user (verbatim, used as-is)

---

## Color System

### Backgrounds
- Page bg: `#13111C` (var: `--bg-oatmeal` / `--background: hsl(250, 24%, 9%)`)
- Secondary bg: `hsl(250, 21%, 11%)` (var: `--secondaryBg`)
- Card/panel bg: dark purple panels ~`hsl(248, 21%, 13%)` (var: `--gray-50`)
- Navbar bg: same as page or very slight elevation

### Hero Gradient
```css
background: linear-gradient(327.21deg, rgba(33, 0, 75, 0.24) 3.65%, rgba(60, 0, 136, 0) 40.32%),
            linear-gradient(245.93deg, rgba(209, 21, 111, 0.16) 0%, rgba(209, 25, 80, 0) 36.63%),
            linear-gradient(147.6deg, rgba(58, 19, 255, 0) 29.79%, rgba(98, 19, 255, 0.01) 85.72%),
            #13111C;
```

### Text Hierarchy
- Heading / primary: `hsl(0, 0%, 100%)` = white (var: `--foreground`)
- Secondary text: `hsl(246, 6%, 65%)` (var: `--gray-600`)
- Muted text: `hsl(246, 6%, 55%)` (var: `--gray-500`)

### Accent Colors
- Primary purple button: `#7A3FF1`
- Border default: `hsl(246, 11%, 22%)` (var: `--gray-200`)

### Section Label Colors
- Green label: `hsl(152, 38%, 60%)` (var: `--green-600`)
- Blue label: `hsl(220, 80%, 65%)` (var: `--blue-600`)
- Pink label: `hsl(270, 70%, 65%)` (var: `--pink-600`)
- Yellow label: `hsl(44, 78%, 62%)` (var: `--yellow-600`)
- Cyan label: `hsl(180, 50%, 62%)` (var: `--cyan-600`)

---

## Typography

### Font Stack
- Primary: `Inter` (var: `--font-inter`)
- Serif: `IBM Plex Serif` (var: `--font-ibm-plex-serif`)
- Mono: `JetBrains Mono` (var: `--font-jetbrains-mono`)
- Tight: `Inter Tight` (var: `--font-inter-tight`)

### Sizes
- Body: 16px, line-height 1.625
- H1 (hero): ~4–5rem (64–80px), font-weight 700, Inter Tight or Inter
- H2 (section heading): ~2.5–3rem (40–48px), font-weight 700
- Section label: ~12–13px, uppercase or small caps, font-weight 500–600
- Subtitle/body copy: 16–18px
- Small text / bullet: 14px

---

## Layout System

### Container
- Max-width: ~1200–1280px
- Centered, `margin: 0 auto`
- Side padding: 24–32px

### Grid
- Feature sections: 2-column grid (50/50 or 55/45 split)
  - Left: text content (label + heading + description + bullets + CTA)
  - Right: dark UI mockup/screenshot card
  - Gap: ~48–64px between columns
- Logo bar: flex row, centered, ~6–8 logos with space-between or gap

---

## Navigation

### Structure
- `position: sticky; top: 0;`
- Height: ~56–60px
- Full-width background: `#13111C` with subtle border-bottom `rgba(255,255,255,0.08)`
- Layout: flex, space-between
  - Left: Railway wordmark/logo (white)
  - Center: nav links (Products, Pricing, Changelog, Docs, Blog) — ~14px, color `--gray-600`
  - Right: "Sign in" text link + "Start a New Project" pill button (purple, `#7A3FF1`)

### CTA Button (navbar)
- Background: `#7A3FF1`
- Border-radius: 9999px (pill)
- Padding: 8px 16px
- Font: 14px, white

---

## Hero Section

### Layout
- Centered (text-align: center)
- Padding top: ~100–120px
- Padding bottom: ~40–60px (before dashboard mockup)

### Elements (top to bottom)
1. **Badge pill** (optional): small tag with icon + text, rounded, border `--gray-200`, bg slightly lighter
2. **H1**: "Ship software peacefully" — very large (~5rem / 80px), white, Inter Tight, font-weight 700
3. **Subtitle**: 2 short lines, ~18px, color `--gray-600`, max-width ~600px centered
4. **CTA buttons**: flex row, centered, gap ~12px
   - Primary: purple pill button ("Deploy →")
   - Secondary: ghost/outline button ("Read Docs" or similar)
5. **Dashboard mockup**: large dark card/frame below buttons, full-width up to container
   - Shows a terminal/metrics UI with charts
   - Border: 1px `--gray-200`, border-radius ~8–12px
   - Has inner shadow: `--nested-canvas-shadow`

---

## Logo/Trust Bar

### Layout
- Thin section, ~64–80px height
- Background: slightly different from hero (secondaryBg or faint border top/bottom)
- Logos in a flex row, centered, grayscale/muted
- Companies visible: Dell, NVIDIA, and several others

---

## Feature Sections (repeating pattern)

Each section follows this structure:

### Layout variants
- **Text left, mockup right** (alternating in some sections)
- Padding: ~80–100px top/bottom
- 2-column grid: `grid-template-columns: 1fr 1fr` or `5fr 7fr`

### Text block (left column)
```
[LABEL TAG]          ← colored small text, e.g. "Deployments" in green
[H2 heading]         ← large, white, 2-3 lines
[description para]   ← gray body text, ~16–18px
[bullet list]        ← icon + short text items, ~14px, muted
[Learn more →]       ← text link, purple or gray
```

### Label tag style
- Small pill or just colored text
- Colors per section: green, blue, pink/purple, yellow, cyan
- Font: ~12–13px, letter-spacing slightly wider, font-weight 500

### UI Mockup (right column)
- Dark card with border `--gray-200`
- Border-radius: ~8–12px
- Padding: ~24px
- Box-shadow: `--nested-canvas-shadow`
- Shows screenshots of: deploy interface, networking graph, metrics dashboard, log viewer, git workflow

### Sections identified (top to bottom)
1. **"Deploy anything without the complexity"** — label: green "Deployments"
   - Bullets: dockerfile support, memory/CPU/GPU, custom domains
   - Right: Deploy panel UI mockup

2. **"Instant networking. Zero setup."** — label: blue "Networking"
   - Right: Networking graph visualization

3. **"Grow big without the growing pains"** — label: pink/purple "Scaling"
   - Right: Database/service config UI

4. **"Logs, metrics, and alerts in one place. Clarity without the chaos."** — label: yellow/cyan "Observability"
   - Background changes to a slightly different dark teal/green gradient
   - Right: Metrics and logs dashboard

5. **"Finally, a development workflow that actually flows."** — label: blue "Workflow"
   - Right: Two side-by-side UI panels (git/deploy flow)

---

## Section Background Variants
- Most sections: `#13111C`
- Observability section: slightly different gradient background (teal/dark green tint)
- Alternating subtle variations to break monotony

---

## Spacing Rhythm
- Base unit: 4px
- Section padding top/bottom: 80–100px (20–25 × 4px)
- Column gap: 48–64px
- Card padding: 24–32px
- Label margin-bottom: 12px
- H2 margin-bottom: 16–20px
- Description margin-bottom: 24–32px
- Bullet row gap: 12px

---

## Cards / UI Mockup Panels
- Background: `hsl(248, 21%, 13%)` (--gray-50) or `hsl(250, 21%, 11%)` (--secondaryBg)
- Border: 1px solid `hsl(246, 11%, 22%)` (--gray-200)
- Border-radius: 8–12px
- Shadow: `0 0 0 1px rgba(255,255,255,0.12), 0 2px 8px -2px rgba(0,0,0,0.25), 0 4px 16px -4px rgba(0,0,0,0.25)` (--nested-canvas-shadow)

---

## Footer
- Multi-column layout: Railway logo + 4–5 link columns
- Link columns: Products, Docs, Company, Legal (approx)
- Text: `--gray-600` for links, `--gray-500` for muted
- Bottom bar: copyright left, social icons right
- Background: same as page (`#13111C`)
- Border-top: 1px `--gray-200`

---

## Animations (from tokens)
- Transition easing: `cubic-bezier(0.455, 0.03, 0.515, 0.955)` (var: `--transition-easing`)
- Hover states on buttons and links
- Likely: scroll-triggered fade-ins on feature sections (AOS or similar)

---

## CSS Tokens (use verbatim)
All `--var` names from the user's provided token list must be used exactly as given in the generated HTML.
