# Code patterns (apps/web)

## Contents
- A new page and its route (and every menu that must list it)
- A list with buttons on each row
- Reading data
- Changing data
- A delete button
- Role and desktop checks
- Documents that must survive no signal
- Types

## A new page and its route

```tsx
// pages/Things.tsx
import { useQuery } from '@tanstack/react-query';
import { api } from '../api';
import { Empty, ErrorBox, List, ListLink, Loading, Page } from '../components/ui';
import type { Thing } from '../types';

export function ThingsPage() {
  const q = useQuery({ queryKey: ['things'], queryFn: () => api<Thing[]>('/things') });
  return (
    <Page title="Narsalar" back="/more">
      {q.isLoading && <Loading />}
      <ErrorBox error={q.error} />
      {q.data?.length === 0 && <Empty>Hali narsa yo'q. «Qo'shish» tugmasi bilan qo'shing.</Empty>}
      {!!q.data?.length && (
        <List>
          {q.data.map((t) => (
            <ListLink key={t.id} to={`/things/${t.id}`}>{t.name}</ListLink>
          ))}
        </List>
      )}
    </Page>
  );
}
```

Then add `<Route path="things" element={<ThingsPage />} />` in `App.tsx` inside the `<Layout />` route,
guarded by role when needed (`{me.role !== 'KEEPER' && <Route … />}`), and a way to reach it — **every
menu that should list it**:
- phone: an `Item` in `pages/More.tsx` ("Ko'proq"), or a tab in `components/Layout.tsx` (`KEEPER_TABS`,
  `VIEWER_TABS`, `OFFICE_TABS`; at most 6 tabs);
- Boshliq on a computer: `moreItems()` in `components/BossDesk.tsx` (the top bar's "Ko'proq" menu — it
  does **not** read `More.tsx`);
- Omborchi on a computer: `NAV` in `components/KeeperDesk.tsx`;
- Usta: `TABS` in `pages/Usta.tsx`.

## A list with buttons on each row

```tsx
<Card className="divide-y divide-edge p-0!">
  {items.map((n) => (
    <div key={n.id} className="flex items-start gap-3 p-4">
      <div className="min-w-0 flex-1">…</div>
      {/* icon buttons: Pencil / Trash2, see "A delete button" */}
    </div>
  ))}
</Card>
```

Rows that only open a page use `List` + `ListLink` instead. `p-0!` is Tailwind 4's important modifier
(suffix `!`, not the v3 prefix) — needed to beat `Card`'s own `p-4`.

## Reading data

- `api<T>(path)` adds the token, turns network failure into "Internet uzildi…", and sends a 401 to `/login`.
- Query keys: `['things']`, `['things', id]`, `['things', 'archived']`. A detail page often keeps
  `const key = ['objects', id]` and reuses it for `setQueryData`/`invalidateQueries`.
- Dependent or role-limited queries: `enabled: me?.role !== 'KEEPER'`.

## Changing data

```tsx
const qc = useQueryClient();
const save = useMutation({
  mutationFn: (v: Draft) => api<Thing>(`/things/${id}`, { method: 'PATCH', body: v }),
  onSuccess: () => {
    void qc.invalidateQueries({ queryKey: ['things'] }); // prefix: also refreshes ['things', id]
    setEditing(false);
  },
});

<form onSubmit={(e) => { e.preventDefault(); save.mutate(draft); }} className="space-y-3">
  <Field label="Nomi"><Input value={draft.name} onChange={(e) => setDraft({ ...draft, name: e.target.value })} required /></Field>
  <ErrorBox error={save.error} />
  <div className="grid grid-cols-2 gap-2">
    <Button type="button" variant="secondary" readOnlyOk onClick={() => setEditing(false)}>Bekor</Button>
    <Button type="submit" disabled={save.isPending}>{save.isPending ? 'Saqlanmoqda…' : 'Saqlash'}</Button>
  </div>
</form>
```

`api` picks the method: `POST` when there is a `body`, `GET` without; pass `method` for `PATCH`/`DELETE`.
Money goes to the server as a string of digits (from `MoneyInput`), dates as `YYYY-MM-DD`.

## A delete button

```tsx
import { Trash2 } from 'lucide-react';
import { askConfirm } from '../components/Confirm';

const del = useMutation({
  mutationFn: (t: Thing) => api(`/things/${t.id}`, { method: 'DELETE' }),
  onSuccess: () => qc.invalidateQueries({ queryKey: ['things'] }),
});

<button
  type="button"
  aria-label="O'chirish"
  className="write-only p-1.5 text-mute"
  disabled={del.isPending}
  onClick={async () => (await askConfirm({ text: `«${t.name}» o'chiriladi.` })) && del.mutate(t)}
>
  <Trash2 size={17} />
</button>
```

## Role and desktop checks

```tsx
const { me } = useAuth();
const boss = me?.role === 'OWNER';
const office = me?.role === 'OWNER' || me?.role === 'MANAGER';
const desktop = useIsDesktop(); // from '../desktop'
```

- Hide a whole block from a role with a condition; hide a single changing button from VIEWER with
  `write-only` / `Button` (no condition needed). A whole **form** that only writes (its inputs too) gets
  `className="write-only"` on the `<form>`, so VIEWER sees neither the fields nor the button.
- A computer layout for OWNER/KEEPER is a separate component tree (`BossDesk.tsx`, `KeeperDesk.tsx`);
  phone pages are reused inside it (`boss-page` widens them). Check both when changing a shared page.
- Money totals are not shown to KEEPER where `docs/PLAN.md` ("Money in the warehouse") says so; the server
  also strips them.

## Documents that must survive no signal

Stock documents (Kirim, Chiqim, Sotuv…) are sent with `sendOrQueue(path, body, title, photos)` from
`outbox.ts`: it returns the saved document or `'queued'` when offline; the body carries a one-time
`clientKey` (`newKey()` from `photo.tsx`) so a resend does not double it. After saving use
`useAfterSave()`. Ordinary edits (names, contacts) use a plain `useMutation`.

## Types

Shared shapes are in `types.ts` (`Me`, `Role`, `SiteObject`, `ObjectDetail`, `Client`, `DocType`,
`MaterialType`, `Unit`…). When the API adds a field, add it there first; `pnpm --filter web typecheck`
then shows every place to update.
