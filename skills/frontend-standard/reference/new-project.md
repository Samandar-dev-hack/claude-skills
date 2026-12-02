# Starting a new frontend project

## Contents
- Pick the stack
- Default setup (Vite + React + TypeScript + Tailwind)
- Folder structure
- First-day checklist

## Pick the stack

Ask the user once if they named nothing; otherwise use what they named. If you cannot ask (running as a
subagent or unattended), pick the **smallest tier that fits**, and say which one you picked and why.
**Install only what this app needs** — the rows below are ceilings, not shopping lists.

| Need | Default |
|---|---|
| One page or a small form (no routes, no shared server data) | **Vite + React + TypeScript**, plain CSS with variables (or Tailwind if the user wants it) — no router, no query library |
| App behind a login (dashboards, CRM, warehouse) | **Vite + React + TypeScript + Tailwind CSS**, React Router, TanStack Query |
| Public site that must rank in search (shop, landing, blog) | **Next.js** (App Router) or **Astro** + Tailwind |
| Tiny page, no build step | plain HTML + CSS + a little JS |
| User or team already uses Vue / Svelte / Angular | stay with it; the standards here still apply |

Use current stable versions at the time of creation (check `npm view <pkg> version`), pin them in
`package.json`, commit the lockfile, use one package manager (pnpm or npm) consistently. No network / not
allowed to install? Write `package.json` by hand, and say in the report that the versions were not checked
and no lockfile exists yet.

## Default setup

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install
npm install -D tailwindcss @tailwindcss/vite
npm install react-router @tanstack/react-query
npm install -D eslint-plugin-jsx-a11y prettier vitest @testing-library/react @testing-library/user-event jsdom
```

- Tailwind 4: add `tailwindcss()` to `vite.config.ts` plugins and `@import "tailwindcss";` in the main CSS;
  define colours/fonts as tokens in `@theme { --color-brand-500: …; }`, not hex in components.
- `index.html`: `<html lang="…">`, viewport meta, `<title>`, theme-color, favicon.
- `tsconfig`: `"strict": true`.
- Scripts: `dev`, `build`, `typecheck` (`tsc --noEmit`), `lint`, `test`.

## Folder structure

```
src/
  main.tsx            app entry: providers (router, query client), global CSS
  App.tsx             routes
  api.ts              one fetch wrapper: base URL, auth header, JSON, errors → readable messages
  components/ui/      Button, Input, Field, Dialog, ConfirmDialog, Toast, Card, Spinner, EmptyState…
  features/<area>/    screens and components of one area (orders/, clients/…)
  lib/                format (Intl), dates, validation
  types.ts            API shapes
  index.css           tokens (@theme), base styles, :focus-visible
```

Build the `components/ui` set **first** (accessible by default: Button with variants and loading,
Field with label + error, Dialog on `<dialog>`, ConfirmDialog, Toast with `role="status"`), then screens
from it — that is what keeps a project consistent.

## First-day checklist

```
- [ ] Stack confirmed, versions pinned, lockfile committed, README with how to run
- [ ] Tokens: colours (with contrast checked), font(s), spacing, radius; dark mode decided
- [ ] Base CSS: focus-visible ring, reduced-motion rule, inputs ≥ 16 px, box-sizing
- [ ] ui/ components above, each keyboard- and screen-reader-checked
- [ ] api.ts with readable error messages in the user's language and 401 handling
- [ ] Layout: header/nav/main/footer landmarks, skip link, mobile nav
- [ ] Loading / empty / error components used by every screen
- [ ] ESLint (jsx-a11y) + Prettier + typecheck + one test running in CI or a pre-push script
- [ ] .env.example with only public, non-secret values; .env in .gitignore
- [ ] A project skill or CLAUDE.md written once conventions settle (see the skill-writing guide)
```
