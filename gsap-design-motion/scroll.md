# Scroll-driven design motion

Register once:

```javascript
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);
```

Put ScrollTrigger on a top-level tween or timeline, never on a child tween inside a timeline.

## Choose the scroll behavior

| Designer intent | Config |
|---|---|
| Play when the block enters view | `toggleActions: "play none none none"` or `"play reverse play reverse"` |
| Tie motion to scrollbar (story, parallax) | `scrub: true` or `scrub: 0.6` for lag |
| Hold a section while content plays | `pin: true` and animate children, not the pinned node |
| Cards fade up as they appear | `ScrollTrigger.batch(".card", { onEnter: ... })` |
| Play once | `once: true` |

Do not combine `scrub` and `toggleActions` on the same trigger.

```javascript
gsap.from(".feature", {
  autoAlpha: 0,
  y: 32,
  duration: 0.7,
  scrollTrigger: {
    trigger: ".feature",
    start: "top 80%",
    toggleActions: "play none none none",
  },
});
```

```javascript
const tl = gsap.timeline({
  scrollTrigger: {
    trigger: ".story",
    start: "top top",
    end: "+=1800",
    scrub: 0.6,
    pin: true,
  },
});
tl.from(".story-title", { autoAlpha: 0, y: 24 }).from(".story-media", { scale: 1.08 }, "<");
```

## Horizontal gallery on vertical scroll

Pin the panel. Animate an inner track on `x` or `xPercent`. The horizontal tween must use `ease: "none"`. Nested triggers use `containerAnimation`.

## Mobile and refresh

- Prefer enter/leave fades on phones. Use long pins and fake horizontal scroll only if the brief needs them.
- After images, fonts, or async content change layout, call `ScrollTrigger.refresh()`.
- Create triggers top to bottom. If creation is async, set `refreshPriority`.
- Use `start: "clamp(top bottom)"` when triggers sit near page edges.
- Kill or revert triggers on route change.

## Performance

Pin only what must stick. Prefer `scrub` values around `0.4–1` on low-end phones. Do not attach a ScrollTrigger to every tiny decorative node.
