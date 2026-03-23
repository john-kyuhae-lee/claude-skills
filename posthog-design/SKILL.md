---
name: posthog-design
description: Build web interfaces with PostHog's design aesthetic — warm grays, orange/yellow accents, borders-first depth, playful but professional tone. Use when building UI components, pages, or reviewing design quality. Triggers on frontend tasks involving React, HTML/CSS, Tailwind, or UI design.
metadata:
  author: jkl
  version: "1.0.0"
  argument-hint: <file-or-pattern>
---

# PostHog Design System

Build interfaces that feel like PostHog — warm, opinionated, developer-friendly, and polished without being precious.

## Design Philosophy

PostHog's design is distinctive because it breaks from cold, corporate SaaS aesthetics:

1. **Warm, not cold.** Backgrounds are warm gray (yellow-tinted), not blue-gray or pure white. This makes everything feel approachable and papery.
2. **Borders, not shadows.** Depth comes from 1px borders and a distinctive 3px bottom-only drop shadow. Not diffused box-shadows.
3. **Opinionated color.** Orange accent in light mode, yellow in dark mode. Not generic blue.
4. **Playful but professional.** Jokes in copy, hand-drawn illustrations, but the UI itself is clean and functional.
5. **Developer-first.** Dense information, no dumbing down, technical accuracy matters.

## When Building Components

1. Read the relevant rules in [rules/](rules/) for the specific area (color, typography, spacing, components, etc.)
2. Use the color tokens defined in [rules/color-system.md](rules/color-system.md)
3. Follow the component patterns in [rules/components.md](rules/components.md)
4. Check [rules/anti-patterns.md](rules/anti-patterns.md) before shipping

## When Reviewing Design

1. Check against [rules/](rules/) — one finding per rule violation
2. Output format: `file:line — rule-name — description of violation — suggested fix`
3. Prioritize: accessibility > usability > visual consistency > polish

## Core Rules

| Rule File | What It Covers |
|-----------|---------------|
| [color-system.md](rules/color-system.md) | Warm grays, accent colors, semantic tokens, dark mode |
| [typography.md](rules/typography.md) | Font stack, scale, weights, letter spacing |
| [spacing.md](rules/spacing.md) | 4px grid, padding, gaps, border radius |
| [depth.md](rules/depth.md) | Borders-first, shadow strategy, elevation |
| [components.md](rules/components.md) | Button/input/modal/table/tag/card patterns |
| [dark-mode.md](rules/dark-mode.md) | How colors swap, selector strategy |
| [motion.md](rules/motion.md) | Animation timing, transitions, effects |
| [tone.md](rules/tone.md) | Copy voice, microcopy, error messages |
| [anti-patterns.md](rules/anti-patterns.md) | Common mistakes that break the aesthetic |
| [accessibility.md](rules/accessibility.md) | disabledReason pattern, contrast, focus rings |
