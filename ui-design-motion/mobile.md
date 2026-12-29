# Mobile web and Expo

## Mobile web: feel installed

Match the symptom, then apply the one-line fix.

| Problem | Fix |
|---|---|
| Hover stuck after tap | `@media (hover: hover) and (pointer: fine)` |
| Gray flash on tap | `-webkit-tap-highlight-color: transparent` plus a real `:active` state |
| Wrong height | App shell `100dvh`; marketing hero `100svh` |
| Page zooms into input | Input font-size at least 16px. Never disable zoom |
| Laggy tap | `:active` / pointer-down feedback + `touch-action: manipulation` |
| Pull-to-refresh hijacks an app shell | `overscroll-behavior: none` on `html, body` only when that is the bug |
| Content under the notch | `viewport-fit=cover` + `env(safe-area-inset-*)` |
| Long-press selects button text | `user-select: none` on controls only, never on `body` |
| Carousel fights page scroll | `touch-action: pan-y` on a horizontal track |
| Status bar mismatch | `theme-color` per color scheme |

Baseline for a new mobile-facing web app:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, interactive-widget=resizes-content" />
```

```css
html { -webkit-tap-highlight-color: transparent; -webkit-text-size-adjust: 100%; }
input, textarea, select { font-size: 16px; }
button, a, [role="button"] { touch-action: manipulation; }
button, [role="button"] { user-select: none; -webkit-user-select: none; }
```

Device emulation is not a phone. Say which fixes still need hardware.

## Expo / React Native

Same frequency gate as web. Tab switches do not slide.

- Reanimated, not core `Animated`, for anything a finger touches
- Gestures: `Gesture.Pan()`, not `PanResponder`
- Never `setState` in a gesture or scroll handler. Shared values + `useAnimatedStyle`
- Reanimated 4: `scheduleOnRN` in `onEnd`, not per frame. Shared values via `.get()` / `.set()`
- Prefer platform pieces: native stack transitions, `presentation: 'formSheet'`, `NativeTabs`, `RefreshControl`
- Press: `scale: 0.97` in 100–150ms. Hit targets 44×44, `hitSlop` if the visual is smaller
- Springs for drag release. Timing for press. Never `Easing.in` on UI
- Haptics once per snap/commit, same frame as the visual, never the only feedback
- Install with `npx expo install`. Wrap the app in `GestureHandlerRootView`
- Judge feel in a release build on a slow device, not Expo Go

Reduced motion: keep opacity/color, drop translation, scale, and overshoot.
