# Atlassian Marketplace Keywords Visualization

Interactive, browser-only dashboard for exploring Atlassian Marketplace search data. Turn monthly Excel exports into animated bar chart races, keyword trend lines, zero-result overviews, and heatmaps. Works entirely on the client with no build step or backend.

Site is live at https://rustem-shiriiazdanov.github.io/atlassian-marketplace-keywords/

## Overview

The app consumes two spreadsheets:

- **Popular Search Keywords** – top search queries with percentage share
- **Zero‑Result Keywords** – queries that returned no apps, with counts

With these inputs the site provides six linked pages:

- **This month** (`index.html`) – a monthly brief: a headline written from the numbers (one story, always about meaningful queries: an unusual spike at #1, a record high or low in searches that found no apps, a new #1, or a long run at the top), four key figures, the top ten, the biggest climbers, searches that found no apps per month and the queries that most often found nothing. `index.html?month=YYYY-MM` opens any earlier issue as it looked then.
- **Month by month** (`month-by-month.html`) – every chart: the month-by-month race, searches that found no apps, the biggest queries over the years and the empty-search heatmap. A **Charts show** filter focuses all charts on picked queries.
- **Keyword Explorer** (`keyword-explorer.html`) – one query or a few, month by month: share of searches, top-500 rank and empty searches.
- **Archive** (`archive.html`) – every monthly issue with its #1 query and empty-search total.
- **Method** (`method.html`) – where the numbers come from, what they mean, breaks in the data and which queries count as meaningless.
- **About** (`about.html`) – who makes the site.

All pages follow the system light or dark theme. Shared styles live in `assets/site.css` and shared helpers (loading workbooks, cleaning queries, month labels) in `assets/common.js`.

Data handling: partial monthly reports (December 2021, and the November 2023 zero-result report) are shown as published and marked; ranks are only compared between two full reports; months whose zero-result total is far below their neighbours (Oct and Dec 2023) are marked; visually identical query variants are folded together. Every query is shown as Atlassian reports it by default. A **Hide meaningless queries** checkbox (on This month, Month by month, Keyword Explorer, Archive and Method; remembered in the browser) leaves out bot noise: queries with no letters or digits, long digit strings such as `1234`, HTML tags, pasted links and e-mail addresses, and script or SQL injection attempts. Queries whose first time in the top 500 was already in the top ten are marked **Sudden debut** on This month (worked out from the reports, no list to maintain) but never hidden. Totals are always added up from the rows shown. In November 2024 broad queries such as "automation" lost most of their share in one month, as Atlassian rolled out its redesigned Marketplace with autocomplete; charts mark that month, and the biggest-queries chart on Month by month starts after it by default (the heatmap and the Keyword Explorer show the last 12 months).

The **Keyword Explorer** keeps the API metrics distinct while placing them on synchronized monthly timelines:

- Search share as a percentage of all Marketplace searches
- Direct Marketplace top-500 rank from the report; months where a query is outside the top 500 show as gaps in the charts (also with the three-month average) and **Outside top 500** in the CSV; combined groups have no rank
- Raw zero-result counts, never presented as a rate
- Exact-query comparison or contains-any/contains-all aggregation
- Date presets, three-month averages, URL state, CSV export, PNG export, and fullscreen charts

## Quick Start

### 1. Use Demo Data
1. Open `month-by-month.html?debug` (the demo and smoke-test buttons only show in debug mode).
2. Scroll to **Use your own data** and click **Load demo data**.
3. Press **▶ Play** to start the race.

### 2. Upload Your Data
1. Open `month-by-month.html` and scroll to **Use your own data**.
2. For each file tile choose the proper spreadsheet:
   - **Popular Search Keywords**: `.xlsx` with `Raw` sheet containing `month`, `keyword`, `percentage`, `rank`
   - **Zero‑Result Keywords**: `.xlsx` with `Raw` sheet containing `month`, `keyword`, `count`. Optional `Monthly_Summary` sheet with `month`, `sum_count`
3. Use the **Charts show** filter to narrow charts to particular terms (optional). Files are read in the browser and never uploaded.

To perform focused analysis, open `keyword-explorer.html` or select the **Keyword Explorer** tab. Its default workbooks load automatically; select exact queries or switch to the contains mode.

### 3. Load Default Files
If the files below exist they autoload on startup or via **Reload repository data**:
- `./data/source_search_keywords_marketplace.xlsx`
- `./data/zero_result_keywords_marketplace.xlsx`

### 4. Run Smoke Tests
Open `month-by-month.html?debug` and click **Run smoke tests** to verify required elements render. On the Keyword Explorer run `KeywordExplorer.runSmokeTests()` in the console.

## Data Format

### Popular Search Keywords
- **Sheet**: `Raw`
- **Columns**: `month` (YYYY-MM-DD or Excel date), `keyword`, `percentage`, `rank`
- `percentage` is the keyword's share of all Marketplace searches; `rank` is its direct position in the monthly top-500 report

### Zero‑Result Keywords
- **Sheet**: `Raw`
- **Columns**: `month`, `keyword`, `count`, `rank`
- **Optional Sheet**: `Monthly_Summary` with `month`, `sum_count`

## Features & Controls

### This month
- **Look up a query** in the header: suggestions open the query in the Keyword Explorer; Enter on text with no match opens every query that contains all of its words
- Earlier issues with ← / → links; every query name links to the Keyword Explorer
- Searches that found no apps: **12 months**, **24 months** or **All years**
- Empty-search heatmap with **Show values** and a Total column
- **Hide meaningless queries** switch

### Month by month
- **Charts show** filter to focus every chart on picked queries
- **Hide meaningless queries** switch (shared with the other pages)
- Race: **Top 5–20** queries, **0.5× / 1× / 2×** speed, **▶ Play / ⏸ Pause** and a month slider
- Searches that found no apps: **Total per month** or **By query**
- Biggest queries over the years: **3–10** queries, **Since Nov 2024** or **All years**
- Empty-search heatmap: **10–30** queries; **Since Nov 2024**, **12 months**, **All years** or a custom From/To range; **Show values** (greyed out when the cells are too narrow for numbers, e.g. All years on a laptop or a phone)
- Each chart opens full screen with its data table or downloads as PNG; **Share** shares the page
- **Use your own data** reads your own exports in the browser; `?debug` adds **Load demo data** and **Run smoke tests**

### Keyword Explorer
- Searchable exact-query picker with removable selection chips
- Contains-any and contains-all aggregation with an inspectable matched-query list
- Separate comparison or combined share/count group mode
- Synchronized search-share, Marketplace-rank, and zero-result timelines
- 6-, 12-, 24-month and All presets plus custom month selection
- Three-month average toggle for share and zero-result series
- Comparison table with current and best ranks, share changes, peaks, and zero-result totals
- Shareable URL state plus filtered CSV and chart PNG exports (CSV cells that could run as spreadsheet formulas are prefixed with `'`)

## Technical Notes
- Pure JavaScript with **ECharts 5.5.0** and **XLSX** libraries
- Newsreader (headlines and numbers) and Public Sans (text) from Google Fonts, with system-font fallbacks
- Light and dark themes from CSS custom properties; charts read the same tokens
- Responsive layout for desktop and mobile; respects reduced-motion settings
- Every element that shows report data has its own loading state (placeholder, progress card or spinner), and says so if the reports can't be loaded
- Links are plain `href`s in the HTML; nothing rewrites them at runtime
- Sequential CDN fallbacks for robust loading
- Automatic default file loading on GitHub Pages
- Built‑in smoke tests to confirm rendering
- No server or build step required

## Browser Support
Modern browsers such as Chrome, Firefox, Safari, Edge, and mobile equivalents with JavaScript enabled.

## Troubleshooting
- **Charts not loading**: check console, ensure JavaScript enabled, refresh to try next CDN
- **Data not showing**: confirm sheet names, date formats, and numeric fields
- **File upload issues**: use `.xlsx`/`.xls`; large files may exhaust memory
- **Demo not working**: open `month-by-month.html?debug` and click **Run smoke tests** for diagnostics

## File Structure
```
atlassian-marketplace-keywords/
├── index.html                    # This month (monthly brief; ?month=YYYY-MM for earlier issues)
├── month-by-month.html           # All charts
├── keyword-explorer.html         # Focused keyword analysis page
├── archive.html                  # Every monthly issue
├── method.html                   # Sources, definitions, data breaks, meaningless queries
├── about.html                    # About the author
├── assets/
│   ├── site.css                  # Shared design system (light and dark)
│   └── common.js                 # Shared data loading and helpers
├── README.md                     # Documentation
├── data/                         # Optional default spreadsheets
│   ├── source_search_keywords_marketplace.xlsx
│   └── zero_result_keywords_marketplace.xlsx
└── img/                          # Static assets
    └── actonic.svg
```

## Usage Tips
1. Use 6–24 months of data for smooth animations
2. Limit to top 20–30 keywords for clarity
3. Keep date formats consistent
4. Preserve original column names
5. Large (>50 MB) files can slow down the browser

