# Redding Moving Systems — Website

A single-page, mobile-friendly site for **Redding Moving Systems** — residential, commercial and industrial movers based in Florence, SC.

- **Live phone:** (843) 206-2288
- **Address:** 677 S Jeffords St, Florence, SC 29506
- **Google Maps:** https://www.google.com/maps?cid=16591608313179198971
- **Google rating:** 4.4 ★

## Stack

Pure static HTML/CSS — no build step, no framework. Deploys to Vercel as-is.

```
.
├── index.html         # the entire site
├── images/            # 9 photos (hero, owner, 4 services, CTA, OG, logo)
└── vercel.json        # cache headers for /images and HTML
```

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```bash
python -m http.server 8080
# then visit http://localhost:8080
```

## Deploy

1. Push this repo to GitHub.
2. On [vercel.com/new](https://vercel.com/new), import the repo.
3. Framework preset: **Other** (no build needed). Leave Build/Output blank.
4. Click **Deploy** — Vercel serves `index.html` at the project root.

## Before publishing

Inline `CONFIRM` comments in `index.html` mark facts the owner should verify:
SC ORS Class E mover certificate number, USDOT/MC numbers (if interstate),
cargo and liability insurance carrier and limits, exact scope of commercial
and industrial work, service radius (Pee Dee towns), pricing approach,
business hours, a real business email for the form.

Testimonials are labeled placeholders — paste real Google reviews before
launch (the 4.4 Google rating is real).

## Image optimization

PNGs total ~18 MB. For faster mobile loads, compress to JPG/WebP at ~75–80%
quality (e.g. via TinyPNG or Squoosh) before going live.
