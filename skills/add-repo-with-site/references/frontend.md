# Frontend

React + TypeScript on Vite, at the root of the repo, or in `web/` when there is a backend.
Use the current versions (`npm create vite@latest -- --template react-ts`), Vitest for tests,
ESLint, and plain CSS with custom properties. Add libraries only when the brief needs them.

## Routing: real paths

The site is served from the root of its own domain, so `base: '/'` in `vite.config.ts`.

- Use React Router's `createBrowserRouter` / `BrowserRouter`, or a small History API router
  (`pushState` + `popstate`, plus a click handler that keeps same-origin `<a href="/…">` in-app).
  Every URL is a plain path. `#` is only for jumping to a spot on the same page.
- GitHub Pages knows nothing of client routes, so ship `dist/404.html` as a byte-for-byte copy
  of `dist/index.html`. Pages serves it for any unknown path, and the app reads the path and
  renders the page. Do it in the build with a small Vite plugin:

  ```ts
  {
    name: 'spa-404-fallback',
    apply: 'build',
    enforce: 'post',
    generateBundle(_options, bundle) {
      const page = bundle['index.html'];
      if (page?.type !== 'asset') throw new Error('index.html missing from the bundle');
      this.emitFile({ type: 'asset', fileName: '404.html', source: page.source });
    },
  }
  ```

  Deep links come back with HTTP status 404 but render normally. If a page must preview well
  in chats or rank in search, also emit `<route>/index.html` copies for its known routes.
- Make every asset URL root-absolute (`/favicon.svg`, `/manifest.webmanifest`, `/og-image.png`),
  so it still resolves from `/items/42`.

## Light and dark

- Define colors once as CSS custom properties on `:root`. Override them in
  `@media (prefers-color-scheme: dark)`, and set `color-scheme: light dark` so form controls
  and scrollbars follow.
- Add `<meta name="theme-color">` for each scheme (with `media="(prefers-color-scheme: …)"`).
- Images and icons must work on both backgrounds. Check text contrast in both themes (WCAG AA).

## Page basics

- `index.html`: a real `<title>`, a description, a viewport tag, and Open Graph and Twitter
  tags (`og:title`, `og:description`, `og:url`, `og:image` as an absolute
  `https://<subdomain>.ryangano.com/og-image.png` at 1200×630, with `og:image:alt`). Shared links
  show a card that way.
- `public/`: `favicon.svg`, `manifest.webmanifest` (`start_url: "/"`), `og-image.png`, and
  `CNAME` holding `<subdomain>.ryangano.com`.
- Phones: design for the brief's main device first. Tap targets at least 44px, no horizontal
  scroll at 375px wide, safe-area insets respected.
- Accessibility: semantic elements, labelled controls, a visible focus outline, and support for
  `prefers-reduced-motion`.

## Update notice

Every site tells a page left open that a newer version is out and offers a **Refresh** button.
Copy the working version from `RyanGano/push-n-pull-trivia`: `web/scripts/buildStamp.ts` (and
its test), `web/src/useUpdateAvailable.ts`, `web/src/components/UpdateBanner.tsx` (and its
test), the `buildVersion` plugin and `define` in `web/vite.config.ts`, and `web/src/build.d.ts`.

- **Stamp.** At build time, hash the app's inputs (`index.html`, the lockfile, `public/`, `src/`
  minus tests, `vite.config.ts`, the `VITE_*` values). Never the clock: a re-run deploy of the
  same code must not ask anyone to refresh. Bake it in with `define: { __BUILD_ID__ }` and emit
  it as `version.json` beside the bundle. Dev gets `'dev'` and never checks. Tests
  (`mode === 'test'`) get `'test'` so the banner can be tested.
- **Check.** Fetch `/version.json` with `cache: 'no-store'` and a `?t=` buster (Pages caches it
  for 10 minutes) on route change, on `visibilitychange`, and on `pageshow` with `persisted`.
  Check only while visible, at most once a minute, and not right at page load. No timer: a
  banner that appears while someone looks at a page pushes it down under their thumb. Once
  stale, stay stale: a failed check never hides the button again.
- **Show.** A banner in the flow at the top (not sticky, so it never covers content) with a
  Refresh button that calls `location.reload()`. Put it inside an always-present
  `role="status"` element, so screen readers announce it when it arrives. Use a banner, not a
  dialog, unless the brief says an old build must not keep running. Make sure a reload
  mid-task loses nothing the visitor would mind losing.
- The CSP needs nothing extra: `connect-src 'self'` covers `version.json`.

## Configuration in the bundle

Anything given to Vite (`VITE_*`) is public. API URLs and public client IDs go in GitHub
repository **variables**, never secrets, and never anything that must stay private.
