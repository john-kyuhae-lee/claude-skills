# Color System

PostHog's colors are warm, not cold. The signature is the "yellow-gray" neutral scale.

## Brand Colors

| Name | Hex | Usage |
|------|-----|-------|
| Brand Blue | `#1D4AFF` | Data viz primary, links in docs |
| Brand Red/Orange | `#F54E00` | Primary accent (light mode), CTAs |
| Brand Yellow | `#F9BD2B` | Primary accent (dark mode) |
| Brand Key | `#000` (light) / `#fff` (dark) | Text, icons |

## Warm Gray Scale (PostHog 3000)

This is what makes PostHog look like PostHog. NOT cold grays. These have a yellow-green tint (70-78deg hue).

| Token | HSL | Usage |
|-------|-----|-------|
| `3000-25` | `hsl(75 14% 96.5%)` | Lightest surface |
| `3000-50` | `hsl(75 14% 95%)` | App background |
| `3000-100` | `hsl(70 16% 93%)` | Secondary surface |
| `3000-150` | `hsl(77 13% 89%)` | Tertiary surface |
| `3000-200` | `hsl(78 13% 85%)` | Primary border |
| `3000-300` | `hsl(72 8% 76%)` | Subtle dividers |
| `3000-400` | `hsl(69 8% 65%)` | Secondary border |
| `3000-500` | `hsl(67 8% 55%)` | Muted text |

## Cool Neutral Scale (Dark Mode Surfaces)

Dark mode uses blue-tinted neutrals (230-240deg hue), not the warm scale.

| Token | HSL |
|-------|-----|
| `cool-800` | `hsl(230 8% 20%)` |
| `cool-850` | `hsl(235 8% 15%)` |
| `cool-900` | `hsl(240 8% 10%)` |
| `cool-950` | `hsl(240 8% 8%)` |

## Semantic Colors

| Status | Color | Highlight (10% opacity) |
|--------|-------|------------------------|
| Danger | `#DB3707` | `rgb(219 55 7 / 10%)` |
| Warning | `#F7A501` | `rgb(247 165 1 / 10%)` |
| Success | `#388600` | `rgb(56 134 0 / 10%)` |

## Semantic Token Pattern

Use three layers, never raw hex in components:

```
Primitive → Semantic → Component-specific
#DB3707  → --danger → --danger-3000-button-border
```

### Background Tokens
```css
--bg-primary:           warm-gray-50     /* app background */
--bg-surface-primary:   white            /* cards, panels */
--bg-surface-secondary: warm-gray-100    /* nested surfaces */
--bg-surface-tertiary:  warm-gray-150    /* toolbars */
--bg-fill-input:        white            /* form inputs */
```

### Text Tokens
```css
--text-primary:   neutral-950    /* body text */
--text-secondary: neutral-750    /* secondary labels */
--text-tertiary:  neutral-600    /* hints, placeholders */
```

### Border Tokens
```css
--border-primary:   warm-gray-200    /* default borders */
--border-secondary: warm-gray-400    /* hover/focus borders */
```

## Rules

1. **Never use pure white (`#fff`) as a background.** Use warm-gray-50 (`hsl(75 14% 95%)`) or warm-gray-25.
2. **Never use cold grays** (`hsl(0 0% X%)` or `hsl(210 X% X%)`). Always use the warm-gray or cool-neutral scales.
3. **Use opacity over more colors.** For highlights, use `color-mix(in oklab, var(--color-black) 7.5%, transparent)` instead of defining new color tokens.
4. **Accent is orange in light mode, yellow in dark mode.** Never blue for primary actions.
5. **Data visualization uses the 15-color series** starting with `#1D4AFF` (blue), not the brand orange.
