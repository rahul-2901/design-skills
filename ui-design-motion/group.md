# Choreographing several moving parts

Use this when two or more elements move for the same event.

Good group motion cuts parts and runs the rest in parallel. Sequence only when order carries meaning.

## Rules

1. One entrance per container. If the panel slides in, its content is already there.
2. No stagger on high-frequency or keyboard UI: menus, command palettes, daily lists.
3. No metronome stagger. Vary delay, distance, and treatment by importance.
4. Motion never blocks clicks. Visible means usable.
5. Sequences must survive interruption.

## Cast

| Role | Treatment |
|---|---|
| Lead | Moves first, travels most |
| Support | Follows, smaller motion |
| Decoration | Fade only, or nothing |
| Static | Does not animate |

If two elements both want to be lead, the hierarchy is the problem.

## Relationships

- **Together** — same object or same moment. Default.
- **Overlap** — stagger when order has meaning and overlap would not look broken.
- **Sequence** — only when two rich states would fight, or one would pass through another.
- **Carry** — animate the parent; children ride along.

An item that leaves must stop taking space immediately so siblings close the gap while it fades. View swaps in one container are a crossfade, not wait-then-enter, unless both states are dense and the container resizes in both axes.

Product UI stagger: 30–80ms, total under ~300ms. Long lists stagger only the first handful. Marketing heroes may use 100–150ms steps.

Exits are simultaneous, shorter, and simpler. Do not reverse-stagger a close. Forward navigation and back navigation move opposite ways.

## Reduced motion

Drop delays and movement. Fade the group in together.

## Output

When you choreograph, include a short timeline: element, role, start, duration, motion, relationship. List what you refused to animate and why.
