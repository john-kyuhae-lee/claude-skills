# Component Patterns

PostHog's component library ("Lemon UI") has specific patterns that define the system's feel.

## Buttons (LemonButton)

### Types
- **primary**: Colored background (orange), colored border, 3px chrome depth. White text. Use for main actions.
- **secondary**: Transparent background, border, same depth mechanic. Use for secondary actions.
- **tertiary**: No border, no depth. On hover, 7.5% black overlay background. Use for subtle/inline actions. This is the DEFAULT.

### Sizes

| Size | Height | Font | Horizontal Padding |
|------|--------|------|--------------------|
| xxsmall | 20px | 0.6875rem | 4px |
| xsmall | 26px | 0.75rem | 6px |
| small | 33px | inherit | 8px |
| medium | 37px | 0.875rem | 12px |
| large | 49px | 1rem | 12px |

### States
- **Hover (primary/secondary)**: Button chrome lifts 0.5px (translateY). Physical feel.
- **Press**: Button chrome pushes down 0.5px.
- **Disabled**: `opacity: 0.65`, `cursor: not-allowed`. Uses `aria-disabled`, not native `disabled`.
- **Loading**: Icon replaced with spinner, button disabled.

### Side Actions
Buttons can have a split action — a secondary button attached to the right with a dropdown:
```tsx
<Button
    type="secondary"
    sideAction={{
        icon: <IconEllipsis />,
        dropdown: { overlay: <Menu /> },
        divider: true,
    }}
>
    Save
</Button>
```

## Inputs (LemonInput)

### Sizes

| Size | Height | Padding |
|------|--------|---------|
| xsmall | 24px | 2px 4px |
| small | 32px | 2px 4px |
| medium | 37px | 4px 8px |
| large | 48px | — |

### States
- **Default**: `border: 1px solid var(--border-primary)`
- **Hover/Focus**: `border-color: var(--border-secondary)` + focus ring `box-shadow: 0 0 0 3px var(--highlight-75)`
- **Danger**: `border-color: var(--danger)`

### Smart Type Behavior
- `type="search"`: Auto-adds search icon prefix, enables clear button, caps width at 240px
- `type="password"`: Auto-adds show/hide toggle
- `type="number"`: Uses `tabular-nums`

## Modals (LemonModal)

- Min width: `min(28rem, 100%)`
- Max width: 90%
- Max height: `calc(100vh - 60px - 2rem)`
- Border radius: 6px
- Shadow: `0px 16px 16px -16px rgb(0 0 0 / 35%)`
- Backdrop: `rgb(0 0 0 / 20%)` + `blur(5px)`
- Open animation: `scale(0.85) → scale(1)`, `opacity 0 → 1`, 200ms ease-out

### Compound Structure
```tsx
<Modal>
    <Modal.Header>Title</Modal.Header>
    <Modal.Content>Body</Modal.Content>
    <Modal.Footer>
        <Button onClick={close}>Cancel</Button>
        <Button type="primary" onClick={save}>Save</Button>
    </Modal.Footer>
</Modal>
```

### Unsaved Input UX
When `hasUnsavedInput` is true, clicking the backdrop doesn't close. The close button shakes and shows a tooltip: "You have unsaved input. Use the X button to close explicitly."

## Tags (LemonTag)

Colored border + text, transparent background. NOT filled badges.

| Type | Color |
|------|-------|
| primary | accent (orange/yellow) |
| warning | `#F7A501` |
| danger | `#DB3707` |
| success | `#388600` |
| muted | secondary text, surface bg |
| default | primary border, no fill |

Sizes: medium `padding: 2px 4px, font: 0.6875rem`, small `padding: 0 3px, font: 0.625rem`.

## Cards

- Border: 1px solid (default border color)
- Padding: 24px
- Border radius: 6px
- Hover: `box-shadow: var(--shadow-elevation-3000)` + `scale(1.01)`
- Focused: 2px border in accent color

## Tables

- Uppercase column headers with 0.075em letter spacing
- Row hover: subtle background fill
- Row ribbon: colored left-edge strip for status
- Embedded mode: removes outer border (for tables inside cards)
- Stealth mode: minimal styling for inline data

## Rules

1. **Default button type is tertiary**, not primary. Most buttons in a UI should be tertiary.
2. **One primary button per view.** Never two primary buttons side by side.
3. **Use `disabledReason` instead of `disabled`.** Every disabled button must explain WHY via tooltip.
4. **Tags are outlined, not filled.** Colored border + text, transparent background.
5. **Inputs are 37px tall by default** (medium). Match button height for inline pairing.
