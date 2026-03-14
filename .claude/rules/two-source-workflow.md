# Two-Source Workflow — Design Model vs Content Source

When the user provides both a visual reference and a content site, they are TWO DIFFERENT things.

## Design Model (layout blueprint)
The screenshot, Figma, or site whose **structure, spacing, grid, typography, and visual patterns** you must replicate. This defines:
- Page layout (hero alignment, section grid, column ratios)
- Visual patterns (cards, visual blocks, label tags, separators)
- Spacing rhythm, font sizes, colors, borders
- Overall look and feel

## Content Source (text & image source)
The site or document whose **text, images, data, and branding** you extract and inject INTO the Design Model's layout. This provides:
- Headlines, body copy, CTAs
- Images (logos, photos, icons)
- Stats, testimonials, FAQs
- Brand colors (accent colors only — base theme comes from Design Model)

## Rules
1. **Layout = Design Model. Always.** Never adopt the Content Source's layout, grid, section structure, or visual patterns.
2. **Content = Content Source. Always.** Replace the Design Model's placeholder text/images with real content from the Content Source.
3. **When in doubt, ask.** If it's unclear which is the Design Model and which is the Content Source, ask before writing any code.

## Before writing any code, confirm understanding
State explicitly in your response:
```
Design Model: [name/URL] — I will follow THIS layout structure
Content Source: [name/URL] — I will extract content from HERE
```
If the user corrects you, adjust before proceeding.
