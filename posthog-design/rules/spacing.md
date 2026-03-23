# Spacing & Layout

## Base Unit

4px (0.25rem). All spacing is a multiple of 4px.

## Scale

| Token | Value | Common Usage |
|-------|-------|-------------|
| 1 | 4px | Tight gaps between inline elements |
| 2 | 8px | Default gap, input padding, icon spacing |
| 3 | 12px | Button horizontal padding (small) |
| 4 | 16px | Section padding, modal content padding |
| 6 | 24px | Card padding, generous spacing |
| 8 | 32px | Section gaps |

## Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| `--radius-sm` | 4px (0.25rem) | Tags, small elements |
| `--radius` | 6px (0.375rem) | Buttons, inputs, cards (DEFAULT) |
| `--radius-lg` | 10px (0.625rem) | Popovers, menus, modals |
| `full` | 9999px | Avatars, pills, circular elements |

## Breakpoints

| Name | Value |
|------|-------|
| sm | 576px |
| md | 768px |
| lg | 992px |
| xl | 1200px |
| 2xl | 1600px |

## Rules

1. **Default gap is 8px** (`gap-2`). When in doubt, use 8px.
2. **Card padding is 24px** (`p-6`). Not 16px, not 32px.
3. **Border radius is 6px for everything** except tags (4px), popovers (10px), and avatars (full).
4. **Use container queries (`@container`) for component-level responsiveness**, not viewport media queries. Components should adapt to their container width, not the screen width.
5. **Never use odd pixel values** (5px, 7px, 13px). Stick to the 4px grid.
