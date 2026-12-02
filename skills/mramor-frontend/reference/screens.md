# Special screens (apps/web/src)

## Contents
- Usta app (`pages/Usta.tsx`)
- Computer panels (`KeeperDesk.tsx`, `BossDesk.tsx`)
- Map and place (`LocationField`, `MapPicker`, `geo.ts`)
- PDF, print and share (warranty letter in `pages/Objects.tsx`)
- Photos (`photo.tsx`)
- Login and landing (`pages/Login.tsx`)

## Usta app (`pages/Usta.tsx`)

A login with `role === 'USTA'` never sees `Layout`: `App.tsx` gives it `<UstaApp />`, its own
`<Routes>` and its own bottom bar (`TABS` in `Usta.tsx`: Bosh `/`, Ishlar `/jobs`, Hisobim `/pay`,
Brigada `/brigade`, Profil `/profile`). A new usta screen = a route inside `UstaApp` and, if it is a
section, a tab in that `TABS` (5 now; keep it at most 6).

Rules (from `docs/PANELLAR-REJASI.md`):
- The usta's data comes only from `/my…` endpoints (`['my']`, `['my-jobs']`, `['my-brigade']`). Never
  call office endpoints (`/objects`, `/clients`) from here — the server refuses them.
- **No prices and no client phone** on usta screens. He sees what to do, where and when, and his own
  money (earned / avans / paid).
- The **brigadir** (`leader`) marks «Ishni boshladik» / «Ishni tugatdik» (and can take it back); an ordinary
  usta only sees the state. Brigade members' phone/Telegram: the brigadir's is shown to all, the others'
  only to the brigadir.
- Same parts and look as the office (`Card`, `Badge`, `HeroCard`, `Row`, `Page`), same `askConfirm`.
- Place: `job.locationUrl` → "Xaritada ochish" link; for a taxi use `pointOf(url)` + `taxiLink(lat, lng)`.

## Computer panels

`components/Layout.tsx` switches on `useIsDesktop()`:
- **KEEPER on a computer** → `KeeperDeskLayout`: left side menu (`desk-side`, `desk-nav`), own screens for
  `/`, `/stock` (`StockDesk`), `/docs` (`DocsDesk`), `/cancelled`, `/suppliers`; every other path renders
  the phone page through `<Outlet />`. Day/night switch (`keeper-light`), saved in `localStorage`.
- **OWNER on a computer** → `BossDeskLayout`: top menu (`TopBar`, `boss-nav`), own screens for `/`
  (`HomeDesk`), `/docs` (`DocsDesk boss`), `/objects` (`ObjectsBoard`, unless `?list`); other paths render
  the phone page inside `boss-page` (wider). One colour scheme (dark blue), no light switch.
- Admin, Foydalanuvchi and every phone use the phone `Layout` even on a computer.

Building a desk screen:
- Header: the local `Head({ title, sub, plain })` in `KeeperDesk.tsx` — serif 30 px title, 13 px `text-mute`
  line under it; `plain` inside the Boshliq panel.
- Panels: `desk-panel` (+ `glass` if the same element can show on a phone). Number tiles: `Tile` in
  `KeeperDesk.tsx`, `Money` in `BossDesk.tsx`.
- Tables: `<table className="desk-table">` with `<th>`/`<td>`; right-align numbers (`text-right
  tabular-nums`); the selected row `desk-row-on`; a row's main click target a `<button>` at least `min-h-11`;
  an actions column with `<span className="sr-only">Amal</span>` as its header. Wrap the table in a
  `desk-panel … overflow-x-auto` section with an `aria-label`.
- Actions in the header: `desk-action` links/buttons; the main one `desk-action gold-gel font-semibold`.
- A list + details side by side: the list `flex-1`, details an `<aside aria-label=…>` `desk-panel` on the
  right (see `ObjectsBoard`).
- A phone page that also shows on a desk must look right in both: phone classes for the phone, desk
  classes for the desk (`desk-hide` hides an element on a desk, e.g. the phone's "Chiqish").

## Map and place

- Form field for a place: `<LocationField value onChange auto? onPlace? />`. With `auto` (a new object
  written down on site) it fills in the phone's position itself; "Turgan joyim" asks again; "Xaritadan
  tanlash" opens `MapPicker` (Leaflet + OpenStreetMap), **loaded lazily** (`lazy(() => import(...))`) —
  keep it lazy, Leaflet is heavy.
- GPS works only on https or localhost (`canGps()`); over plain http only the map works. That is why
  the dev server is https.
- A place is stored as a map link (`linkOf(lat, lng)` → Google Maps URL); read it back with `pointOf(url)`;
  a readable name comes from `placeName(lat, lng)`; taxi: `taxiLink(lat, lng)` (opens Yandex Taxi).
- Show a place as: address text, "Xaritada ochish" (`target="_blank" rel="noreferrer"`), optionally
  "Yandex Taxi: shu joyga borish".

## PDF, print and share

The warranty letter (`WarrantyLetter` in `pages/Objects.tsx`, "Kafolat xatini chiqarish") is
the pattern for any printable paper:
- The paper is an `<article ref={sheet} className="print-sheet … bg-white text-black">` inside a
  `fixed inset-0 z-50 overflow-y-auto bg-black/70` overlay; the buttons above it carry `no-print`.
- "PDF yuklab olish": `useMutation` that imports `html2canvas-pro` and `jspdf` **on demand**
  (`await Promise.all([import('html2canvas-pro'), import('jspdf')])`), renders at `scale: 2` on white, A4
  in mm, slightly-long letters shrunk onto one page. On a touch phone it offers `navigator.share({ files })`
  and falls back to `doc.save(name)`.
- "Chop etish": `window.print()`, shown only from `sm:` up (phones print badly). `@media print` in
  `index.css` prints only `.print-sheet`.
- A paper is black on white with fixed colours (it is not themed) — the one place hex/black/white is right.

## Photos

`PhotoButton onPhotos` (`photo.tsx`) opens camera/gallery and returns data URLs already shrunk by
`shrinkPhoto` (longest side 1400 px, JPEG; keep it, phone photos are many MB). Photos with a stock document go through
`sendOrQueue(…, photos)` so they wait offline too. Show thumbnails as `rounded-xl object-cover` squares.

## Login and landing

`pages/Login.tsx` (+ `pages/landing.css`, `components/Stone.tsx`) is the public front page and the sign-in
form. It has its own look (a landing), so its CSS lives in `landing.css`, not in `index.css`. Sign-in
uses `PhoneInput` + password + an optional one-time code (`login()` returns `'needCode'`). Public pages
(`/apply`, `/privacy`, `/delete-account`) are outside `Layout` and need no login.
