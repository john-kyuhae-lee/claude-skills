# Depth & Elevation

PostHog uses borders for structure, not shadows. This is a conscious rejection of the "everything floats" trend.

## Strategy: Borders First

- **Default depth**: 1px solid border. That's it.
- **Elevated elements** (toasts, dropdown menus): 1px border + the signature bottom shadow.
- **Modals**: Border + directional shadow underneath.

## The Signature Shadow

```css
/* The PostHog 3000 elevation shadow — a hard 3px bottom-only line */
box-shadow: 0 3px 0 var(--border-color);
```

This is NOT a diffused shadow. It's a hard pixel line directly below the element. It feels tangible and physical, like a card sitting on a surface with a visible edge.

## Elevation Levels

| Level | Treatment | Usage |
|-------|-----------|-------|
| 0 (flush) | No border, no shadow | Inline text, flat content |
| 1 (surface) | 1px border | Cards, panels, inputs |
| 2 (elevated) | 1px border + 3px bottom shadow | Toasts, dropdowns, popovers |
| 3 (overlay) | 1px bold border + directional shadow | Modals |

## Modal Shadow

```css
/* Directional shadow that falls downward from the modal */
box-shadow: 0px 16px 16px -16px rgb(0 0 0 / 35%);
```

## Backdrop

```css
/* Modal backdrop */
background: rgb(0 0 0 / 20%);
backdrop-filter: blur(5px);
```

## Button Chrome (3D Effect)

Primary and secondary buttons use a pseudo-element system for a physical "press" feel:

```css
/* ::after creates a colored fill with a frame shadow underneath */
box-shadow: 0 calc(3px - var(--button-depth)) 0 -1px var(--frame-bg);

/* Hover: button lifts slightly */
--button-depth: -0.5px;

/* Press: button pushes down */
--button-depth: 0.5px;
```

## Rules

1. **Never use diffused box-shadows** like `0 4px 12px rgba(0,0,0,0.15)`. Use the hard 3px bottom shadow or no shadow at all.
2. **Borders are always 1px.** Never 2px except for focused/selected states.
3. **Disabled elements use opacity 0.65**, not grayed-out colors.
4. **Card hover**: `box-shadow: var(--shadow-elevation-3000)` + `scale(1.01)`. Subtle lift, not dramatic.
5. **No shadow stacking.** One shadow layer max. PostHog's depth system is deliberately flat.
