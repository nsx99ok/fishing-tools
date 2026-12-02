# Fishing Tools

Free, offline-capable fishing calculators. No accounts, no ads, no server, no tracking.

**Live:** https://nsx99ok.github.io/fishing-tools/

## Why this exists

Most solunar/"best fishing time" calculators online are one of two things: an ad farm that
gates the answer behind a signup, or a mobile app charging a subscription for what is a
few hundred lines of astronomy. The calculation is not hard. This site just does it.

The differentiator is **lunar altitude at the peak of each window**. Every competitor gives
the same four windows per day and never tells you how strong they are. Altitude correlates
with how much gravitational pull the moon is actually exerting on that spot at that moment —
so the same date scores differently by latitude:

| Date (2026-12-02) | Latitude | Peak score |
|---|---|---|
| Houston, TX | 29.8°N | 71 |
| Mille Lacs, MN | 46.3°N | 54 |
| London, UK | 51.5°N | 48 |

That "why is today only a 54" answer is the thing a scraper site cannot generate, and it is
the content moat.

## Structure

```
index.html                      landing page + roadmap
robots.txt                      all crawlers allowed, incl. AI crawlers
sitemap.xml                     update lastmod when content changes
<indexnow-key>.txt              IndexNow ownership proof — do not delete
assets/
  astronomy.browser.min.js      astronomy-engine (MIT, Don Cross) — 116 KB
  fishing.js                    all calculation logic, IIFE, no globals
  style.css                     design system (CSS variables), no framework
tools/
  best-fishing-time.html        the solunar calculator
```

## Tech decisions

- **Zero backend.** Everything computes in the browser via
  [astronomy-engine](https://github.com/cosinekitty/astronomy) (MIT). No API keys, no hosting
  cost, works with the phone in airplane mode on the water. Coordinates never leave the device.
- **No framework.** Hand-written CSS variables + flex/grid. Total page weight is under 170 KB
  including the astronomy library, so it stays fast on a bad connection.
- **Static hosting.** GitHub Pages today; the same tree drops onto Cloudflare Pages or any
  static host unchanged because every reference is relative.

## Adding a new tool

1. Put the HTML in `tools/`, reference `../assets/style.css` (relative — never absolute, the
   site is served from a subpath).
2. Put logic in `assets/<name>.js` wrapped in an IIFE; read inputs from the DOM, write results
   to the DOM, no globals.
3. Add it to the `Calculators` grid in `index.html`, and to `sitemap.xml`.
4. Every tool page needs: unique `<title>`, unique meta description, `<link rel="canonical">`,
   and a `WebApplication` JSON-LD block with `price: 0`.
5. Probe the URL with `curl -s -o /dev/null -w '%{http_code}'` after deploy before claiming done.

## Verification standard

Numbers on this site are checked against an independent source, not eyeballed:

- Moonrise/moonset/overhead for Houston 2026-12-02: `01:06 / 13:22 / 07:18` — matches
  timeanddate.com to the minute.
- Moon phase geometry is verified by pixel statistics on the rendered canvas, not by looking at
  it: new moon → both halves dark; first quarter → right half lit; full → both lit; last
  quarter → left half lit.
- Spring-tide factor tracks phase: new 99%, first quarter 10%, full 99%, last quarter 20%.

If a number here is wrong, that is a bug. Open an issue.

## Not legal advice

Nothing here replaces your state's published fishing regulations, and solunar timing does not
predict whether fish will bite. It is a scheduling aid — weather, water temperature and
barometric pressure outrank the moon on any given day.
