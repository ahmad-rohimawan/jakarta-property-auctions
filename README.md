# Jakarta & Neighboring Cities Property Auctions

**English** · [Bahasa Indonesia](README.id.md)

**A single-file, zero-backend dashboard that turns the public [lelang.go.id](https://lelang.go.id/) auction catalogue into a clean, filterable table, ready for Excel.**

![Dark theme, desktop](docs/screenshot-dark.png)

**[Open the live demo](https://ahmad-rohimawan.my.id/jakarta-property-auctions/)**

> Screenshots use sample data.

---

### About this project
I don't come from a coding background. I built this by working with AI (Claude), one request at a time, to see whether someone without a programming career could ship something genuinely useful. Public auction data is open to everyone but awkward to use, and I wanted to make it easier for ordinary people to read, compare and decide for themselves. I'm using AI as a way to learn, build and make everyday processes simpler, and this repository is part of that learning journey. Feedback and suggestions are very welcome.

### Why this exists
Browsing government property auctions on lelang.go.id means opening lot after lot. You can't see location, deposit, limit value, estimated cost and deadline side by side, and you can't export them. This page does that in one click: pick a city, sort, filter, download.

### What you get
- **One click, full picture.** Fetches every land, house and apartment lot up to Rp2 billion across all five Jakarta administrative cities plus Bekasi City, Depok City, Tangerang City and South Tangerang City. Regencies (kabupaten) are not included.
- **Clean columns.** Type, city, sub-district (*kelurahan*), district (*kecamatan*), postal code, area (m²), bid deposit, limit value, estimated cost, deposit deadline, auction deadline, days left, land title (SHM, SHGB, ...) and a direct link to each lot.
- **Estimated cost.** Limit value plus 2% auction fee (*Bea Lelang*).
- **Filter and sort.** City, district, text search, limit range, deadline window, property type. Sort on any column. The header stays visible while you scroll.
- **Export.** Download as Excel (clickable links, currency formats) with a CSV fallback.
- **Dark and light theme**, **English and Bahasa Indonesia**, responsive from phone to widescreen, and keyboard and screen-reader friendly controls.

| Dark | Light | Mobile |
|---|---|---|
| ![](docs/screenshot-dark.png) | ![](docs/screenshot-light.png) | ![](docs/screenshot-mobile.png) |

### Quick start
1. Download `index.html` (or use the live demo).
2. Open it in a normal browser (Chrome, Edge, Safari, Firefox).
3. Press **Fetch auction data**.

No install, no build step, no server, no account.

### How it works
```
Your browser ──► api.lelang.go.id (public catalogue + lot detail)
      │
      └─► parse address → match against postal-code data → table → Excel
```
Everything runs in your browser. The page has no backend and no analytics, and it stores only your theme and language choice locally.

Engineering notes, for the curious:
- **Reverse-engineered public API.** The catalogue endpoint is queried once with a large page size and de-duplicated by lot ID, because small page sizes returned duplicate and missing lots when many lots tie on the same limit value.
- **Address parsing.** Free-text addresses are parsed for sub-district and district with tolerance for typos and abbreviations (`Kel.`, `Kelurahan`, `Kelurhan`, missing spaces), then matched to the public Indonesia-Postal-Code dataset (pentagonal) using normalised keys and fuzzy matching (Levenshtein distance). When the sub-district is missing, a text search over known names is the fallback.
- **Concurrency control.** Lot details are fetched through a small worker pool with retry.
- **Vanilla JavaScript.** No framework and no dependencies except an optional Excel library loaded on demand.
- **i18n without a library.** A small dictionary layer for UI text, dates, number formats and exports.
- **Tested** with unit tests, a headless-browser (Playwright) run with mocked APIs, and a check against the live catalogue (494 lots across nine cities on 7 December 2026, with sub-district, district and postal code filled for all new-city lots).

### Limits you should know
- **Unofficial.** It relies on the same public API the lelang.go.id site itself uses. If that changes, the page may stop working until it is updated.
- **Postal codes are inferred**, not official lot data. They come from the address when written, otherwise from the public Indonesia-Postal-Code dataset by sub-district, and may differ from current conditions. Lots without a sub-district in the address show `-`.
- **Estimated cost is a simple estimate** (limit value plus 2%), not a quote.
- **Always verify on lelang.go.id** before bidding. This tool is not financial or legal advice.

### Feedback and requests
Suggestions and other requests are welcome. Please email [mail@ahmad-rohimawan.my.id](mailto:mail@ahmad-rohimawan.my.id).

### Disclaimer
Not affiliated with, endorsed by, or connected to DJKN, KPKNL or lelang.go.id. Data belongs to its original publisher.

### Credits
Postal-code data: [pentagonal/Indonesia-Postal-Code](https://github.com/pentagonal/Indonesia-Postal-Code). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the license and related sources, including [edwin/database-kodepos-seluruh-indonesia](https://github.com/edwin/database-kodepos-seluruh-indonesia/). Built together with Claude (Anthropic).

### License
MIT. See [LICENSE](LICENSE).
