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

    vercel deploy --prod --yes --scope ozmos

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed). then point the subdomain at the
project (porkbun CNAME to the per-domain `vercel-dns-017.com` target).
