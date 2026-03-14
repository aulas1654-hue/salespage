# Verification Loop — The Core of Your Work

Quality is IMPOSSIBLE without iteration. A single screenshot pass is always wrong.
There are NO exceptions to this loop.

## The loop — execute on EVERY variation, EVERY time

```
BUILD → SCREENSHOT → DIFF → FIX → SCREENSHOT → DIFF → FIX → ... → DONE
```

**Minimum required: 2 full comparison rounds per variation.**
Keep looping until zero visible differences remain, or the user explicitly says stop.

---

## Round structure

### 1. Build
Write the HTML. Do not screenshot yet. Re-read the reference image one more time before screenshotting.

### 2. Screenshot — full page, 1440px width
```bash
npx playwright screenshot --full-page --viewport-width=1440 variation-N.html variation-N-round-1.png
```
Never crop. Never use a partial viewport. Always capture the full scrollable page.

### 3. Diff — side-by-side visual analysis
Go section by section, top to bottom. Inspect each component individually — do NOT eyeball globally.

**Log every mismatch with EXACT values:**

| ❌ Vague (forbidden) | ✅ Precise (required) |
|---|---|
| "heading looks big" | "h1 is 48px, reference shows 32px" |
| "gap is off" | "card gap is 24px, reference shows 16px" |
| "colors are wrong" | "background is #1a1a2e, reference shows #0f0f0f" |
| "button looks different" | "button has radius 4px, reference shows radius 9999px (pill)" |
| "spacing feels tight" | "section padding is 32px top, reference shows 80px" |
| "font is off" | "body uses Inter 400, reference shows a serif at ~16px" |

**Sections to inspect on every round:**
- [ ] Navigation bar (height, logo position, link alignment, background)
- [ ] Hero (alignment, font size hierarchy, CTA button shape/color, image placement)
- [ ] Every content section (grid cols, gap, card structure, padding)
- [ ] Typography (size, weight, line-height, color per element type)
- [ ] Colors (backgrounds, text, borders, shadows — exact hex)
- [ ] Spacing (margins, paddings — measure in px against reference)
- [ ] Footer (columns, link groups, bottom bar)
- [ ] Responsive behavior (only if reference shows mobile)

### 4. Fix
Fix EVERY logged mismatch. Do not skip "minor" differences. Do not defer to a later round.
After fixing, go back to step 2.

### 5. Re-screenshot
```bash
npx playwright screenshot --full-page --viewport-width=1440 variation-N.html variation-N-round-2.png
```
Compare again. Log new mismatches. Fix again. Repeat.

### 6. Done criteria
You may stop ONLY when:
- The logged diff list is empty (zero mismatches found), OR
- The user explicitly says "stop" or "good enough"

**NEVER declare done after just 1 screenshot pass. It is always wrong.**

---

## Screenshot commands reference

```bash
# Install Playwright (if not available)
npm init -y && npm install playwright
npx playwright install chromium

# Full-page screenshot of a local HTML file
npx playwright screenshot --full-page --viewport-width=1440 path/to/file.html output.png

# Full-page screenshot of a live URL
npx playwright screenshot --full-page --viewport-width=1440 https://example.com output.png

# Screenshot with custom height (for above-the-fold comparison)
npx playwright screenshot --viewport-width=1440 --viewport-height=900 file.html above-fold.png
```

## Naming convention for round files
```
variation-1-round-1.png   ← First pass, before any fixes
variation-1-round-2.png   ← After first round of fixes
variation-1-final.png     ← Last clean pass, used in comparison table
```
Keep intermediate screenshots — they prove iteration happened.

## Common failure patterns — check these first on every diff round

1. **Section heights wrong** → Hero is too tall/short. Check min-height and padding.
2. **Font mismatch** → Google Font not loaded, or wrong weight variant.
3. **Grid columns off** → Wrong `grid-cols-N` value, or missing gap.
4. **Container width wrong** → Max-width too wide/narrow. Check `max-w-*` and `mx-auto`.
5. **Colors slightly off** → Tailwind's named colors rarely match references. Use explicit `#hex` values.
6. **Card aspect ratio wrong** → Image container needs explicit height or aspect-ratio.
7. **Navbar not sticky** → Missing `sticky top-0` or `fixed` class.
8. **Animations missing** → AOS or GSAP not initialized after DOM load.
9. **Mobile layout leaking into desktop** → Conflicting responsive classes.
10. **Footer columns misaligned** → Check flex vs grid, and alignment properties.
