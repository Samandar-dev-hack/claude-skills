# Performance — Core Web Vitals

## Contents
- Targets
- LCP (loading)
- INP (responsiveness)
- CLS (visual stability)
- Bundle and network
- Measuring

## Targets

Measured at the **75th percentile** of real page loads, separately for mobile and desktop.

| Metric | Good | Poor | Measures |
|---|---|---|---|
| LCP — Largest Contentful Paint | ≤ 2.5 s | > 4 s | when the main content is visible |
| INP — Interaction to Next Paint | ≤ 200 ms | > 500 ms | how fast the page reacts to taps/clicks/keys (replaced FID in 2024) |
| CLS — Cumulative Layout Shift | ≤ 0.1 | > 0.25 | how much things jump around |

Budget for a typical mobile page: JS ≤ ~170 KB gzipped on first load, main image ≤ ~200 KB, fonts ≤ 2 files.

## LCP

- Find the LCP element (usually the hero image or heading). Don't lazy-load it; give it
  `fetchpriority="high"`; preload it if it is a CSS background or comes late.
- Images: modern formats (AVIF/WebP), `srcset` + `sizes`, correct dimensions, compressed.
- Fonts: at most **2 font files** needed above the fold (a variable font counts as one file per style);
  `font-display: swap`, preload them, subset (Latin + Cyrillic only if the text needs it). Prefer
  self-hosting via `@fontsource/<family>` (no third-party request, no CSP exception); a font CDN needs
  `preconnect` and a CSP `font-src`/`style-src` entry.
- Don't block rendering: critical CSS small, no render-blocking third-party scripts (`defer`/`async`).
- Server: compression (gzip/brotli), caching headers for hashed assets (`immutable`), a CDN for public sites;
  SSR/SSG for content pages where the framework supports it.

## INP

- Keep event handlers short: update UI first, do heavy work after (`requestAnimationFrame`, `setTimeout`,
  `scheduler.yield()` where supported) or in a Web Worker.
- React: avoid re-rendering big trees on each keystroke — local state, `memo` where measured,
  `useDeferredValue`/`useTransition` for filters and search, virtualise long lists (> ~200 rows).
- Debounce search inputs (~200–300 ms); never block the main thread for > 50 ms (long tasks).
- Give instant feedback on tap (pressed state, spinner, optimistic update).

## CLS

- Every image/video/iframe/ad slot has `width`+`height` or `aspect-ratio`.
- Reserve space for content that loads later (skeletons with the final size), banners, cookie bars.
- Don't insert content above what the user is reading; animate with `transform`/`opacity`, not
  `top`/`height`.
- Fonts: matching fallback metrics (`size-adjust`) or `font-display: optional` for body text.

## Bundle and network

- Split by route (`lazy(() => import(...))`, framework route splitting); load heavy libraries (maps,
  charts, PDF, editors) **only when opened**.
- Check bundle size after adding a dependency (`vite build` report, `source-map-explorer`); prefer small
  libraries and the platform (`Intl`, `fetch`, `<dialog>`, CSS) over packages.
- Cache API data (TanStack Query/SWR or the framework's loader cache); don't refetch on every mount.
- Paginate or virtualise long lists; send only the fields the screen needs.

## Measuring

- Lab: Lighthouse (Chrome DevTools, mobile profile, throttled), Performance panel for long tasks.
- Field: PageSpeed Insights / CrUX for public sites; `web-vitals` library to log real users' LCP/INP/CLS.
- Always test on a throttled mid-range phone profile, not only a fast desktop.
