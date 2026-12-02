# Accessibility — WCAG 2.2 level AA

## Contents
- The rules that fail most often
- New in WCAG 2.2
- Patterns: dialog, confirm, menu, tabs, combobox, toast, form errors, icon button
- Testing

Target: **WCAG 2.2 AA** (the level laws and contracts usually require: EU EAA 2025, US ADA/Section 508,
EN 301 549). Rule of thumb: native HTML first, ARIA only when no element does the job ("no ARIA is
better than bad ARIA").

## The rules that fail most often

| Rule (SC) | Do |
|---|---|
| 1.1.1 Non-text content | `alt` on every `<img>`: what it says, or `alt=""` if decorative. Icon-only button → `aria-label`. |
| 1.3.1 Info and relationships | Real headings (`h1`→`h2`→`h3`, no skipping), lists as `ul/ol`, tables with `th` + `scope`, `<label for>` on every field. |
| 1.4.3 / 1.4.11 Contrast | Text 4.5:1 (≥ 24 px or ≥ 18.7 px bold: 3:1). Borders of inputs, icons that carry meaning, focus ring: 3:1. |
| 1.4.4 / 1.4.10 Resize, reflow | Works at 200 % zoom and 320 px width without sideways scroll; sizes in `rem`, no fixed heights on text boxes. |
| 1.4.1 Use of colour | Never colour alone (error = red **and** icon/text; links in text underlined). |
| 2.1.1 Keyboard | Everything works with Tab / Shift+Tab / Enter / Space / arrows / Esc. No keyboard trap. |
| 2.4.3 Focus order | DOM order = visual order; don't use positive `tabindex`. |
| 2.4.7 Focus visible | `:focus-visible { outline: 2px solid …; outline-offset: 2px }` — never `outline: none` alone. |
| 2.4.4 Link purpose | Link text says where it goes (not "bu yerga bosing" / "click here"). |
| 3.1.1 Language | `<html lang="uz">` (or the page's language); `lang` on passages in another language. |
| 3.3.1 / 3.3.3 Errors | Say which field and how to fix it, in text, next to the field. |
| 4.1.2 Name, role, value | Custom controls expose role, name, state (`aria-expanded`, `aria-pressed`, `aria-selected`, `aria-checked`). |
| 4.1.3 Status messages | Saved / error / "3 results" announced via `role="status"` (polite) or `role="alert"` (urgent). |

## New in WCAG 2.2

| SC | Level | Meaning in practice |
|---|---|---|
| 2.4.11 Focus Not Obscured (Minimum) | AA | Sticky headers, cookie bars, bottom bars must not fully cover the focused element — add `scroll-padding-top/bottom`. |
| 2.5.7 Dragging Movements | AA | Every drag (sort, slider, map pin, swipe) also has a click/tap way (buttons, input). |
| 2.5.8 Target Size (Minimum) | AA | Targets ≥ **24×24 CSS px**, or spaced so a 24 px circle on each does not overlap another. Phones: aim for 44–48 px. |
| 3.2.6 Consistent Help | A | Help/contact link in the same place on every page. |
| 3.3.7 Redundant Entry | A | Don't make users type the same data twice in one flow — prefill or offer "same as above". |
| 3.3.8 Accessible Authentication (Minimum) | AA | Login allows paste and password managers (`autocomplete="username"` / `"current-password"` / `"one-time-code"`); no puzzle without an alternative. |
| 2.4.13 Focus Appearance | AAA | (aim for it) focus ring ≥ 2 px around, 3:1 contrast. |

Removed in 2.2: 4.1.1 Parsing.

## Patterns

**Dialog / modal** (`<dialog>` with `showModal()` gives most of this for free):
- `role="dialog"` (or `alertdialog` for a confirm), `aria-modal="true"`, `aria-labelledby` → title id,
  `aria-describedby` → text id.
- On open: move focus inside (the safe/cancel button for destructive confirms); trap Tab inside; page
  behind is inert (`inert` attribute or `<dialog>`).
- Esc closes; a click on the backdrop closes non-critical dialogs; on close focus returns to the trigger.

**Confirm before destroying** — an `alertdialog` with: a question as the title ("Delete this contact?"),
what exactly happens, a cancel button (focused) and a clearly destructive confirm ("Yes, delete"). Better
still for reversible actions: do it and offer **Undo** in a toast.

**Menu button**: `<button aria-haspopup="menu" aria-expanded>`; items `role="menuitem"`; arrows move, Esc
closes and returns focus. Navigation lists are **not** menus — use `<nav><ul><a>`.

**Tabs**: `role="tablist"` > `role="tab"` (`aria-selected`, `aria-controls`) + `role="tabpanel"`; arrow keys
move between tabs, Tab goes into the panel.

**Combobox / autocomplete**: input `role="combobox"`, `aria-expanded`, `aria-controls` → listbox,
`aria-activedescendant` for the highlighted option; announce result count via `role="status"`.

**Toast**: container `role="status"` (or `alert` for errors) present in the DOM before messages appear; at
least ~5 s or until dismissed; never the only place an error is shown.

**Form errors**: on submit with **one** error, focus that field; with **two or more** (or a long form), move
focus to an error summary at the top (a heading with `tabindex="-1"` + a list of links to the fields). Do
not also give the summary `role="alert"` when you move focus to it — screen readers would read it twice;
use `role="alert"` only for errors that appear **without** a focus move (e.g. a server error after saving).
Each field: `aria-invalid="true"` + `aria-describedby` → error text id. Keep what the user typed.

**Icon-only button**: `<button type="button" aria-label="Delete">` + icon with `aria-hidden="true"`;
tooltip text is not a replacement for the label.

**Skip link**: first focusable element `<a href="#main" class="skip-link">Skip to content</a>`, visible on focus.

## Testing

1. Keyboard only: Tab through the whole flow; can you see focus and do everything?
2. Zoom to 200 % and set width 320 px.
3. Screen reader smoke test: NVDA (Windows) / VoiceOver (macOS, iOS) / TalkBack (Android) — are names
   and states read?
4. Automated: axe DevTools / `@axe-core/playwright` / Lighthouse accessibility. Automated tools catch only
   ~30–40 % of issues; steps 1–3 are not optional.
