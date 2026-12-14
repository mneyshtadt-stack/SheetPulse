# SheetPulse

A personal investment portfolio and net-worth dashboard, built as a single HTML page.

**Live site:** https://mneyshtadt-stack.github.io/SheetPulse/ (sign-in required; the data is private)

## What it does

- **Portfolio:** holdings, today's change, total gain and a treemap, with intraday and range charts.
- **Net worth:** month-by-month net worth and how each part of it changed.
- **Performance:** total return, contribution by holding, and winners and losers for each period.
- **Payments and purchases:** bills, contracts and online orders with their delivery status.
- Works on desktop and phone, and can be installed as an app (PWA).

## How it works

- **The page:** one static HTML file served by GitHub Pages. There is no framework and no build step. Charts use [D3.js](https://d3js.org/) and CSV parsing uses [PapaParse](https://www.papaparse.com/).
- **The data:** it lives in private Google Sheets, never in this repository. The page reads the sheets through a small self-hosted Node.js proxy.
- **Access:** the proxy checks a Google Sign-In token on every request and serves only the one allowed account. A device can add Face ID or fingerprint unlock (WebAuthn) after a Google sign-in.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole dashboard: HTML, CSS and JavaScript |
| `manifest.json`, `sw.js`, `icon-*.png` | Installable app (PWA) |
| `logos/` | Logos shown next to each holding |
| `pulse-check.json` | Research notes shown in the Pulse Check panel |
| `proxy/` | Proxy modules and the installer for the server |

## Privacy

No portfolio values, amounts or personal records are stored in this repository. The spreadsheets aren't published to the web, and the page has no analytics.

This is a personal project, not investment advice.
