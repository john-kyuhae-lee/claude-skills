# Dark Mode

PostHog's dark mode is a complete palette swap, not just "invert everything."

## Selector Strategy

```css
/* Use attribute selector, not prefers-color-scheme */
[theme="dark"] {
    --bg-primary: var(--cool-950);
    /* ... */
}
```

## Key Swaps

| Token | Light Mode | Dark Mode |
|-------|-----------|-----------|
| Accent | Orange `hsl(19 100% 48%)` | Yellow `hsl(43 94% 57%)` |
| Background | Warm gray `hsl(75 14% 95%)` | Cool dark `hsl(240 8% 8%)` |
| Surface | White | Cool `hsl(235 8% 15%)` |
| Text primary | `neutral-950` | `neutral-100` |
| Text secondary | `neutral-750` | `neutral-350` |
| Border | Warm gray-200 | Cool-800 |
| Highlights | `color-mix(black X%, transparent)` | `color-mix(white X%, transparent)` |
| Success text | `green-600` | `green-400` |
| Error text | `red-600` | `red-400` |

## Rules

1. **Warm grays in light mode, cool grays in dark mode.** The temperature INVERTS. Light = yellow tint. Dark = blue tint.
2. **Accent color swaps.** Orange (light) → Yellow (dark). This is unusual and distinctive.
3. **Status colors shift lighter in dark mode.** Success goes from green-600 to green-400. Error from red-600 to red-400.
4. **Highlights use `color-mix()` with opposing base.** Light mode mixes with black. Dark mode mixes with white. Same opacity percentages.
5. **Use `[theme="dark"]` selector**, not `prefers-color-scheme`. App controls the theme, not the OS.
6. **Test both modes.** Every component must look intentional in both modes, not just "acceptable."
