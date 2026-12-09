# daily — cad / pems + lifelog + toys

oz's daily page: cad/pems tracker, lifelog, and small toys. a static site
with a `data.json` / `lifelog.json` backing it.

## files
- `index.html` — the daily page
- `data.json`, `lifelog.json` — cad/pems + lifelog data
- `toys/` — small toys: `speech-to-music`, `gigglebitch-embed`,
  `if-site` ("walk the site", a text-first way to explore
  casuconsulto.click)

## deploy

static site, no build step. from this directory:

    vercel deploy --prod --yes --scope ${VERCEL_SCOPE:-ozmos}

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed). then point the subdomain at the
project (porkbun CNAME to the per-domain `vercel-dns-017.com` target).

## config

one shared site config, `assets/shared/js/site-config.js`, holds the
three values that tie this site to oz's setup — a fork changes them
there and nowhere else:

- `themeKey` — the localStorage key the theme toggle and the head
  bootstrap use, on the daily page and every toy page. default
  `"casuconsulto-theme"`, shared with the other explorer/reader sites
  so the theme choice follows the reader across them. the toggle also
  honors a `data-storage-key` attribute on its `<script>` tag and
  `window.DIRECTION04_THEME_KEY`, in that order, before
  `SITE_CONFIG.themeKey`.
- `hubUrl` — the projects hub the `cd .. — back to the hub` link
  points at. default `https://casuconsulto.click`. the static link in
  the html carries the default so no-JS clients still get it.
- `siteUrl` — this site's own canonical url. default
  `https://daily.casuconsulto.click`. the gigglebitch-embed toy derives
  its `EMBED_BASE` from it. (this repo has no og meta tags yet — the
  og image + touch icon exist, the tags are a separate small job — so
  there is no og url to config-ify here.)

`VERCEL_SCOPE` — the vercel scope in the deploy line above
(default `ozmos`).
