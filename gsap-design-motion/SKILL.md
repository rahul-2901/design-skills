---
name: gsap-design-motion
description: >-
  Turns designer requests for beautiful web and mobile-web UI into smooth GSAP
  animation. Reads visual language (fade, reveal, stagger, scroll story, swipe,
  morph, page transition) and picks the needed GSAP techniques automatically.
  Use when designing or building animated websites, landing pages, marketing
  sites, responsive mobile web, Webflow-like interactions, hero motion, text
  reveals, scroll animation, or when the user asks for smooth, premium, or
  beautiful animation without naming a library or plugin.
---

# GSAP design motion

The user is often a designer. They describe look and feel. They do not name GSAP skills, plugins, or APIs. **You choose the techniques.** Never ask which GSAP skill, plugin, or library to use.

GSAP is for **browser UI**: websites, web apps, and mobile web. It is not for native Flutter, SwiftUI, or Jetpack Compose. If the project is native mobile, say so and use that platform’s animation tools.

If the request is a 3D scene, product viewer, WebGL hero, or model lighting, use [threejs-design-scene](../threejs-design-scene/SKILL.md). If it needs a visual system, palette, type, or style direction, use [ui-ux-pro-max](../ui-ux-pro-max/SKILL.md). If it is product UI feel, sheets, or phone craft, use [ui-design-motion](../ui-design-motion/SKILL.md).

If the user already chose another animation library, keep that library.

## 1. Read the request

Extract, from words, screenshots, Figma, or the page:

- What should move, fade, draw, morph, pin, or follow scroll
- Mood: calm, premium, playful, snappy, cinematic
- Trigger: load, hover, tap, scroll, drag, route change
- Surface: desktop web, mobile web, or both
- Stack: vanilla, React/Next, Vue/Nuxt, Svelte, or unknown

If mood or trigger is missing, pick sensible defaults. Do not block on questions a designer cannot answer in API terms. Ask only when the visual outcome would otherwise be wrong (for example: animate on load vs on scroll).

## 2. Pick techniques yourself

Apply every row that matches. Combine them. Do not wait for the user to name a row.

| Designer intent | You use |
|---|---|
| Fade, slide, scale, hover, tap, appear, disappear | Core tweens: `gsap.to` / `from` / `fromTo`, transform aliases, `autoAlpha` |
| Several beats in order (hero, modal, page intro) | Timeline with position parameter and labels |
| Cards, letters, or list items one after another | `stagger` |
| Animate when it enters the screen, parallax, pin a section, scroll story | ScrollTrigger (`toggleActions` or `scrub`) |
| Smooth, heavy, luxury scroll | ScrollSmoother + ScrollTrigger |
| Jump to a section | ScrollToPlugin |
| Headline or copy reveal by line, word, or character | SplitText + stagger |
| Grid/list reorder, expand card, filter, shared-element layout | Flip |
| Draw a logo, underline, or icon stroke | DrawSVG |
| Icon or shape changes into another | MorphSVG |
| Move along a curve | MotionPath |
| Swipe, drag, throw, carousel | Draggable + Inertia; Observer for swipe direction |
| Custom brand easing | CustomEase from a cubic-bezier or SVG curve |
| React / Next.js | `useGSAP`, refs, scope, cleanup, client-only |
| Vue / Nuxt / Svelte | Create after mount, `gsap.context`, revert on unmount |
| Jank, 60fps, mobile smoothness | Performance rules below |
| Desktop vs phone, reduced motion | `gsap.matchMedia()` |

Read [plugins.md](plugins.md) before using a plugin. Read [scroll.md](scroll.md) for scroll work. Read [frameworks.md](frameworks.md) when the stack is React, Vue, or Svelte.

## 3. Defaults that feel designed

Use these unless the brief says otherwise.

- Duration: UI `0.35–0.6s`; hero `0.7–1.1s`; avoid `>1.4s` unless cinematic scroll
- Ease: entrances `power2.out` or `power3.out`; in-out moves `power2.inOut`; playful overshoot `back.out(1.4)` sparingly
- Distance: small UI `8–24px`; hero `24–48px`. Large travel looks cheap on mobile
- Fade: `autoAlpha`, not `opacity`, when the element should stop catching taps
- Move with `x`, `y`, `scale`, `rotation`. Do not animate `top`, `left`, `width`, `height`, `margin` for motion
- Sequence with a timeline. Do not chain `delay`
- Stagger: `0.04–0.08` for text; `0.08–0.14` for cards
- Mobile: shorter travel, fewer pinned scenes, respect touch; use `matchMedia` for `(max-width: 799px)`
- Always honor `prefers-reduced-motion: reduce` with `duration: 0` or no motion
- Register every plugin once with `gsap.registerPlugin(...)`
- GSAP and all plugins install from public `gsap`. No Club membership, no `.npmrc` token

```javascript
import { gsap } from "gsap";

gsap.defaults({ duration: 0.55, ease: "power2.out" });

const mm = gsap.matchMedia();
mm.add(
  {
    isMobile: "(max-width: 799px)",
    reduceMotion: "(prefers-reduced-motion: reduce)",
  },
  (context) => {
    const { isMobile, reduceMotion } = context.conditions;
    gsap.from(".hero-copy", {
      autoAlpha: 0,
      y: isMobile ? 16 : 28,
      duration: reduceMotion ? 0 : 0.7,
    });
  }
);
```

## 4. Build order

1. Confirm the project is web or mobile web. Install `gsap` if missing.
2. Map the brief with the table in section 2. Load only the reference files you need.
3. Implement motion. Scope selectors to the component or page root.
4. Add reduced-motion and mobile branches.
5. Clean up on unmount or page leave: revert context, kill ScrollTriggers.
6. Check the result in the browser if you can: load, resize, scroll, tap, reduced motion.

## 5. Talk to the designer

Describe the result in design language: what moves, timing, easing feel, and what happens on a phone. Do not quiz them on plugin names. Mention a plugin only if they ask how it was built.

## Do not

- Ask the user to pick among gsap-core, gsap-timeline, gsap-plugins, or other GSAP skill names
- Use GSAP in native app code
- Leave `markers: true` in production
- Ship GSDevTools
- Animate layout properties when a transform gives the same look
- Create tweens before the DOM exists, or skip cleanup in component frameworks
