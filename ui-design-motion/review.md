# Reviewing motion that already exists

Pick the mode from the request. Do not ask the designer to name a mode.

| They say | Mode | Edits code? |
|---|---|---|
| Review this, does it feel right, can I ship | Review | No |
| Make the app feel better, audit the motion | Audit, write plans | Plans only |
| Feels static, what could animate | Find opportunities | No |
| Too much is moving, tone it down | Remove | Subtract only |
| Jumps when I click quickly, cannot close while opening | Interrupt | Yes |
| Stutters, janky, drops frames | Performance | Only if asked to fix |

If the problem could be bad, missing, or excess motion, ask that one question.

Whole-app cleanup order: remove, audit, find, interrupt, performance.

## Review bar

Block for: animation on keyboard/high-frequency actions, `ease-in` on UI, `scale(0)`, `transition: all`, UI duration over 300ms with no reason, popover origin at center, keyframes on interruptible UI, layout-property animation with an easy transform fix, missing reduced motion, ungated hover.

Approve only when those are clean.

Output a Before / After / Why table, then **Block** or **Approve**. Cite `file:line`.

## Find

Propose at most a few additions, each with exact values, and reject decorative motion on daily UI.

## Remove

Delete or shorten. Do not add new motion in this mode.

## Interrupt

Click twice fast, reverse mid-open, dismiss while entering. Fix jumps, restarts, and ignored input. Transitions or springs, start from the live value.

## Performance

Diagnose before `will-change`. Usual causes: layout properties, `transition: all`, main-thread animation during load, React state per frame, inherited CSS variables driving transforms, blur over 20px. 120Hz budget is 8ms. Verify on a mid-range phone when you can.
