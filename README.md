<div align="center">

# Has AI taken a toll on US jobs?

**An interactive, reproducible labor-market analysis built entirely on Bureau of Labor Statistics data.**<br>
Pipeline · 13-exhibit Plotly dashboard · Flask app · bilingual (ES / EN) static site

[![Live site](https://img.shields.io/badge/live%20site-GitHub%20Pages-222?logo=github)](https://alanvaa06.github.io/unemployment_analysis/)
![Python](https://img.shields.io/badge/python-3.11%2B-3776ab?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.0%2B-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-6.0%2B-3f4f75?logo=plotly&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.0%2B-000000?logo=flask&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-0.14%2B-4051b5)
![Data: BLS](https://img.shields.io/badge/data-BLS%20API%20v2-0b5394)

[Live site](#live-site-github-pages) · [What's inside](#whats-inside) · [Quick start](#quick-start) · [Key findings](#key-findings-verified-from-the-data) · [Data sources](#data-sources) · [Development](#development)

</div>

---

Instrumented to ask one question: **since ChatGPT launched (Nov 2022), is there a detectable AI signal in employment, hiring, and unemployment?**

It pulls ~900 BLS series across five programs, caches them locally, joins external AI-exposure indices, and renders a single self-contained HTML report whose decompositions, distributions, and relationships **recompute in the browser** as you change the comparison dates.

> [!CAUTION]
> **Read with care.** Every exhibit shows correlation and timing, not causation. The 2022–2023 window also contains the post-pandemic tech-hiring unwind and the Fed's rate-hike cycle. The report is deliberately built to argue against itself (a magnitude check, a baseline-flip control, an education counter-example).

## At a glance

| | |
|---|---|
| **Series** | ~960 requested, ~930 returned, back to 1948 for the headline rate |
| **BLS programs** | CPS, LAUS, CES/SAE, JOLTS, OEWS |
| **AI exposure** | AIOE/AIIE + *GPTs are GPTs* |
| **Exhibits** | 13, with a live baseline ↔ compare date selector |
| **Outputs** | Self-contained HTML report · Flask app with refresh, PDF and Excel export · GitHub Pages snapshot |

```mermaid
flowchart LR
    R["Series registry<br/>(tagged, declarative)"] --> C["BLS API v2 client<br/>batching · budget aware"]
    C --> P["Revision-aware<br/>parquet cache"]
    P --> X["AI-exposure join<br/>AIOE/AIIE · GPTs-are-GPTs"]
    X --> Q["Data-quality gate"]
    Q --> D["Dashboard build<br/>13 Plotly exhibits"]
    D -->|"python app.py"| A["Local Flask app<br/>refresh · PDF · Excel"]
    D -->|"dashboard.publish"| G["GitHub Pages<br/>index.html (ES) · en.html (EN)"]
```

---

## What's inside

**Data pipeline** ([`unemployment_pipeline/`](unemployment_pipeline/)): a declarative, tagged series registry feeding a generic BLS API v2 client (full-history 20-year windowing, ≤50-series batching, daily-budget aware), a revision-aware parquet cache, an AI-exposure join (AIOE/AIIE + GPTs-are-GPTs), and a data-quality gate. ~960 series requested, ~930 returned, back to 1948 for the headline rate.

**Dashboard** ([`dashboard/`](dashboard/)): a light, editorial, single-file HTML report (Plotly) with **13 exhibits** that go well beyond simple time series:

| Exhibit | Type | What it shows |
|---|---|---|
| Where the jobs went | contribution **waterfall** | net job change decomposed by industry (sums to the total) |
| Distribution of industry change | **beeswarm** (~180 industries) | the full shape of change, colored by AI exposure |
| How the distribution shifted | **histogram** | AI-exposed industries' 12-month changes vs the rest |
| Does exposure predict job loss? | **scatter + live OLS** | the thesis on trial, with an honest (weak) R² |
| Information vs a control | **event study** | indexed to the ChatGPT anchor, pre-trend visible |
| Hiring freeze or active cuts? | **JOLTS quadrant** | openings change vs layoffs change by industry |
| A decade of change + breadth | **heatmap + diffusion** | YoY by industry and the share of industries growing |
| State dispersion | **percentile fan** | how unevenly slack spreads across states |
| Every state by ΔUR + tech share | **beeswarm** (52 states) | the geographic incidence |
| The education shield | **gap area** | high-school-minus-bachelor's unemployment gap |
| Beveridge curve | connected scatter | the labor market's round trip to balance |
| The stakes | occupation bubble | where exposed workers sit (2025 snapshot) |

Charts that depend on a comparison window recompute client-side from a **baseline ↔ compare** date selector (presets: 2019, ChatGPT, GPT-4).

**Local app** ([`app.py`](app.py)): a small Flask server that serves the dashboard and adds:

- **Refresh from BLS**: re-fetch the latest data (warns if the cache was refreshed recently, since these series update monthly), with a loading overlay.
- **API-key box**: enter a BLS key at runtime; otherwise it uses `BLS_API_KEY` from `.env`.
- **Save as PDF**: print-to-PDF with a clean print stylesheet.
- **Export data (Excel)**: one sheet per chart of the underlying numbers.

---

## Quick start

```bash
pip install -r requirements.txt          # pandas, pyarrow, requests, plotly, flask, openpyxl, python-dotenv

# 1) get a free BLS API key: https://data.bls.gov/registrationEngine/  (emailed instantly)
echo "BLS_API_KEY=your_key_here" > .env   # .env is gitignored

# 2) fetch the data (first pull ~1-2 min; re-runs are incremental and cheap)
python -m unemployment_pipeline fetch

# 3) build the dashboard
python -m dashboard.interactive_build      # writes output/dashboard.html

# 4) run the app (enables Refresh / PDF / Excel buttons)
python app.py                              # http://127.0.0.1:8765
```

> [!NOTE]
> `python -m unemployment_pipeline fetch` exits if `BLS_API_KEY` is not set. Once built, the dashboard also opens as a static file (`output/dashboard.html`), though the Refresh/Export buttons need the app.

The curated, live-verified series universe ships in [`data/reference/expanded_series.json`](data/reference/expanded_series.json), so you get the full detailed-industry coverage without re-running enumeration.

### CLI options

| Command | Options |
|---|---|
| `python -m unemployment_pipeline fetch` | `--geo {states, states-metros, include-counties}` (default `states-metros`) · `--history {max, 20y, since-2015}` (default `max`) · `--programs cps,laus,ces,jolts,oews` · `--budget N` (default 450) |
| `python -m unemployment_pipeline quality` | Re-run quality checks on cached data |

### Configuration

| Variable | Used by | Purpose |
|---|---|---|
| `BLS_API_KEY` | `unemployment_pipeline` CLI, `app.py` | BLS API v2 registration key (read from `.env`) |
| `PORT` | `app.py` | Local app port (default 8765) |

## Live site (GitHub Pages)

Published at **https://alanvaa06.github.io/unemployment_analysis/** (Spanish, default) and [`en.html`](https://alanvaa06.github.io/unemployment_analysis/en.html) (English).

Re-publish after a data refresh:

```bash
python -m dashboard.publish    # writes static index.html (ES) and en.html (EN) at repo root
git add index.html en.html && git commit -m "build: refresh published dashboard" && git push
```

The published page is a snapshot: the static build drops the server-only Refresh/Excel buttons (keeping client-side PDF). Live BLS refresh and Excel export remain in the local app (`python app.py`).

---

## Key findings (verified from the data)

- **Information employment peaked the exact month ChatGPT launched** (Nov 2022): −332k jobs / −10.7% since, yet only −3.7% below 2019, so most of the decline is post-ChatGPT.
- **Computer systems design peaked the exact GPT-4 month** (Mar 2023).
- **The verdict flips with the baseline**: software publishers are +35% from 2019 but flat from 2022. The date control makes that fragility explorable.
- **Information openings −61% with layoffs +43%**: active cutting, not a quiet freeze.
- **AI-exposed industries' 12-month changes sit a full distribution to the left** of the rest.
- **The education premium narrowed**, but graduates still hold the lower unemployment rate.

These are correlations with a striking timing coincidence, not identified causal effects.

---

## Data sources

- **BLS**: CPS (LN), LAUS (LA), CES/SAE (CE/SM), JOLTS (JT), OEWS (OE).
- **AI exposure**: Eloundou, Manning, Mishkin & Rock (2023), *GPTs are GPTs*; Felten, Raj & Seamans, *AI Occupational / Industry Exposure (AIOE/AIIE)*.

## Development

```bash
python -m pytest -q        # offline suite: pipeline, cache, analytics, exports, i18n, publish
```

Tests marked `integration` hit the live BLS API (they need `BLS_API_KEY`) and are deselected by default (`-m 'not integration'` in `pyproject.toml`). Built test-first; the pipeline and analytics are pure, deterministic functions with parquet IO at the edges.

### Project structure

```
├── unemployment_pipeline/   # registry, BLS client, cache, exposure join, quality gate, CLI
│   └── programs/            # CPS, LAUS, CES, JOLTS, OEWS, expanded series
├── dashboard/               # exhibit builders, interactive build, i18n, export, publish
├── data/reference/          # curated expanded_series.json
├── tests/                   # pytest suite
├── app.py                   # local Flask app
└── index.html · en.html     # published GitHub Pages snapshot (ES / EN)
```

## License & disclaimer

Public BLS data. This is exploratory economic analysis, not investment, policy, or causal advice. Correlation ≠ causation; confounders (pandemic normalization, monetary policy) are real and called out throughout.

---

<div align="center">

Built by **Alan Vazquez, CFA** · [@alanvaa06](https://github.com/alanvaa06)

</div>
