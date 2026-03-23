# Typography

PostHog uses tight letter spacing on headings and a custom body weight (475) that sits between regular and medium.

## Font Stack

| Context | Fonts |
|---------|-------|
| Marketing headings | Matter SQ (variable), then system sans |
| Marketing body | Matter SQ at weight 475 |
| Product body | `-apple-system, BlinkMacSystemFont, Inter, Segoe UI, Roboto, Helvetica Neue, sans-serif` |
| Product headings/buttons | MatterSQ, then system sans |
| Monospace | `ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, monospace` |

## Type Scale (Marketing)

| Element | Size | Weight | Letter Spacing | Line Height |
|---------|------|--------|----------------|-------------|
| h1 | 64px | Bold | -1% | 100% |
| h2 | 48px | Bold | -1% | 120% |
| h3 | 30px | Bold | -2% | 140% |
| h4 | 24px | Bold | -2% | — |
| h5 | 20px | Semibold | -2% | — |
| h6 | 16px | Semibold | 0 | — |
| p (hero) | 20px | Semibold | -1% | 125% |
| p | 17px | 475 | 0 | 175% |
| p (small) | 15px | 475 | 0 | 150% |

## Type Scale (Product)

| Element | Size | Weight | Font |
|---------|------|--------|------|
| h1 | 1.75rem (24.5px) | 500 | title font |
| h2 | 1.3125rem (18.375px) | 500 | title font |
| h3 | 1rem (14px) | 500 | title font |
| h5 | 0.6875rem (9.625px) | 600, uppercase, `letter-spacing: 0.075em` | title font |
| Base | 14px | 400 | system sans |

## Rules

1. **Negative letter spacing on all headings.** -1% to -2%. This is what gives PostHog headings their editorial tightness.
2. **Never use font-weight 400 (regular) for headings.** Minimum 500 (medium).
3. **Body text in product UI is 14px base.** Not 16px. PostHog is information-dense.
4. **Use tabular-nums for numbers** in data displays, tables, and inputs: `font-variant-numeric: tabular-nums`.
5. **Uppercase + letter-spacing 0.075em** for small labels and column headers (the h5 pattern).
