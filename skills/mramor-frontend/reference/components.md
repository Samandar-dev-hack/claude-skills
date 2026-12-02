# Components and helpers (apps/web/src)

## Contents
- Layout parts (`Page`, `Card`, `List`, `HeroCard`)
- Buttons and links
- Form fields
- Showing data
- Confirm window
- Helpers outside ui.tsx (format, phone, geo, outbox, photo, stone)

All of these are in `components/ui.tsx` unless another file is named.

## Layout parts

| Part | Use |
|---|---|
| `<Page title back? action? logo?>` | Every screen. `back` = path or `true` (history back). `action` = a small button in the header corner. Adds "Chiqish" by itself. |
| `<Card className?>` | A frosted `glass` section, `rounded-[22px] p-4`. |
| `<List>` + `<ListLink to>` | A frosted list whose rows are links, divided by `border-edge`. |
| `<HeroCard icon>` | The stone-photo card at the top of a home screen. |
| `<Stat icon label value>` | A money tile (value shown in so'm). |

## Buttons and links

| Part | Use |
|---|---|
| `<Button variant="primary" \| "secondary" \| "danger" full? readOnlyOk?>` | `h-12 rounded-2xl`. Primary = `gold-gel`. Hidden from VIEWER unless `readOnlyOk`. |
| `<LinkButton to variant?>` | A router link that looks like a small button (`h-10`), hidden from VIEWER. |
| plain `<button>` for icons | `className="p-1.5 text-mute"` + `aria-label="O'chirish"` / `"Tahrirlash"`; add `write-only` if it changes data. Icons from `lucide-react` (`Trash2`, `Pencil`, `Phone`, `Plus`…), size 17–18. |

## Form fields

Wrap each in `<Field label hint?>` (a `<label>`, so a tap on the label focuses the field).

| Part | Value |
|---|---|
| `Input suffix?` | text/number; `suffix` shows a unit inside the field ("m²", "dona"). |
| `MoneyInput value onChange suffix="so'm"` | digits only, shown grouped "1 250 000"; `onChange` gives raw digits. |
| `PhoneInput value onChange` | "+998" fixed, mask 90-123-45-67, Uzbek validity message; value "+998901234567" or "". |
| `Select`, `Textarea` | styled natives (`glass-field`). |
| `Chips value options onChange` | 2–4 choices as pills; `options: [key, label][]`. |
| `DateChip value onChange label? max?` | shows "Sana: bugun", opens a date input on tap. Pass `max={today()}`: no date after today. |
| `NoteField value onChange label?` | "+ Izoh" link that opens a textarea. |
| `PhotoButton onPhotos` (`photo.tsx`) | camera/gallery; `shrinkPhoto` makes data URLs small. |

Forms: `<form onSubmit>` with `e.preventDefault()`, the save button `type="submit"`, cancel
`type="button" variant="secondary" readOnlyOk`. Two buttons side by side: `grid grid-cols-2 gap-2`.

## Showing data

| Part | Use |
|---|---|
| `Row label value strong?` | label left, number right (`tabular-nums`). |
| `Badge tone?` | small pill; `tone` a Tailwind pair, e.g. `STAGE[s].tone`. |
| `Initial name src? size?` | avatar letter or photo. |
| `Swatch material`, `DocIcon type` | stone texture square, document-type icon. |
| `Loading` | "Yuklanmoqda…" |
| `Empty` | dashed box with a sentence: what is missing and how to add it. |
| `ErrorBox error` | red box with the `ApiError` message (already Uzbek from the server). |

## Confirm window (`components/Confirm.tsx`)

```tsx
import { askConfirm } from '../components/Confirm';

// delete (red)
if (await askConfirm({ text: `«${w.name}» ishi o'chiriladi.` })) del.mutate(w);
// an ordinary step (gold)
if (await askConfirm({ title: "Obyektni to'liq topshirasizmi?", ok: 'Ha, topshirish', tone: 'primary' })) act.mutate(…);
```

Fields: `title?` (default "Haqiqatan ham o'chirmoqchimisiz?"), `text?`, `ok?` (default "Ha, o'chirish"),
`tone?: 'danger' | 'primary'`. Resolves `false` on "Bekor qilish", Esc or a tap outside. `<ConfirmHost />` is
mounted once in `main.tsx`; do not mount another.

A bigger window of your own (a form in a modal): copy the `undo` dialog in `components/KeeperDesk.tsx` —
`fixed inset-0 z-30 grid place-items-center bg-black/60 p-4`, inner section, stop click propagation
inside. Give the inner section **`glass desk-panel`**: `desk-panel` alone is styled only on a computer
(`html.keeper-desk`), so on a phone it would be see-through; `glass` covers the phone.

## Helpers outside ui.tsx

| File | What |
|---|---|
| `format.ts` | `som(v)` "1 250 000 so'm", `moneyOnly`, `num`, `qty(v, unit)`, `signed`, `date(iso)`, `today()`, `dayInput`; label maps `UNIT`, `MATERIAL`, `ROLE`, `roleName`, `PAY`, `DOC`, `DOC_ICON`, `STAGE`, `STAGE_ORDER`, `REGION`. |
| `phone.ts` | `phoneShow` (display), `phoneDigits`, `phoneMask`, `phoneError`. |
| `geo.ts` | `pointOf(url)`, `linkOf`, `canGps()` (https only), `here()`, `taxiLink`, `placeName`. |
| `api.ts` | `api<T>(path, { method?, body? })`, `ApiError` (`status`, `maintenance`). |
| `auth.tsx` | `useAuth()` → `me`, `login`, `logout`. |
| `desktop.ts` | `useIsDesktop()` — wide screen **and** fine pointer, never inside the phone app. |
| `outbox.ts` | `sendOrQueue(path, body, title)` for documents that must survive no signal; `useOutbox`. |
| `afterSave.ts` | `useAfterSave()` — where to go after a stock document is saved. |
| `stone.ts` | `useStoneOptions()`, `colorsFor`, `sizesFor` — the owner-edited stone lists. |
| `textsize.ts` | the letter size chosen in Profil; sizes in `rem` follow it, so prefer `text-sm`/`rem` over `px` for text. |
