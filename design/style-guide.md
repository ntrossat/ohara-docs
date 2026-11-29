---
verified: 2026-11-29
---

# Style guide

The design tokens behind every Ohara screen. They are also available as CSS custom properties in [`tokens.css`](tokens.css).

## Color

Ohara has one light theme.

| Token | Value | Use |
|---|---|---|
| `--bg` | `#FFFFFF` | Page background |
| `--bg-2` | `#FFFFFF` | Panels and cards |
| `--tint` | `#FAFAFA` | Code blocks and quiet cards |
| `--soft` | `#F4F4F5` | The current menu item, avatars, and other small filled shapes |
| `--line` | `#E4E4E7` | Borders and dividers, always 1px |
| `--line-soft` | `#ECECEE` | The top bar's edge |
| `--line-strong` | `#D4D4D8` | Borders of inputs and secondary buttons |
| `--ink` | `#18181B` | Titles and primary text |
| `--text` | `#52525B` | Body text |
| `--muted` | `#63636B` | Secondary text, labels, inactive menu items |
| `--faint` | `#8A8A93` | Borders on hover, never small text |
| `--clay` | `#FF6B1A` | The orange accent: buttons, current state, focus |
| `--clay-hover` | `#FF8A45` | Primary buttons on hover |
| `--clay-soft` | `#FFE4D4` | Selected text and soft accent fills |
| `--clay-tint` | `#FFF5EE` | Blocks a change adds |
| `--clay-line` | `#FFD9C2` | Border of the blocks a change adds |
| `--clay-ink` | `#9A3412` | Text on `--clay-soft` |
| `--link` | `#C2410C` | Links in body text |
| `--on-clay` | `#18181B` | Text and icons on a clay fill |
| `--error` | `#B91C1C` | Error messages |

### Contrast

All text pairs meet WCAG AA:

| Text | Background | Ratio |
|---|---|---|
| `--ink` | `--bg` | 17.7:1 |
| `--text` | `--bg` | 7.7:1 |
| `--muted` | `--bg` | 6.0:1 |
| `--muted` | `--tint` | 5.7:1 |
| `--muted` | `--soft` | 5.4:1 |
| `--link` | `--bg` | 5.2:1 |
| `--error` | `--bg` | 6.5:1 |
| `--on-clay` | `--clay` | 6.2:1 |
| `--clay-ink` | `--clay-soft` | 6.0:1 |

`--clay` on `--bg` is 2.8:1 and `--faint` on `--bg` is 3.4:1: never use either for text.

## Typography

Two typefaces: Geist (`--sans`) for text and interface, and Geist Mono (`--mono`) for code and labels.

| Style | Font | Size | Weight | Line height | Letter spacing |
|---|---|---|---|---|---|
| H1 | Geist | 48px | 600 | 1.04 | -0.045em |
| Display (sign-in, setup) | Geist | 32px | 600 | 1.15 | -0.035em |
| H2 | Geist | 28px | 600 | 1.2 | -0.03em |
| H3 | Geist | 18px | 600 | 1.3 | -0.02em |
| Lead and quote | Geist | 19px | 400 | 1.6 | 0 |
| Body | Geist | 16px | 400 | 1.7 | 0 |
| UI | Geist | 14–15px | 400–600 | 1.5 | 0 |
| Code | Geist Mono | 14px | 400 | 1.7 | 0 |
| Label | Geist Mono | 13px | 400 | 1.5 | 0 |

- Labels are lowercase monospace, never all caps: `guidelines/`, `previous`, `copy`.
- Docs pages fill the space beside the menu, inside the page frame. The sign-in and setup card is at most 520px wide.
- Turn off ligatures in code (`font-variant-ligatures: none`) so `->` shows as typed.
- On a phone (under 860px), H1 is 36px, H2 is 24px, and the lead is 17px.

## Spacing

A 4px base. Use these steps: 4, 8, 12, 16, 20, 24, 32, 40, 48, 56, 64, 96.

| Context | Value |
|---|---|
| Space after the lead | 40px |
| Space before a quote | 20px |
| Space after a block (code, quote) | 40px |
| Page gutter, desktop | 64px |
| Page gutter, phone | 20px |
| Gap between menu items | 0 (8px vertical padding each) |

## Shapes

| Element | Radius |
|---|---|
| Chips | 999px (pill) |
| Cards | 16px |
| Panels, code blocks, page links | 14px |
| Buttons, menu items | 10px |
| Inline code | 6px |
| Dots and avatars | 50% |

- One shadow, `--shadow-card`, lifts cards: the sign-in and setup card, and a change to review. No gradients. Elsewhere, hierarchy comes from `--tint` and `--soft` surfaces and 1px `--line` borders.
- Clay dots mark state, such as a code block's language.

## Layout

| Region | Width |
|---|---|
| Top bar | full width, 72px tall (64px on a phone). Its logo and account line up with the page frame |
| Menu | 280px |
| Content | the rest of the page frame |
| Page frame | up to 1440px, centered in the window |

Under 860px, the menu moves behind a button in the top bar.

## Motion

Motion only answers an action: opening the menu, copying code. Keep it short (200ms, ease-out) and respect `prefers-reduced-motion`.

## Accessibility

- Touch targets are at least 44px.
- Every interactive element is a real `<a>`, `<button>`, or `<input>` with a `<label>`.
- Focus is a 2px `--clay` outline with a 2px offset.
- Icon-only buttons have an `aria-label`.

## Copy

- Sentence case everywhere.
- Buttons say exactly what happens: "Sign in with GitHub", "Create GitHub App", "Sign out".
- Errors say what went wrong and how to fix it, with no apology.
- Empty states invite an action: "Create a `README.md` at the root of the repository. It becomes this page once merged."
