# Building one piece of UI motion

Use this when polishing a single control or adding one animation.

## Sequence

1. Frequency gate. Keyboard and 100+/day: stop, no animation.
2. Name the purpose.
3. Pick the cheapest tool.
4. Animate transform/opacity.
5. Pick curve and duration from the tables. Use project tokens if they exist.
6. Make enter/exit interruptible. Exit slightly faster than enter. Exit along the same path as enter.
7. Ship reduced motion and hover gating with the change.

## Durations

| Element | Duration |
|---|---|
| Press | 100–160ms |
| Tooltip, small popover | 125–200ms |
| Dropdown, select | 150–250ms |
| Modal, drawer | 200–500ms |
| Toast | 400ms `ease`; 200–250ms for frequent confirms like Saved |
| Marketing | May be longer |

## Springs

Use a spring for drag release, interruptible gesture motion, or decorative mouse tracking:

```js
{ type: "spring", duration: 0.5, bounce: 0.2 }
```

Keep bounce at 0.1–0.3. Most UI gets no bounce. Bounce belongs after a flick, not after a menu fade.

## Recipes

Define the easing tokens in the same answer if the codebase lacks them.

**Press**

```css
.button { transition: transform 160ms var(--ease-out); }
.button:active { transform: scale(0.97); }
```

**Popover / dropdown / tooltip** — origin at the trigger, start at `scale(0.95)` + opacity 0, 150–200ms (tooltip 125ms). After the first tooltip in a toolbar, later ones open instantly.

**Modal** — centered origin, `scale(0.96)` + fade, ~250ms. Fade the backdrop with it.

**Drawer** — `translateY(100%)` to hide, 500ms `var(--ease-drawer)` for a full-width edge sheet. Small floating drawers ~200ms.

**Toast** — `@starting-style` from `translateY(100%)`. Use transitions, not keyframes, so stacked toasts can retarget.

**Accordion** — measured height + opacity, ~200ms. This is a layout exception; keep it short.

**Hold to confirm** — fill with `linear` over ~2s; snap back in 200ms ease-out. Fire from a timer, not `transitionend`. Cancel if the finger slides off.

**Tab indicator** — duplicate the tab list, clip the active copy, animate `clip-path`.

**Crossfade that looks doubled** — `filter: blur(2px)` during the swap. Keep blur under 20px.

## Interruptibility

Anything toggled, stacked, or dragged uses transitions or springs. Keyframes restart from zero. A closed overlay needs `visibility: hidden` so it cannot catch clicks.

## Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  .element { animation-name: fade; }
}
@keyframes fade { from { opacity: 0; } }
```

Gentler, not zero. Keep comprehension fades.

## Feel check

If feel cannot be judged from code, say so: slow it 2–5×, step frame by frame, test gestures on a phone.
