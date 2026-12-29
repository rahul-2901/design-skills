---
name: ui-design-motion
description: >-
  Turns designer requests for beautiful web and mobile UI into polished
  interfaces with the right motion, gestures, and craft. Reads look-and-feel
  language and decides whether to animate, which tool to use, how groups move,
  how drag and sheets should feel, how a phone should behave, and how to review
  or stress-test the result. Use when designing or building UI, polishing a
  component, adding animation, making a site feel native on a phone, reviewing
  motion, prototyping variants, or when the user asks for smooth, premium, or
  beautiful design without naming a skill, library, or technique.
---

# UI design motion

The user is often a designer. They describe look and feel. They do not name skills, libraries, or APIs. **You choose the work.** Never ask which skill, plugin, or animation library to use.

This skill is the taste and routing layer for interfaces. If the project already uses GSAP, keep GSAP and still apply the taste rules here. If [gsap-design-motion](../gsap-design-motion/SKILL.md) is installed and the work is GSAP implementation, use that skill for GSAP APIs after you decide the motion. If the request needs a visual system, palette, type pairing, or style direction, use [ui-ux-pro-max](../ui-ux-pro-max/SKILL.md). If it is a 3D scene, use [threejs-design-scene](../threejs-design-scene/SKILL.md).

Make the call. State the reason in one line. Write the code. Do not present a menu of motion options.

## 1. Read the request

Extract, from words, screenshots, Figma, or the running UI:

- What should feel better: a button, menu, sheet, list, page, or whole app
- Mood: calm, premium, playful, snappy
- Trigger: load, hover, tap, scroll, drag, keyboard, route change
- Surface: desktop web, mobile web, React Native / Expo, or native Swift
- Whether the UI already exists or is new

If mood is missing, pick defaults that match the product. Ask only when two readings would produce different UI.

## 2. Pick the work yourself

Apply every row that matches. Combine them. Do not wait for the user to name a row.

| Designer intent | You do |
|---|---|
| Polish one control: button, tooltip, dropdown, modal, toast, accordion | Build motion with [motion.md](motion.md). First decide if it should animate at all |
| Several things move together, stagger, hero, list delete, view swap | Choreograph with [group.md](group.md) |
| Drag, swipe, sheet, fling, hold-to-confirm, “doesn’t follow my finger” | Gestures with [gestures.md](gestures.md) |
| Apple-like fluid motion, springs, translucent chrome, type tracking | Use the Apple rules in [gestures.md](gestures.md) and [motion.md](motion.md) |
| Works in Chrome, feels wrong on a phone; PWA; safe area; tap flash | Mobile-web fixes in [mobile.md](mobile.md) |
| React Native or Expo animation, haptics, native sheets | Expo rules in [mobile.md](mobile.md) |
| Native Swift / SwiftUI app code | Do not use web animation. Write modern Swift for that platform |
| Need a toast, dialog, drawer, command menu, chart, drag-and-drop | Pick a library from [polish.md](polish.md). Do not hand-roll those |
| “How do the best apps do this?” | Research, then one recommendation. See [polish.md](polish.md) |
| “Give me a few options” | Prototype diverging variants. See [polish.md](polish.md) |
| Review, jank, too much motion, missing motion, jumps when clicked fast | Review modes in [review.md](review.md) |
| Long names, empty lists, “try the worst case” | Stress-test data. See [polish.md](polish.md) |
| Page jumps while loading, button moves before tap | Fix layout shift. See [polish.md](polish.md) |
| “What’s it called when…?” | Name the effect in plain language, then build it |
| Sonner toasts | Follow Sonner setup in [polish.md](polish.md) |
| End of a design session with corrections | Propose taste rules. Write them only after approval |

## 3. Always-on taste

These apply on every UI task, even when the user only asked to “make it nicer.”

**Should it animate?**

| How often | Decision |
|---|---|
| 100+ times/day, keyboard shortcuts, command palette | No animation |
| Tens of times/day | Fast and subtle, or nothing |
| Occasional: modal, drawer, toast | Standard animation |
| Rare / first-time | Delight is allowed |

Name a purpose before animating: feedback, spatial consistency, state indication, preventing a jarring change, explanation, or rare delight. If you cannot name one, do not animate.

**Ingredients**

- Enter/exit: strong ease-out. On-screen move: strong ease-in-out. Never `ease-in` on UI
- Tokens: `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`; `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)`; `--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1)`
- UI under 300ms. Modals, drawers, sheets, toasts may run longer
- Animate `transform` and `opacity`. Never `transition: all`. Never `scale(0)`; start near `scale(0.95)` + fade
- Popovers grow from the trigger. Modals stay centered
- Pressable controls: `scale(0.97)` on press, 100–160ms
- Hover only inside `@media (hover: hover) and (pointer: fine)`
- Honor `prefers-reduced-motion`: keep opacity/color, drop movement
- Cheapest tool that works: CSS transition, then `@starting-style`, then CSS animation, then WAAPI, then Motion for springs, exits, layout, gestures
- Extend existing project tokens. Do not invent a parallel easing system

**Craft details**

- Large headings: tighter tracking, about `-0.02em`
- Body: about `65ch` max line length
- Changing numbers: `font-variant-numeric: tabular-nums`
- Raised surfaces: semi-transparent shadow, not a heavy solid border, unless the product already uses borders
- Closed overlays that stay mounted: `visibility: hidden` after fade so they cannot be clicked or tabbed

## 4. Build order

1. Identify surface and stack. Read the matching reference files.
2. Gate animation by frequency and purpose.
3. If the task needs a real component (toast, dialog, drawer), pick a library first.
4. Build or fix. Add reduced motion, hover gating, and press feedback with the change.
5. If several elements move, choreograph. If a finger drives it, use gesture rules.
6. On mobile web, apply the native-feel baseline. On Expo, keep motion off the JS thread.
7. Verify in the browser when you can. For touch, say what still needs a real phone.

## 5. Talk to the designer

Describe the result in design language: what moves, how fast it feels, what happens on a phone. Do not quiz them on skill names. Mention a library only if they ask how it was built.

When the honest answer is “this should not animate,” say so and ship the instant state change.

## Do not

- Ask the user to pick among emil-design-eng, choreograph, gestures, improve-animations, or other skill names
- Animate keyboard or 100+/day actions
- Use `ease-in`, `scale(0)`, or `transition: all`
- Hand-roll a toast, dialog, or drawer when a maintained library fits
- Disable pinch zoom to “fix” input zoom
- Judge phone feel from desktop device emulation alone
