# Design tokens and looks (apps/web/src/index.css)

## Contents
- The three looks of the app
- Colour tokens
- Utilities (glass, gold-gel…)
- Type
- Desk-only classes
- Adding CSS

## The three looks

| Look | When | How it is switched |
|---|---|---|
| **Phone** (default) | every phone, the Usta app, Admin/VIEWER on any screen | nothing: `@theme` in `index.css`. Near-black granite, blurred stone photo behind (`body::before`), frosted glass, gold. |
| **Desk, dark blue** | OWNER or KEEPER on a computer | `KeeperDeskLayout` / `BossDeskLayout` put `keeper-desk` (and `boss-desk`) on `<html>`; the tokens are re-mapped to navy and the blur is switched off. |
| **Desk, light** | KEEPER on a computer who chose the light theme | `keeper-light` on `<html>`: white panels, dark ink; gold/rose/emerald tokens become dark enough to read on white. |

Because the desks re-map **tokens**, a component written with tokens looks right in all three. A hex
colour, `bg-black`, `text-white` or `bg-neutral-*` does not — avoid them (exception: overlays like
`bg-black/60` behind a modal).

## Colour tokens

| Token | Phone value | Use |
|---|---|---|
| `granite-950 … 700` | `#0b0b0c` → `#2a2a2f` | backgrounds, from page to raised |
| `edge` | white 9 % | borders, dividers (`border-edge`) |
| `ink` | `#f3efe7` | main text |
| `ink-2` | `#cdc8be` | labels, secondary text |
| `mute` | `#8e8a82` | hints, placeholders, icon buttons |
| `gold-200 … 700` | `#f1dfb2` → `#7c6229` | accents; `gold-300` for links/active text, `gold-500` for focus rings |

Meaning colours come from Tailwind and are re-mapped in light mode: `rose-300/400` (debt, delete,
error), `emerald-300/400` (paid, profit, in), `amber-300` (warning, phone-number mistakes), `sky-300`,
`teal-300`, `violet-300` (document types, see `DOC[type].ink` in `format.ts`). Use the 300/400 steps.

## Utilities (Tailwind 4 `@utility`)

| Utility | What it is |
|---|---|
| `glass` | big frosted panel with a light edge and a faint gold corner (`Card`, `List`) |
| `glass-pill` | small frosted pill (secondary buttons, icon circles, chips) |
| `glass-field` | sunken input well (all form controls) |
| `gold-gel` | the gold primary button (dark text on gold gradient) |
| `select-chevron` | gold arrow on `Select` |

Shapes: cards `rounded-[22px]`, buttons/fields `rounded-2xl`, icon tiles `rounded-[14px]–[18px]`, pills
`rounded-full`. Heights: button/field `h-12`, small button `h-10`, chip `h-11`.

## Type

- Titles: `font-serif` (Playfair Display 500/600) — `Page` titles 26 px, 21 px when long; dialog titles 22 px.
- Everything else: Inter Variable (`font-sans`, default).
- Numbers: `tabular-nums`. Inputs are at least 16 px (set globally; do not override).
- The user can enlarge letters in Profil (`textsize.ts` scales the root `rem`); use `text-sm`/`text-base`/rem
  sizes for text so it follows. Pixel sizes are for icons and borders.

## Desk-only classes

On `html.keeper-desk` these get their own styling (they are ignored on a phone, so pair them with a
phone class when the element shows on both):
`desk-panel`, `desk-inset`, `desk-hide` (hidden on a desk), `desk-side`, `desk-drawer`, `desk-nav`,
`desk-nav-on`, `desk-action`, `desk-chip-on`, `desk-bar`, `desk-input`, `desk-table` (+ `desk-row-on`),
`hero-card`. Boss desk: `boss-nav`, `boss-nav-on`, `boss-page`. Desk-only CSS variables:
`--desk-blue`, `--desk-on-blue`, `--desk-select`, `--desk-hover`, `--desk-on-gold`.

Print: `print-sheet` is the only thing printed, `no-print` hides an element on paper.
Read-only: `[data-readonly] .write-only { display: none }`.

## Adding CSS

1. First try Tailwind classes with the tokens above.
2. A repeated look → an `@utility` in `index.css` next to the others, not a new file.
3. A desk variant → a `html.keeper-desk .your-class` rule in the desk block.
4. An animation → a keyframe in `index.css` **plus** a `@media (prefers-reduced-motion: reduce)` rule
   that turns it off (see `.confirm-backdrop` / `.confirm-panel`).
