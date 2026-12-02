# Security, forms, i18n, SEO, testing

## Contents
- Security (OWASP for the frontend)
- Forms
- Internationalisation (Uzbek, Russian, English)
- SEO and sharing (public pages only)
- Testing
- Code quality

## Security

- **XSS:** frameworks escape text by default — keep it that way. Never pass user/API text to `innerHTML`,
  `dangerouslySetInnerHTML`, `v-html`, `document.write`; if HTML is truly needed, sanitize with DOMPurify.
- **URLs from data:** allow only `http:`/`https:`/`mailto:`/`tel:` in `href`/`src` (block `javascript:`).
- External links with `target="_blank"` → `rel="noopener noreferrer"`.
- **Secrets:** nothing secret in the frontend. Build-time env vars with public prefixes (`VITE_`,
  `NEXT_PUBLIC_`, `REACT_APP_`) end up in the JS anyone can read.
- **Auth tokens:** an HttpOnly, Secure, SameSite cookie set by the server is safest; a token in
  `localStorage` is readable by any XSS — if a project already does this, don't make it worse (no token in
  URLs, logs or error reports). Clear it on logout and on 401.
- **The frontend is not a security boundary:** hiding a button is a convenience; the server must check
  every permission.
- Headers to ask the backend/hosting for: `Content-Security-Policy`, `Strict-Transport-Security`,
  `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `frame-ancestors`/`X-Frame-Options`. A CSP in a
  `<meta>` tag is a fallback only: it cannot set `frame-ancestors`, `report-uri` or `sandbox` — those need the
  real HTTP header.
- **Public forms (no login):** a hidden honeypot field (`tabindex="-1"`, `aria-hidden`, `autocomplete="off"`)
  stops simple bots; real protection is server-side rate limiting (and a CAPTCHA only as a last resort —
  it hurts accessibility, WCAG 3.3.8).
- Dependencies: `npm audit` / `pnpm audit`; don't load scripts from random CDNs; pin versions.
- Personal data: collect only what is needed; no personal data in URLs, analytics or `console.log`.

## Forms

- `<form>` with `onSubmit` (Enter works), submit button `type="submit"`, others `type="button"`.
- Visible `<label>` for every field (placeholder is not a label); group related fields with `<fieldset>`/`<legend>`.
- Right `type`/`inputmode`/`autocomplete`: `email`, `tel`, `url`, `numeric`; `autocomplete="name"`,
  `"tel"`, `"email"`, `"street-address"`, `"one-time-code"`, `"new-password"`.
- Validate on the client for speed **and** on the server for truth; show server errors next to the field.
- While sending: show progress and prevent double submit; keep the input on error. Prefer
  `aria-disabled="true"` + a guard in the handler over the `disabled` attribute when the button has focus
  (a `disabled` button drops focus to `<body>`); `disabled` is fine if focus moves to a status message.
- **Dates:** an `<input type="date">` value is already the local day (`YYYY-MM-DD`). Never build "today" or
  `min`/`max` with `new Date().toISOString().slice(0, 10)` — that is the UTC day (in Tashkent, UTC+5, it is
  yesterday before 05:00). Use local parts (`getFullYear()`, `getMonth()+1`, `getDate()`) or
  `Intl.DateTimeFormat('en-CA', { timeZone: 'Asia/Tashkent' }).format(d)`.
- **Uzbek phone numbers:** `type="tel"`, `inputmode="tel"`, `autocomplete="tel"`; store as `+998` + 9 digits;
  show a fixed `+998` prefix and a mask like `90 123 45 67`; accept pasted numbers with spaces/dashes/`8`
  or `998` in front.
- Long forms: save drafts; mark optional fields rather than required ones when most are required.
- Money/quantities: show units; format with `Intl.NumberFormat`; send raw numbers/strings, not formatted text.

## Internationalisation

- `<html lang>` and `dir` set; all user-visible text in one place (i18n files or one constants module), not
  scattered literals, when the app has more than one language.
- Dates, numbers, currency via `Intl` (`new Intl.NumberFormat('uz-UZ', { style: 'currency', currency: 'UZS' })`),
  time zones explicit (e.g. `Asia/Tashkent`, UTC+5, no DST).
- Uzbek Latin: apostrophes `o'`, `g'`, `'` (U+02BB/U+02BC or plain `'`, but consistent); allow ~30 % longer
  text than English; don't build sentences from fragments — whole messages with placeholders.
- Plurals via `Intl.PluralRules` or the i18n library, not `count + "s"`.

## SEO and sharing (public pages)

- Unique `<title>` and `<meta name="description">` per page; one `<h1>`; meaningful URLs.
- `<meta name="viewport" content="width=device-width, initial-scale=1">` (never disable zoom).
- Open Graph / Twitter tags (`og:title`, `og:description`, `og:image` 1200×630) for link previews.
- Content that must be indexed should be server-rendered or prerendered; add `sitemap.xml`, `robots.txt`,
  canonical links, structured data (`application/ld+json`) where it fits.
- Logged-in app screens: `noindex`.

## Testing

- Unit/component: Vitest or Jest + Testing Library — query by role/label (`getByRole('button', { name })`),
  which also checks accessibility.
- End-to-end: Playwright for the main flows (login, create, delete with confirm), at phone and desktop size;
  add `@axe-core/playwright` for an automated a11y check.
- Test the unhappy paths: server error, no network, empty list, slow response.

## Code quality

- TypeScript strict; no `any` without a reason; types for API responses in one place.
- Components small and named after what they show; shared UI parts in one folder; no copy-pasted variants.
- ESLint (with `jsx-a11y` for React) + Prettier, or the project's own setup; fix warnings you introduce.
- Comments say **why**, not what.
