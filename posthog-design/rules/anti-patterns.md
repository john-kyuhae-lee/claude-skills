# Anti-Patterns

Things that break the PostHog aesthetic. If you see these, fix them.

## 1. Cold Gray Backgrounds

```css
/* BAD */
background: #f5f5f5;           /* Pure gray, feels corporate */
background: hsl(210 10% 96%);  /* Blue-tinted gray, feels cold */

/* GOOD */
background: hsl(75 14% 95%);   /* PostHog warm gray */
```

## 2. Diffused Box Shadows

```css
/* BAD — generic SaaS shadow */
box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
box-shadow: 0 1px 3px rgba(0,0,0,0.12), 0 1px 2px rgba(0,0,0,0.24);

/* GOOD — PostHog hard bottom shadow */
box-shadow: 0 3px 0 var(--border-color);
```

## 3. Blue Primary Buttons

```css
/* BAD — every SaaS ever */
background: #3B82F6;  /* Blue */
background: #6366F1;  /* Indigo */

/* GOOD — PostHog orange */
background: #F54E00;
```

## 4. Generic Disabled States

```tsx
/* BAD — why is this disabled? */
<Button disabled>Save</Button>

/* GOOD — explains the reason */
<Button disabledReason="Connect a data source first">Save</Button>
```

## 5. Filled Tags/Badges

```css
/* BAD — filled background */
background: #EF4444;
color: white;

/* GOOD — outlined with color */
border: 1px solid #DB3707;
color: #DB3707;
background: transparent;
```

## 6. 16px Body Text in Product UI

```css
/* BAD — too large for data-dense interfaces */
font-size: 16px;

/* GOOD — PostHog product base */
font-size: 14px;
```

## 7. Loose Letter Spacing on Headings

```css
/* BAD — default or positive letter spacing */
letter-spacing: normal;
letter-spacing: 0.05em;

/* GOOD — tight editorial feel */
letter-spacing: -0.01em;  /* h1, h2 */
letter-spacing: -0.02em;  /* h3, h4, h5 */
```

## 8. Slide-In Modal Animations

```css
/* BAD — drawer-style slide */
transform: translateX(100%);
transition: transform 0.3s;

/* GOOD — PostHog scale-up */
transform: scale(0.85);
opacity: 0;
transition: all 200ms ease-out;
```

## 9. Shadow Stacking

```css
/* BAD — multiple shadow layers */
box-shadow:
    0 1px 2px rgba(0,0,0,0.04),
    0 4px 8px rgba(0,0,0,0.06),
    0 12px 24px rgba(0,0,0,0.04);

/* GOOD — one shadow or none */
box-shadow: 0 3px 0 var(--border-color);
```

## 10. Corporate Microcopy

```
BAD:  "Operation completed successfully."
BAD:  "An unexpected error has occurred. Please contact support."
GOOD: "Dashboard saved"
GOOD: "Couldn't load your data. Check your connection and try again."
```
