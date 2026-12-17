# ENGEL AGENCY — Design System

This document defines the visual language. All production pages must reproduce these tokens and patterns exactly.

## Colour Palette

| Token | Hex | Usage |
|---|---|---|
| `--c-black` | `#08090D` | Primary dark surface, footer, hero overlays |
| `--c-charcoal` | `#17171C` | Body text |
| `--c-surface` | `#202027` | Dark section surfaces |
| `--c-magenta` | `#F329A7` | Accent, interactive elements, emphasis |
| `--c-white` | `#FFFFFF` | Primary background |
| `--c-offwhite` | `#F8F7F9` | Alternate section background |
| `--c-lightgrey` | `#F0EFF2` | Subtle backgrounds, inputs |
| `--c-grey` | `#73717A` | Secondary text |
| `--c-border` | `#E4E2E8` | Dividers, input borders |

Magenta is used **strategically** — never as a dominant background. The website is predominantly white/dark with magenta accents.

## Typography

- **Display font:** Cormorant Garamond (elegant editorial serif) — headings, hero titles, numerals.
- **Body font:** Inter (modern sans-serif) — body text, UI, forms.

Scale is defined in `variables.css` (`--fs-xs` through `--fs-5xl`). All headings use `clamp()` for fluid sizing.

## Spacing

8-point grid: `--sp-1` (4px) through `--sp-32` (128px). Section vertical padding uses `clamp(3.5rem, 8vw, 6rem)`.

## Buttons

- `.btn--primary` — magenta background, white text, soft magenta shadow
- `.btn--dark` — black background, white text
- `.btn--outline` — transparent with dark border
- `.btn--outline-light` — transparent with white border (on dark surfaces)
- `.btn--ghost` — text-only
- Sizes: `.btn--sm`, default, `.btn--lg`, `.btn--block`
- All buttons have `border-radius: 4px`, uppercase labels, `letter-spacing: 0.08em`

## Forms

- Inputs: 1.5px border, `--r-md` radius, magenta focus ring (`box-shadow: 0 0 0 3px var(--c-magenta-soft)`)
- Labels: 14px semibold, required asterisk in magenta
- Error state: red border + red message, toggled via `.has-error` on `.form-field`
- Choice controls (checkbox/radio): custom styled, magenta when checked, full-row highlight

## Cards

- Border: 1px `--c-border`, radius `--r-lg`
- Hover: `translateY(-4px)` + shadow, image zooms `scale(1.06)`
- Service cards: 16:10 image ratio, badge overlay, body padding `--sp-6`

## Navigation

- Fixed header, `--header-h` = 84px desktop / 72px mobile
- Transparent → solid on scroll (`.is-scrolled`)
- Dropdowns: white panel, `--r-lg` radius, shadow, 8px translateY animation
- Mobile: full-screen slide-in panel with accordion sub-nav

## Breakpoints

- `1100px` — footer grid collapses, steps go 2-col
- `960px` — primary nav hidden, mobile toggle shown
- `900px` — grids reduce to 2 columns
- `700px` — forms stack to 1 column
- `600px` — grids stack to 1 column

## Animations

- `--ease-out` for most transitions
- `--dur-base` (250ms) for hover/focus
- `--dur-slower` (700ms) for scroll reveal
- Respects `prefers-reduced-motion` — all animations disabled

## Image Treatments

- `.img-ratio-16-9`, `.img-ratio-4-3`, `.img-ratio-1-1` — aspect-ratio wrappers with `--r-lg` radius
- `.img-figure__caption` — semi-transparent bottom-left caption for representative imagery