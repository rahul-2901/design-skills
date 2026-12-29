# Libraries, research, prototypes, and QA

## Pick a library

Check `package.json` first. Keep a listed library if it is already installed. Recommend one choice.

| Need | Library |
|---|---|
| Dialog, popover, menu, select | Base UI |
| Command menu | cmdk |
| Toasts | Sonner |
| Drawer / bottom sheet | Base UI Drawer |
| OTP input | input-otp |
| Springs, layout, exit, gestures | Motion (`motion`) |
| Animated numbers | NumberFlow |
| Drag and drop | dnd kit |
| Long lists | Virtuoso |
| Charts | Recharts; Liveline for live streams |
| App state | zustand |
| Conditional classes | clsx; cva for real variants |
| Theme without flash | next-themes |

A hover or fade does not need Motion. CSS is enough.

## Sonner

Mount one `<Toaster />` at the root. Call `toast()` from client code. Duplicates usually mean two Toasters or Strict Mode effects. Tailwind classes need `!important` or headless `toast.custom()`. Set `theme="system"` or the resolved theme. `toast.promise` for loading → success.

## Research

Turn the request into one decision. Open real products. Measure, do not recall. End with one recommendation, exact values, and what to skip. Do not change project code during research.

## Prototype

Build 3 genuinely different directions behind an instant picker. Do not touch production until the user picks. Variants diverge on layout, density, personality, motion, or interaction — not three tints of one idea. No lorem ipsum.

## Break UI

Feed plausible worst-case data: long names, long emails, one-letter names, empty lists, count of 1, missing fields, emoji, non-Latin text. Report before fixing unless asked. Common CSS fixes: `flex-shrink: 0` on avatars, `min-width: 0` on text columns, `overflow-wrap: anywhere` on emails, `Intl.PluralRules`, tabular numbers.

## Layout shift

Fix the cause: reserved space, image dimensions, font fallback metrics, fixed-width numbers, skeletons the same size as content. Do not hide or fade the jump. User-initiated expansion is not a shift. Test slow, cold cache, phone and desktop widths.

## Learn taste

At the end of a session, collect the user’s design corrections. Propose rules with a why. Write `DESIGN.md` or a lint check only after they approve. Never invent taste they did not express.
