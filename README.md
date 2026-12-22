# PopHIVE measles resources page

**Live page: https://measlesinfo.org/** (also served at www.measlesinfo.org and measlesinfo.pophive.org)

Hosted on Cloudflare (Workers static assets, project `measlesinfo`, see `wrangler.jsonc`). Every push to `main` runs `.github/workflows/cloudflare.yml`, which deploys the `dist/` folder (data files live in `dist/data/`, so they are served at `/data/` and work the same when testing locally). The site is no longer served by GitHub Pages.

A single static page, `dist/index.html` (logos in `dist/logos/`), with:

1. A prominent link to the [Yale VMoC Measles Special Reports](https://speakerdeck.com/ysph_vmoc), plus a "Latest report" link read from the VMoC manifest.
2. Links to the AAP's December 2026 guidance on an early MMR dose ("Dose 0") for some infants 6–11 months: the [AAP News article](https://publications.aap.org/aapnews/news/36886) and the [Red Book Emerging Issue Brief](https://publications.aap.org/redbook/resources/36740/).
3. A state-level map of measles activity and early-MMR public health advisories. States with 50 or more cases in the past 4 weeks (from the [Johns Hopkins U.S. Measles Tracker](https://publichealth.jhu.edu/ivac/measles-tracker) state series) or a cited state or local early-MMR advisory receive a clickable caution icon that filters the table below to show the state total, live [Yale VMoC](https://speakerdeck.com/ysph_vmoc) situation brief, statewide guidance, and counties of concern.
4. A county map of kindergarten MMR coverage (Washington Post data, from the PopHIVE/Ingest childhood immunization bundle).
5. A county map of MMR coverage among young children from state immunization registries (PopHIVE/state_iis_scrapers).

The page fetches most data from GitHub each time it opens, so it updates when the source repos update. Curated state and county early-MMR health advisories are written by hand in `dist/data/health_alerts.js`, which the page loads (`dist/index.html` references `dist/data/health_alerts.js`). `dist/data/health_alerts.csv` is a hand-maintained copy for review and citation links; the page does not read it, so update both files together. `data/` sits at the repo root and is only copied into `dist/` at deploy time. To preview locally, copy `data/` into `dist/data/` (don't commit that copy) and serve `dist/` with a static server.

Dose-0 state guidance lives in `dist/data/json/dose0_guidance/dose0_summary_table_web.json`, which the page loads. It is updated through the web edit form (see the end of this file), and each edit arrives as a pull request.

## Data loaded at page view

| What | URL |
|---|---|
| JHU county cases (weekly new cases, weeks ending Saturday) | `PopHIVE/Ingest/main/data/bundle_measles/dist/measles_county.parquet`, rows with `source == "jhu_measles_cases"` |
| JHU state cases (weekly new cases, weeks ending Saturday) | `PopHIVE/Ingest/main/data/bundle_measles/dist/measles_state.parquet`, rows with `source == "jhu_measles_cases"` |
| VMoC report list, for the "Latest report" link and week matching | `PopHIVE/VMOC_Measles/main/raw/manifest.csv` |
| VMoC extracted report text, for state situation briefs | `PopHIVE/VMOC_Measles/main/data/json/reports/<report_id>.json` |
| Curated state and county early-MMR health advisories | `dist/data/health_alerts.js` (also saved as `dist/data/health_alerts.csv` for review) |
| Kindergarten MMR coverage | `PopHIVE/Ingest/main/data/bundle_childhood_immunizations/dist/wapo_vax_counties.parquet` |
| Connecticut planning-region ↔ county crosswalk | `dist/data/ct_crosswalk.csv` (2020 Census town-population weights embedded in `dist/index.html`) |
| Registry (IIS) MMR coverage | `PopHIVE/state_iis_scrapers/main/data/iis_<state>/standard/*.csv.gz`, one file per state (list in `IIS` in the script) |
| State and county boundaries | `us-atlas@3.0.1/counties-albers-10m.json` (jsDelivr) |

Libraries: d3 7.9.0, topojson-client 3.1.0, hyparquet 1.33.1 (for reading parquet in the browser).

## How the state caution map and table work

Case counts come from the [Johns Hopkins University U.S. Measles Tracker](https://publichealth.jhu.edu/ivac/measles-tracker) (`CSSEGISandData/measles_data`), ingested as weekly new laboratory-confirmed cases per state (`measles_state.parquet`) and per county (`measles_county.parquet`) for weeks ending Saturday (from January 2025). For the selected week T:

- **Past week** = cases in week T
- **Past 4 weeks** = cases in weeks T, T−7, T−14, and T−21 days
- **Since Jan 2025** = all cases from the first week of the series through T

All states are shaded neutral gray on the map. A state receives a **clickable caution icon** when either:

1. Its 4-week state total in `measles_state.parquet` is **50 or more** (read directly from the state table, not summed from county rows), or
2. The state or any county within it has a cited early-MMR (6–11 months) public health advisory in `dist/data/health_alerts.js`.

Clicking a state's caution icon (or its filter pill / table row) highlights the state on the map and filters the table below to display:

- The **state-level totals** (`measles_state.parquet`), any **cited statewide early-MMR guidance** (with direct primary-source citations on every claim), and the **Yale VMoC state situation brief** drawn live from `PopHIVE/VMOC_Measles`.
- Every **county of concern** in that state: all counties with **1 or more cases in the past 4 weeks** (`measles_county.parquet`) plus any county with its own cited county-level advisory (even if it reported 0 recent cases).

The first 3 weeks of the series (Jan 18–Feb 1, 2025) are left out of the week selector so every listed week has a full 4-week window. A week ending today or later is labeled "in progress".

State totals in `measles_state.parquet` include cases reported without a county. In the county series (`measles_county.parquet`), cases reported for a multi-county health district or region are placed in one county, usually the largest, and most cases reported without a county are omitted from county-level counts.

## Registry (IIS) map: which measure per state

The map uses one MMR measure per state, about age 2 (19–35 months, 24 months, 2 years, or 3 years for Oklahoma). Each state uses its latest data date. The `IIS` array in the script sets the file, column, and age filter for each state; Wisconsin uses `data_child_adolescent.csv.gz` (24 months). Data dates range from 2019 (Montana) to 2026.

Not shown, and listed on the page:

- **Tennessee**: the ages 2–3 MMR rate has a county median of about 41%. That looks like a different denominator or method, not real coverage.
- **Washington**: `iis_infant_mmr_rate` and `iis_child_mmr_rate` hold values in the thousands to millions. This is an upstream scraper issue worth fixing in state_iis_scrapers.
- **Texas, West Virginia**: dose counts only, no rates.

Cleaning applied to both coverage maps:

- North Dakota's rates are stored as proportions, so they are multiplied by 100. The page does this automatically for any state whose maximum value is ≤ 1.5.
- Rows with `suppressed_flag == 1` are dropped.
- County values under 20% are treated as data errors and not shown. Today that removes 3 Iowa values (about 1%) and 2 Georgia kindergarten values (0% and 4%). The page reports the count.

## Connecticut planning-region to county crosswalk

Connecticut kindergarten MMR coverage in `wapo_vax_counties.parquet` is reported for Connecticut's 9 modern planning regions (`09110`–`09190`, adopted as Census county equivalents in 2022), whereas `us-atlas@3.0.1/counties-albers-10m.json` uses the 8 historical county polygons (`09001`–`09015`). Because none of Connecticut's 169 municipalities is split across either boundary set, `dist/index.html` maps planning-region kindergarten rates onto the 8 county polygons using exact 2020 Census town-population weights (saved for reference in `dist/data/ct_crosswalk.csv`, built from the [CTData Collaborative 2022 Crosswalk](https://github.com/CT-Data-Collaborative/2022-tract-crosswalk) and [U.S. Census Bureau subcounty population data](https://www2.census.gov/programs-surveys/popest/datasets/2020-2023/cities/totals/sub-est2023_9.csv)). Hovering any Connecticut county on the kindergarten map displays both the weighted county MMR rate and its constituent planning regions and population shares. (Connecticut's state case total is read directly from `measles_state.parquet`, and `CT_PLANNING_REGIONS` also labels any planning-region codes in `measles_county.parquet`.)


Edits submitted by approved users via https://measles-edit.daniel-weinberger.workers.dev/