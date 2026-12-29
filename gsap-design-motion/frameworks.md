# Framework setup

Create animation after the DOM exists. Scope selectors to a root. Revert on unmount.

## React / Next.js

```bash
npm install gsap @gsap/react
```

```javascript
import { useRef } from "react";
import { gsap } from "gsap";
import { useGSAP } from "@gsap/react";

gsap.registerPlugin(useGSAP);

export function Hero() {
  const root = useRef(null);

  useGSAP(
    () => {
      gsap.from(".hero-copy", { autoAlpha: 0, y: 24, stagger: 0.08 });
    },
    { scope: root }
  );

  return <section ref={root}>...</section>;
}
```

- Prefer `useGSAP` over `useEffect`.
- Pass `scope`.
- Wrap later event-handler tweens in `contextSafe`.
- Do not run GSAP during SSR.

If `@gsap/react` is not used:

```javascript
useEffect(() => {
  const ctx = gsap.context(() => {
    gsap.from(".hero-copy", { autoAlpha: 0, y: 24 });
  }, root);
  return () => ctx.revert();
}, []);
```

## Vue / Nuxt

Run GSAP in `onMounted`. Call `ctx.revert()` in `onUnmounted`. Pass the container to `gsap.context(fn, container)`.

## Svelte

Run GSAP in `onMount`. Return `() => ctx.revert()`. Bind the root with `bind:this`.

## Vanilla

Use a page root for selectors. On SPA navigation, revert the context and `ScrollTrigger.getAll().forEach((t) => t.kill())` if needed.
