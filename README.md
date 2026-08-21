# Horizon Outdoors — E-Commerce Performance Report

A GA4 / Looker Studio–style marketing analytics report, built as a single self-contained HTML file. Created as a portfolio piece to demonstrate BI dashboard design: KPI reporting, cohort analysis, and AARRR funnel analytics — all with synthetic data for a fictional outdoor-gear brand.

**Live demo:** https://claude.ai/code/artifact/e9e3a2fa-4b90-4ae8-b284-a1743ec30ba7

![Overview tab preview](preview-overview.png)

## What's inside

The report has three tabs, mirroring how a real analytics/growth team would structure a Looker Studio or GA4 report:

**Overview** — headline KPIs (sessions, transactions, conversion rate, revenue), 30-day trend lines vs. the prior period, a channel performance table, age-group demographics, top landing pages, and a geographic breakdown.

**Cohort Analytics** — conversion rate per user over time, a daily new-vs-returning visitor table, visitor composition, and a country-level breakdown.

**Funnel Analytics (AARRR)** — the report is organized around the Acquisition → Activation → Retention → Revenue → Referral framework, ending in a funnel visualization from session to completed purchase.

## Why it's built this way

- **Single HTML file, zero backend.** All data is embedded as JSON and rendered client-side with Chart.js — open `dashboard.html` directly in a browser, or serve it with GitHub Pages. No build step, no server, no API keys.
- **Sortable tables, tabbed navigation, hover tooltips** — the interactive touches a stakeholder-facing dashboard needs.
- **Synthetic data, generated deliberately.** `generate_data.py` produces the full dataset (traffic, revenue, cohorts, funnel stages) with realistic seasonality and noise — re-run it any time for a fresh dataset, or swap in a real GA4/BigQuery export using the same schema (see `data.json` for the shape).
- **Design system, not defaults.** Color palette follows a validated categorical scheme (colorblind-safe contrast checks), IBM Plex Sans/Mono for a data-dense but legible UI, and a dark theme suited to an always-on reporting screen.

This report is *inspired by* a real Looker Studio dashboard I was shown as a reference, but every layout choice, metric set, and line of code here is original — rebuilt from scratch with different data, branding, and structure to demonstrate the underlying skill rather than reproduce someone else's work.

## Files

| File | Purpose |
|---|---|
| `dashboard.html` | **The report — open this in any browser.** Fully self-contained; nothing else here is required to view it. |
| `generate_data.py` | Generates `data.json` (synthetic dataset) with a fixed random seed for reproducibility. |
| `data.json` | The dataset embedded in the report. |
| `template.html` | The HTML/CSS/JS shell (charts, tables, styling) with placeholders for the data and chart library. |
| `chart.umd.js` | Chart.js, vendored locally so the build has no network dependency. |
| `build.py` | Splices `chart.umd.js` and `data.json` into `template.html` to produce `dashboard.html`. |

## Running it

```bash
# just open the finished report
open dashboard.html      # macOS
start dashboard.html     # Windows
xdg-open dashboard.html  # Linux
```

To regenerate with a fresh synthetic dataset, or after editing `template.html`:

```bash
python3 generate_data.py   # writes a new data.json
python3 build.py           # rebuilds dashboard.html
```

## Stack

Vanilla HTML/CSS/JS, [Chart.js](https://www.chartjs.org/) for charting, Python for data generation. No frameworks, no dependencies beyond Chart.js.

---
*Built by Nishant Kapil as a portfolio sample. All data shown is synthetic.*
