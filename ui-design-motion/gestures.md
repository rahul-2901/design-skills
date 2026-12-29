# Gestures and fluid motion

Use this for drag, swipe, sheets, fling, hold, and Apple-like physical motion.

## Build or borrow

A production bottom sheet needs momentum, overlay tied to drag, velocity dismiss, focus trap, and Escape. Default to Base UI Drawer. Keep Vaul if the project already uses it. Hand-roll only custom cards or interactions no library covers.

## Two phases

**Finger down:** 1:1 tracking. No easing, duration, or spring. Write `transform` on the dragged element. Do not drive children through a parent CSS variable. Do not `setState` on every move. Rubber-band past edges (`dragElastic` ~0.2).

**Finger up:** spring seeded with release velocity. Dismiss on distance **or** flick. A flick back cancels. `pointercancel` returns to rest. Snap-back is fast. Dismiss off the viewport, not one card-width. Bounce only after a momentum release.

Catch the element mid-close. Never use keyframes on gesture-driven UI. On pointer down, start from the live on-screen transform.

Linked values (overlay opacity, background scale) come from drag progress, not a second animation.

## Sheets

Full-width edge sheet: `cubic-bezier(0.32, 0.72, 0, 1)` over 500ms. Small floating drawer: ~200ms. No transition while swiping. Mark inner controls so they do not start a drag.

Dismiss along the same axis the element entered.

## Hold

Hold fill is `linear`. Release is fast ease-out. Sliding off cancels.

## Touch

Hit targets at least 44×44. Set `touch-action` for the drag axis. Test on a real phone.

## Apple fluid defaults

- Feedback on pointer-down, not release
- Springs for anything a finger can grab. Default UI spring: no bounce. Bounce only after momentum
- Enter and exit on the same path
- Soft boundaries, not hard stops
- Translucent bars with `backdrop-filter`; content scrolls underneath
- Large type: tighter tracking and leading

## Reduced motion

Tracking stays, because the user is producing it. Drop bounce, fling flourish, and decorative motion around the gesture.
