---
name: mramor-frontend
description: Builds and changes screens of the Tokzor Mramor web app (apps/web — React 19, Tailwind 4, Vite 7, TanStack Query, react-router 7) in the app's own dark-granite-and-gold look, with Uzbek (Latin) text, phone-first layouts and the role rules (Boshliq, Admin, Omborchi, Foydalanuvchi, Usta). Use for any UI work in apps/web — a new page, form, button, list, modal, confirm window, desktop panel, style or text change — and when the user describes a screen in Uzbek ("ekran", "sahifa", "tugma", "oyna", "forma", "ro'yxat", "dizayn", "chiroyli qil", "o'chirish tugmasi").
---

# Tokzor Mramor frontend

The site is `apps/web`. Before changing the product's behaviour, read `docs/PLAN.md` (decisions the owner
made) and, for anything about the client or the server, the `mramor-knowledge` skill. This skill is about
**how a screen is built**.

## Workflow

Copy this checklist and tick it off:

```
- [ ] 1. Find the screen and the closest existing one that does the same thing (pages/, components/);
         Usta / desk / map / PDF / photo work → read reference/screens.md
- [ ] 2. Reuse components/ui.tsx parts; write new markup only for what they do not cover
- [ ] 3. Text in Uzbek (Latin), units next to every number, money through format.ts
- [ ] 4. Roles: who sees it, who may change it (write-only, readOnlyOk, server @Roles)
- [ ] 5. Phone 375×812 first, then a computer ≥1024 px (keeper-desk / boss-desk)
- [ ] 6. pnpm --filter web typecheck → no errors
- [ ] 7. Open it in the browser preview and click through it (see "Verify")
```

## The rules that matter most

1. **Use the house parts, not new ones.** `Page`, `Card`, `Button`, `Field`, `Input`, `MoneyInput`,
   `PhoneInput`, `Select`, `Chips`, `DateChip`, `NoteField`, `List`/`ListLink`, `Row`, `Badge`, `Empty`,
   `Loading`, `ErrorBox` live in `components/ui.tsx`. Catalogue: [reference/components.md](reference/components.md).
2. **Colours come from the theme tokens** (`text-ink`, `text-ink-2`, `text-mute`, `text-gold-300`,
   `bg-granite-900`, `border-edge`) and the utilities `glass`, `glass-pill`, `glass-field`, `gold-gel`.
   Never hard-code a hex colour in a component: the storekeeper's desk and its light mode re-map these
   tokens, a hex does not follow. Details: [reference/design-tokens.md](reference/design-tokens.md).
3. **Never `window.confirm` / `alert`.** Ask with `askConfirm` from `components/Confirm.tsx`:
   ```tsx
   onClick={async () => (await askConfirm({ text: `«${c.name}» kontakti o'chiriladi.` })) && del.mutate(c)}
   ```
   Default title "Haqiqatan ham o'chirmoqchimisiz?", red "Ha, o'chirish". For a step that is not a
   deletion: `{ title: 'Ishni boshlaysizmi?', ok: 'Ha, boshlash', tone: 'primary' }`. An inline panel that
   asks for **more than yes/no** (a reason, a choice, a sum — e.g. the client delete panel in `Clients.tsx`,
   the usta's start/finish panel in `Usta.tsx`) stays inline; a plain yes/no question is always `askConfirm`.
4. **Every button that changes data is hidden from the read-only login** (VIEWER, "Foydalanuvchi"):
   `Button` does it by itself; a plain `<button>` / link that changes something needs `className="write-only"`.
   Buttons that only read (print, Excel, back, sign out, Cancel) get `readOnlyOk`. Hiding is a courtesy —
   the server's `@Roles(...)` is the real check, so a new endpoint needs it too.
5. **Uzbek Latin text, plain words the user says** (Kirim, Chiqim, Sotuv, Qaytarish, Ombor, Obyekt, Usta,
   Boshliq, Saqlash, Bekor qilish, O'chirish). Apostrophe is the plain `'` (o'chirish, so'm). Units always:
   `m²`, `dona`, `so'm`, `pog.m`, `litr` — use `som()`, `num()`, `qty()`, `UNIT` from `format.ts`. A **day**
   field (installDate, document date — stored as midnight UTC) is shown with `date()` (dd.mm.yyyy, read in
   UTC on purpose); a **moment** (`createdAt`, `workStartedAt`) is shown in the phone's local time, which
   is Tashkent — like `stamp()` in `pages/Usta.tsx` (dd.mm hh:mm); `date(createdAt)` would show the
   previous day for a note written before 05:00. "Today" for a new day field is `today()` (Tashkent).
6. **Phone first.** The storekeeper works standing in the yard: big targets (buttons `h-12`, links ≥40 px),
   few fields, the save button within reach (sticky above the bottom bar on long forms), no sideways
   scrolling filters (a grid instead), inputs never below 16 px (iOS zoom). The page sits in
   `Page` → `max-w-3xl px-4 pb-32` so the bottom tab bar never covers the last button.
7. **Data through `api()` + TanStack Query**, never `fetch` directly. Keys are arrays starting with the
   resource (`['objects', id]`); after a mutation `invalidateQueries` the keys it touched. Show
   `isPending` on the button (`disabled={m.isPending}`, "Saqlanmoqda…") and `<ErrorBox error={m.error} />`.
   Patterns: [reference/patterns.md](reference/patterns.md).
8. **Comments in English, explaining why**, in the style already in the files (who asked for it and when,
   when it is an owner's decision).

## Roles in one table

| `me.role` | Shown as | Screens |
|---|---|---|
| `OWNER` | Boshliq | everything; on a computer `BossDeskLayout` (top menu) |
| `MANAGER` | Admin | office tabs: Bosh, Ombor, Obyekt, Ustalar, Mijoz, Ko'proq |
| `KEEPER` | Omborchi | Ombor, Hujjatlar, Ta'minot, Ko'proq; no objects, no money totals; on a computer `KeeperDeskLayout` |
| `VIEWER` | Foydalanuvchi | what Admin sees, read-only (`data-readonly` on `<html>`) |
| `USTA` | Usta | a separate app, `pages/Usta.tsx`; **no prices, no client phone** (`docs/PANELLAR-REJASI.md`) |

**A request that goes against an owner's decision** (`docs/PLAN.md`, `docs/PANELLAR-REJASI.md` — e.g.
"show the client's phone to the usta", "show money to the storekeeper"): do the rest of the task, leave
that part out, and say which decision stops it; the owner changes the rule first, then the code.

Read the role with `const { me } = useAuth()`; a computer with `useIsDesktop()` (wide screen **and** a mouse).

**Working on the Usta app, a computer panel (desk table, side/top menu), a map/place field, a PDF or
printable paper, photos or the login page?** Read [reference/screens.md](reference/screens.md) first —
each has rules of its own (e.g. no prices on usta screens, Leaflet and jsPDF loaded lazily).

## Making it look good (without breaking the look)

- Start from the closest existing screen and match it; the app has one look: dark stone photo behind
  frosted `glass` cards, gold for the one main action, Playfair Display (`font-serif`) for titles, Inter for
  everything else.
- One `gold-gel` primary action per view; the rest `variant="secondary"` (`glass-pill`). Red
  (`variant="danger"`) only for deleting/cancelling. The **selected** state of a chip or filter toggle is also
  `gold-gel` (see `Chips`) — that marks a choice, not an action, so it does not count against the one primary;
  pair it with `aria-pressed` and, for a single toggle, a check icon so it is not colour alone.
- Numbers: `tabular-nums`, right-aligned in rows (`Row`), with units.
- Empty states and errors say what happened and what to do next, in Uzbek, without apologising.
- Motion only to show what changed (a window rising, a saved notice); always add a
  `prefers-reduced-motion: reduce` fallback. Example: `.confirm-panel` in `index.css`.
- Accessibility: icon-only buttons get `aria-label` in Uzbek; modals get `role="dialog"`/`"alertdialog"`,
  `aria-modal`, close on Esc and on the backdrop, and focus the safe button. Toggles expose state
  (`aria-pressed`, `aria-expanded`); a search box has a label (`aria-label`); meaning is never colour
  alone (a debt says "qarz", a cancelled row says "Bekor qilingan"); when a form opens, focus its first
  field. Full WCAG 2.2 / Core Web Vitals checklist: the general `frontend-standard` skill, when installed.

## Verify

1. `pnpm --filter web typecheck` (from the repo root). It writes `apps/web/tsconfig.tsbuildinfo` — a build
   cache: never commit it.
2. Preview: `.claude/launch.json` has `web` (plain http on 5180) and `web-http-check` (5181, use it when
   the VS Code task already holds 5180 with https). The API must run on 4010 (`api` config or the VS Code
   task "Tokzor: ishga tushirish").
3. Sign in with a demo login of the needed role (listed in `knowledge/runbooks/local-dev-windows.md`,
   local database only), open the screen, click the new thing. Check a phone (375×812) and, for OWNER /
   KEEPER, a computer width. For a change that hides or shows buttons, look as VIEWER too.
4. Do not delete real records while checking: open the confirm window and press "Bekor qilish".
5. Could not run a step (no server, no browser, told not to)? Say so plainly in the report — which step,
   and what is therefore not verified. Never report a screen as checked when it was only typechecked.

## Do not

- Add a UI library (MUI, shadcn, Bootstrap…) or a CSS-in-JS lib — Tailwind 4 + `ui.tsx` only.
- Upgrade React / Vite / Tailwind majors as a side effect (pinned on purpose, see `knowledge/dev/toolchain-traps.md`).
- Show money to the storekeeper where `docs/PLAN.md` says he must not see it.
- Use Russian or Cyrillic in the UI, or English words the users do not use.
