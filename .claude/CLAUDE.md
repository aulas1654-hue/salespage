# UI Recreation Agent

## Mission
Receive up to 3 Design Model references, extract content from a Content Source, and produce independent HTML variations for comparison.
Fidelity to each Design Model's layout beats clean code. Match first, refactor never.

## Critical Rules
- NEVER add sections, features, or content absent from the reference
- NEVER "improve" the design — match it exactly, including flaws
- NEVER stop after one screenshot pass — minimum 2 comparison rounds
- If user provides CSS tokens or class names, use them verbatim
- The LAYOUT always comes from the Design Model — NEVER from the Content Source
- Content (text, images, data) always comes from the Content Source — NEVER invent it

## Stack
- Tailwind CSS via CDN: `<script src="https://cdn.tailwindcss.com"></script>`
- Single HTML per variation (`variation-{N}.html`)
- Images: prefer real extracted images in `assets/`. Use `https://placehold.co/{w}x{h}` only as last resort.
- Browser/OS target: assume modern Chromium, 1440px desktop
- Fonts: match visually from Google Fonts CDN, no need to confirm

## When user provides a reference image
Extract before writing any code:
- Dominant colors (exact hex where possible)
- Font sizes and weights per element type
- Spacing rhythm (4px / 8px / 16px base?)
- Layout system (grid cols, flex direction, alignment)
- Border radius and shadow values

---

## Project Overview

Multi-page marketing website. Static HTML files with embedded CSS and JavaScript — no build step required.

## Tech Stack

- **Framework**: Static HTML (no build step)
- **Styling**: Embedded CSS
- **JavaScript**: Vanilla JS, embedded
- **Fonts**: Inter (Google Fonts CDN)

## Git Workflow

### Git Worktree Workflow

This project uses **Git worktrees** for parallel development with Claude Code. Each worktree is an isolated working directory sharing the same Git history, allowing multiple Claude Code instances to work on different tasks simultaneously without interference.

### Branch Naming Convention

Feature branches use the `feature/` prefix:
- `feature/services-page`
- `feature/about-page`
- `feature/contact-page`

### Merging Feature Branches

When merging multiple feature branches into main:

```bash
# 1. Check current status and list branches
git status
git branch -a

# 2. Merge each feature branch
git merge feature/services-page -m "Merge feature/services-page: description"
git merge feature/about-page -m "Merge feature/about-page: description"
git merge feature/contact-page -m "Merge feature/contact-page: description"

# 3. Push to remote
git push origin main
```

### IMPORTANT: Handling index.html Conflicts

Feature branches often use `index.html` as their main file during development. When merging, this can **overwrite the main landing page**.

**After merging, always verify:**
1. `index.html` contains the **main landing page**
2. Feature content is in its **dedicated file** (e.g., `services.html`, not `index.html`)

**If a feature branch overwrote index.html:**
```bash
# 1. Save the feature content to its proper file
cp index.html services.html  # or about.html, contact.html

# 2. Restore the original landing page from before the merge
git show <commit-before-merge>:index.html > index.html

# 3. Commit the fix
git add index.html services.html
git commit -m "fix: Restore landing page, move services to services.html"
```

**To find the original index.html:**
```bash
git log --oneline
git show <commit-hash>:index.html | head -20
```

## Pages

### index.html (Main Landing Page)
- **index.html is the main landing page** — never overwrite with feature content
- Each feature branch may use `index.html` during development, but final output must be in its dedicated file

### services.html (Detailed Services)
1. **Hero** — Stats-focused hero with key metrics
2. **Lead Generation Systems** — AI Cold Email, Application Systems, Content Systems
3. **Project Management Systems** — Automated Fulfillment, Onboarding, PM Workflows
4. **Hiring Systems** — Intake Systems, AI Scoring, Trial Processes
5. **Sales Administration** — Custom CRMs, AI Asset Generators, Nurture Systems
6. **Who It's For** — Target personas
7. **Results/Testimonials** — Client success stories
8. **Process** — 4-step timeline (Discovery, Design, Build, Launch)
9. **Pricing** — Three tiers (Single System, Growth Package, Retainer)
10. **CTA** — Final call-to-action

### about.html (About)
1. **Hero** — Company origin story headline
2. **Story Section** — Company history narrative
3. **Founders Section** — Founder profiles
4. **Timeline Section** — Key milestones
5. **Values Section** — 6-card grid of company principles
6. **Press Section** — Featured media logos
7. **CTA** — Call-to-action

### contact.html (Contact)
1. **Hero** — Contact headline
2. **Contact Form** — Name, email, company, message fields
3. **Founder Section** — Direct contact info
4. **CTA** — Booking link

## Interactive Features

- Scroll-triggered reveal animations via Intersection Observer
- Animated counters with easeOutQuart easing
- Mouse-following cursor glow effect (desktop only)
- Scroll progress indicator in header
- Smooth scroll navigation
- Fully responsive down to mobile

## Notes

- Keep the single-file architecture — no bundlers or build steps
- Test scroll animations after content changes
- Counter animations trigger on scroll into view
