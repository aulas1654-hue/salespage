---
paths:
  - "variation-*.html"
---

# Links & Interactivity

## What MUST work in the generated HTML
- **External URLs**: All `<a href>` pointing to real URLs from the Content Source (WhatsApp, social, blog, Calendly, etc.)
- **Anchor navigation**: `#section-id` links — generate matching IDs on target sections
- **Email links**: `mailto:email@domain.com`
- **Phone links**: `tel:+5511999999999`
- **WhatsApp links**: `https://wa.me/NUMBER?text=...`
- **External form services**: Typeform, Calendly, Google Forms, JotForm — preserve exact URL

## What CANNOT work in static HTML (warn the user)
- Forms POSTing to the original site's API — CORS, auth tokens
- Login/auth flows — requires backend
- Dynamic content — search, filters, carts
- Chat widgets with proprietary API keys

## Form strategy
1. Content Source links to external form service → link CTA button directly to that URL
2. Content Source has simple contact form → recreate HTML visually, use fallback (`mailto:` or WhatsApp on submit), warn user
3. User provides Formspree / Netlify Forms → wire it up

## NEVER use `href="#"` on any link
Every `<a>` and `<button>` must point to a real destination.
