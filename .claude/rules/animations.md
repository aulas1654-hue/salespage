---
paths:
  - "variation-*.html"
---

# Animation Detection via Live URL

Screenshots are static — they cannot capture motion, scroll effects, or 3D animations. When a **live URL** is provided alongside the screenshot, visit with Playwright to detect and recreate animations.

## Detection workflow (Playwright)

1. **Detect animation libraries:**
   ```js
   const libs = await page.evaluate(() => ({
     AOS: typeof AOS !== 'undefined',
     GSAP: typeof gsap !== 'undefined',
     ScrollTrigger: typeof ScrollTrigger !== 'undefined',
     Lottie: typeof lottie !== 'undefined',
     ThreeJS: typeof THREE !== 'undefined',
     FramerMotion: !!document.querySelector('[data-framer-appear-id]'),
   }));
   ```

2. **Extract CSS animations and transitions:**
   ```js
   const animations = await page.evaluate(() => {
     const results = [];
     for (const sheet of document.styleSheets) {
       try {
         for (const rule of sheet.cssRules) {
           if (rule instanceof CSSKeyframesRule)
             results.push({ name: rule.name, keyframes: rule.cssText });
           if (rule.style?.animation)
             results.push({ selector: rule.selectorText, animation: rule.style.animation });
           if (rule.style?.transition && rule.style.transition !== 'all 0s ease 0s')
             results.push({ selector: rule.selectorText, transition: rule.style.transition });
         }
       } catch(e) {}
     }
     return results;
   });
   ```

3. **Detect DOM animation attributes:**
   ```js
   const animatedEls = await page.evaluate(() => {
     const attrs = ['data-aos','data-scroll','data-animate','data-sal',
                    'data-aos-delay','data-aos-duration','data-speed'];
     return Array.from(document.querySelectorAll('*'))
       .filter(el => attrs.some(a => el.hasAttribute(a)))
       .map(el => ({
         tag: el.tagName, classes: el.className,
         animAttrs: Object.fromEntries(
           attrs.filter(a => el.hasAttribute(a)).map(a => [a, el.getAttribute(a)])
         )
       }));
   });
   ```

## What CAN be recreated
- CSS `@keyframes` and `animation` — copy exactly
- CSS `transition` (hover, focus) — copy exactly
- AOS (Animate On Scroll) — CDN + `data-aos` attributes
- Scroll-triggered fade/slide — `@keyframes` + Intersection Observer
- Simple parallax — `background-attachment: fixed` or lightweight JS
- Lottie animations — Lottie player + JSON file

## What CANNOT be recreated (warn the user)
- WebGL / Three.js complex 3D scenes
- Custom Canvas animations
- Physics-based animations (approximate with `cubic-bezier`)
- Animations dependent on real-time data

## Animation CDNs (include only when detected)
```html
<link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
<script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
<script>AOS.init();</script>

<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>

<script src="https://unpkg.com/@lottiefiles/lottie-player@latest/dist/lottie-player.js"></script>
```
