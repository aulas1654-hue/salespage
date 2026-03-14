---
paths:
  - "content.md"
  - "assets/**"
---

# Content & Image Extraction from Websites

## For JavaScript-rendered sites (SPAs)
WebFetch alone will NOT capture content from SPAs (React, Next.js, Vue, etc.). Use Playwright:

1. **Text extraction**:
   ```js
   await page.evaluate(() => document.body.innerText);
   // or targeted: document.querySelectorAll('h1, h2, p, li')
   ```

2. **Image extraction** (priority order):
   - **Priority 1 — DOM inspection**: Extract `img[src]`, `img[data-src]`, `source[srcset]`, CSS `background-image` URLs via Playwright
   - **Priority 2 — Network intercept**: Monitor network requests for image files during page load
   - **Priority 3 — Download locally**: Save extracted images to `assets/` folder
   - **Priority 4 — Placeholder (last resort)**: Use `placehold.co` only if extraction fails. WARN the user: "Could not extract image for [element]. Using placeholder."

3. **Link extraction**:
   ```js
   const links = await page.evaluate(() => {
     return Array.from(document.querySelectorAll('a[href]')).map(a => ({
       text: a.innerText.trim(),
       href: a.href,
       isExternal: !a.href.includes(location.hostname)
     }));
   });
   ```

4. **Form extraction**:
   ```js
   const forms = await page.evaluate(() => {
     return Array.from(document.querySelectorAll('form')).map(f => ({
       action: f.action,
       method: f.method,
       fields: Array.from(f.querySelectorAll('input, select, textarea')).map(i => ({
         type: i.type, name: i.name, placeholder: i.placeholder
       }))
     }));
   });
   ```

5. **PDF as backup**: Generate a full-page PDF for content reference when DOM extraction is incomplete.

## Downloading images
```bash
mkdir -p assets
curl -o assets/logo.png "https://example.com/logo.png"
curl -o assets/photo-1.jpg "https://example.com/photo1.jpg"
```
Reference in HTML as `src="assets/logo.png"` instead of external URLs.

## What to save in `content.md`
```markdown
## Text (by section)
### Hero
headline: ...
subtitle: ...
### Features
...

## Images
- logo: assets/logo.png
- founder-1: assets/founder-1.jpg
...

## Links
- Primary CTA: https://wa.me/5511999999999?text=...
- Instagram: https://instagram.com/brand
- Blog: https://brand.dev/blog
- Calendly: https://calendly.com/brand/30min
...

## Forms
- Contact form: action=https://formspree.io/xxx, fields=[name, email, message]
```
