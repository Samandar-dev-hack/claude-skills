---
name: frontend-standard
description: Builds and reviews web frontends (React, Vue, Svelte, plain HTML/CSS/JS, Next.js, Vite, Tailwind) to international standards — WCAG 2.2 AA accessibility, Core Web Vitals performance (LCP, INP, CLS), responsive mobile-first layout, semantic HTML, secure handling of user data (OWASP), forms, i18n and SEO — and fits into any project by following its existing conventions first. Use for any frontend work in any project — a new site or app, a page, component, form, modal, table, landing page, styling or a UI review; also when the user writes in Uzbek ("sayt", "sahifa", "ekran", "tugma", "forma", "dizayn", "chiroyli qil", "yangi loyiha", "frontend", "jahon standarti").
---

# Frontend to international standards

Works in any project. **A project's own skill or written conventions win** over this one on how things are
named, styled and built there (e.g. `mramor-frontend` in Tokzor Mramor); this skill adds the standards
those rules do not cover.

## Step 1 — which situation?

**Existing project** → before writing anything, find out how it is built (5 minutes, not the whole code):
- `package.json` (framework, router, state/data library, CSS approach, test tools, scripts);
- a project skill in `.claude/skills/`, `CLAUDE.md`, `README`, `CONTRIBUTING`, lint/format config;
- 2–3 existing screens closest to the task, and the shared components folder (`components/ui`, `design-system`…).
Then **reuse** its components, tokens, data layer and naming. Never add a second UI kit, CSS approach or
state library next to the one in use.

**New project** → read [reference/new-project.md](reference/new-project.md) (default stack, structure,
tooling, first-day checklist), confirm the stack with the user in one question if they named none, then build.

## Step 2 — build it right the first time

Copy this checklist and tick it off:

```
- [ ] Semantic HTML: real <button>, <a href>, <label for>, <nav>/<main>/<header>, one <h1>, headings in order
- [ ] Keyboard: every action reachable with Tab, Enter/Space works, visible focus ring, Esc closes overlays
- [ ] Touch/pointer targets ≥ 24×24 CSS px (aim for 44×44 on phones); no drag-only action
- [ ] Contrast: text ≥ 4.5:1 (large text ≥ 3:1), UI parts and focus ring ≥ 3:1
- [ ] Mobile-first: works at 320 px wide, no sideways scroll, inputs ≥ 16 px font, respects safe areas
- [ ] States: loading, empty, error (says what happened + what to do), success, disabled while sending
- [ ] Forms: labels, right input types/autocomplete, errors next to the field and announced, no data lost on error
- [ ] Images: width/height or aspect-ratio set, alt text (empty alt for decoration), lazy below the fold
- [ ] Motion only to show change; honours prefers-reduced-motion
- [ ] User text never rendered as HTML; no secrets in frontend code or env vars that reach the bundle
- [ ] Text in the user's language, from one place if the app has i18n; dates/numbers/money via Intl
```

Details and the reasons behind each line:
- Accessibility (WCAG 2.2 AA, ARIA patterns for dialog, menu, tabs, combobox, toast) →
  [reference/accessibility.md](reference/accessibility.md)
- Speed (Core Web Vitals targets and how to hit them) → [reference/performance.md](reference/performance.md)
- Security, forms, i18n, SEO, testing → [reference/quality.md](reference/quality.md)

## Step 3 — verify, then report honestly

1. Type-check / lint / unit tests with the project's own scripts (`npm run typecheck`, `lint`, `test`…).
2. Open it in a browser (the project's dev server): click the new thing, try it with the **keyboard only**,
   at **375 px** and at desktop width, and with a slow network if it loads data.
3. When a browser tool is available, run a quick accessibility pass (axe or Lighthouse) and fix serious
   issues; for a public page check Lighthouse performance on mobile.
4. Report: what was checked, what was not and why. Never call a screen "checked" that was only compiled.

## Design quality

For look and feel (typography, colour, layout, avoiding generic AI style) follow the project's design
system; in a project without one, also use the `frontend-design` skill if it is available. **Order of
precedence:** accessibility and security are hard limits; performance budgets next; then the look. A
distinctive look must fit inside them — e.g. a display font is fine, but self-hosted (`@fontsource/*`) and at
most 2 font files above the fold, with contrast still ≥ 4.5:1. One primary
action per view, consistent spacing scale, a clear type scale, colour from tokens/variables — not
scattered hex values.

## Do not

- Use `div`/`span` with `onClick` as a button or link; remove focus outlines without a replacement.
- Use `window.alert` / `confirm` / `prompt` in a product UI — use an accessible dialog (see accessibility.md).
- Put API keys, tokens or passwords in frontend code (`VITE_*`, `NEXT_PUBLIC_*`, `REACT_APP_*` are public).
- Insert user content with `innerHTML` / `dangerouslySetInnerHTML` / `v-html` without a sanitizer.
- Add a dependency for something the platform or the project already does; upgrade major versions as a
  side effect of another task.
