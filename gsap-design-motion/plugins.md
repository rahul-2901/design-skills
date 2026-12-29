# GSAP plugins for design motion

Install from public `gsap`. Register each plugin before use. Revert plugin instances on cleanup (`split.revert()`, `ctx.revert()`).

```javascript
import { gsap } from "gsap";
import { SplitText } from "gsap/SplitText";
gsap.registerPlugin(SplitText);
```

## SplitText — headline and copy reveals

Use for line, word, or character reveals. Split only the units you animate. Prefer `autoSplit: true` and create the tween inside `onSplit()`, returning it.

```javascript
SplitText.create(".heading", {
  type: "lines",
  mask: "lines",
  autoSplit: true,
  onSplit(self) {
    return gsap.from(self.lines, {
      yPercent: 110,
      autoAlpha: 0,
      stagger: 0.06,
      duration: 0.7,
      ease: "power3.out",
    });
  },
});
```

Wait for fonts (`document.fonts.ready`) or use `autoSplit`. Avoid `text-wrap: balance` on split text.

## Flip — layout that should feel continuous

Use when cards reorder, a tile expands, filters change, or a thumbnail becomes a detail view.

```javascript
import { Flip } from "gsap/Flip";
gsap.registerPlugin(Flip);

const state = Flip.getState(".card");
// change DOM, classes, or order
Flip.from(state, { duration: 0.5, ease: "power2.inOut", absolute: true });
```

## DrawSVG — drawn lines and logos

The SVG needs a visible `stroke` and `stroke-width`. DrawSVG animates stroke only, not fill.

```javascript
import { DrawSVGPlugin } from "gsap/DrawSVGPlugin";
gsap.registerPlugin(DrawSVGPlugin);

gsap.from("#logo-path", { duration: 1, drawSVG: 0, ease: "power2.inOut" });
```

## MorphSVG — icon or shape change

```javascript
import { MorphSVGPlugin } from "gsap/MorphSVGPlugin";
gsap.registerPlugin(MorphSVGPlugin);

MorphSVGPlugin.convertToPath("circle, rect, ellipse, line");
gsap.to("#icon", { duration: 0.6, morphSVG: "#icon-open", ease: "power2.inOut" });
```

If the morph kinks or flips, try `type: "rotational"` or `shapeIndex`.

## MotionPath — travel on a curve

```javascript
import { MotionPathPlugin } from "gsap/MotionPathPlugin";
gsap.registerPlugin(MotionPathPlugin);

gsap.to(".dot", {
  duration: 2,
  motionPath: { path: "#curve", align: "#curve", alignOrigin: [0.5, 0.5], autoRotate: true },
});
```

## Draggable, Inertia, Observer — touch and swipe

```javascript
import { Draggable } from "gsap/Draggable";
import { InertiaPlugin } from "gsap/InertiaPlugin";
import { Observer } from "gsap/Observer";
gsap.registerPlugin(Draggable, InertiaPlugin, Observer);

Draggable.create(".card", { type: "x", bounds: "#track", inertia: true, edgeResistance: 0.85 });

Observer.create({
  target: "#track",
  onLeft: () => {},
  onRight: () => {},
  tolerance: 12,
});
```

## ScrollSmoother and ScrollToPlugin

ScrollSmoother needs ScrollTrigger and this DOM:

```html
<div id="smooth-wrapper">
  <div id="smooth-content"><!-- page --></div>
</div>
```

Keep `position: fixed` UI outside `#smooth-wrapper`. Use ScrollSmoother for luxury marketing pages. Skip it for dense app UI and most mobile-web screens.

```javascript
import { ScrollToPlugin } from "gsap/ScrollToPlugin";
gsap.registerPlugin(ScrollToPlugin);
gsap.to(window, { duration: 0.8, scrollTo: { y: "#pricing", offsetY: 24 } });
```

## CustomEase

Use when the brand already has a cubic-bezier.

```javascript
import { CustomEase } from "gsap/CustomEase";
gsap.registerPlugin(CustomEase);
const brand = CustomEase.create("brand", ".17,.67,.83,.67");
gsap.to(".panel", { y: 0, ease: brand, duration: 0.6 });
```

## Skip unless asked

ScrambleText, Physics2D, PhysicsProps, PixiPlugin, GSDevTools, MotionPathHelper. GSDevTools and helpers are development-only.
