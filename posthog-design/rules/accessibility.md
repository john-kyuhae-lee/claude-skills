# Accessibility

PostHog treats accessibility as a design constraint, not a checklist.

## The `disabledReason` Pattern

This is PostHog's most distinctive accessibility contribution. Every disabled interactive element must explain WHY it's disabled.

```tsx
/* BAD: Silently disabled — user doesn't know why */
<Button disabled>Save</Button>

/* GOOD: Tooltip explains the reason */
<Button disabledReason="You need edit permissions to save">Save</Button>
```

Implementation:
- Uses `aria-disabled` instead of native `disabled` attribute
- Renders a tooltip with the reason on hover/focus
- Element remains focusable (keyboard users can discover the reason)
- Cursor shows `not-allowed`

## Focus Rings

```css
/* PostHog focus ring: 3px accent-colored ring */
box-shadow: 0 0 0 3px var(--highlight-75);
transition: box-shadow 0.1s ease-in-out;
```

- Focus rings must be visible in both light and dark mode
- Use `box-shadow`, not `outline` (works with border-radius)
- 3px width minimum for visibility

## Color Contrast

- Text on warm-gray backgrounds: minimum 4.5:1 ratio (AA)
- Text on colored backgrounds (buttons, tags): minimum 4.5:1
- Status colors (danger, warning, success) are chosen to meet AA on both light and dark backgrounds

## Rules

1. **Never use `disabled` without `disabledReason`.** Buttons should never be quietly disabled.
2. **All interactive elements must have visible focus indicators.** The 3px ring pattern.
3. **Use `aria-disabled` instead of native `disabled`** to keep elements focusable for keyboard/screen reader users.
4. **Color is never the only indicator.** Pair color with icons, text, or patterns for colorblind users.
5. **Test with keyboard only.** Every action must be reachable and executable without a mouse.
6. **Modals trap focus.** Tab cycles within the modal. Escape closes it.
