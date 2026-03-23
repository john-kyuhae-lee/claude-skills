# Motion & Animation

PostHog's animations are subtle and functional. Nothing moves for decoration.

## Timing

| Context | Duration | Easing |
|---------|----------|--------|
| Focus ring | 100ms | ease-in-out |
| Modal open/close | 200ms | ease-out |
| Fade in | 400ms | ease-out |
| Overlay fade | 200ms | ease-out |
| Button press | instant | — |

## Named Animations

### Pulse Glow
```css
/* For attention-drawing elements (notifications, new features) */
@keyframes pulse-glow {
    0%, 100% { box-shadow: 0 0 0 0 var(--accent); }
    50% { box-shadow: 0 0 0 4px var(--accent / 30%); }
}
animation: pulse-glow 2s ease-in-out infinite;
```

### Shake
```css
/* For error feedback (wrong input, blocked action) */
@keyframes shake {
    0%, 100% { transform: translateX(0); }
    25% { transform: translateX(-3px); }
    50% { transform: translateX(3px); }
    75% { transform: translateX(-2px); }
}
animation: shake 0.5s ease-in-out;
```

### Fade Out Delayed
```css
/* For toast/notification auto-dismiss */
@keyframes fade-out-delayed {
    0%, 30% { opacity: 1; }
    100% { opacity: 0; }
}
animation: fade-out-delayed 5s ease-out forwards;
```

## Rules

1. **No decorative animations.** Every animation must serve a purpose: feedback, state transition, or attention.
2. **Transitions under 200ms** for interactive feedback (hover, focus, toggle).
3. **Use ease-out for entrances**, ease-in for exits.
4. **Modal entrance is scale(0.85) → scale(1)** with opacity fade. Not slide-in, not bounce.
5. **Button hover/press uses translateY**, not scale or color change alone. Physical feel.
6. **Respect `prefers-reduced-motion`.** Disable animations when the user requests it.
