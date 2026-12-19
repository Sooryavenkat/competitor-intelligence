# Competitor Intelligence

Monthly competitive intel for Securin PMs. Scrapes public competitor pages → Claude writes Staff-PM-style analysis → static dashboard shows it. Auto-deploys to Netlify on push.

## What it does

1. **Scrape** — changelog, blog, pricing, careers pages for each competitor (`scripts/agent1_sources.py`)
2. **Analyze** — Claude (`claude-sonnet-4-6`) turns raw text into structured JSON: strategic theme, eng velocity, resource allocation, hiring signals, threat level, gaps for Securin, per-product implications
3. **Cross-compare** — second Claude call makes `insights.json` (industry themes, hottest investment areas) per month
4. **Build** — `agent2_build.py` makes `manifest.json`, copies data into `dashboard/`
5. **View** — vanilla HTML/CSS/JS dashboard, no framework

## Competitors tracked

| Competitor | Securin overlap |
|---|---|
| Snyk | ASPM, Developer Security |
| Panther | SIEM, Detection |
| Horizon3.ai / NodeZero | Pentesting, EASM |
| LimaCharlie | Platform, SecOps |
| Picus Security | BAS, Threat Simulation |
| CyCognito | EASM, ASM |

Add/edit in `config/competitors.json` (slug, name, website, `securin_overlap`, 4 source URLs).

## Dashboard views

- **Overview** — competitor cards, threat level, key metrics
- **Timeline** — swim-lane of features shipped by month, color-coded by category
- **Competitor Detail** — full report per competitor
- **Securin Impact** — what to build next, grouped by Securin product (ASM, Sentry, Triage, Core, CSPM, ASPM, APT)

## Project structure

```
config/competitors.json     competitor list + source URLs
scripts/
  agent1_scrape.py          Agent 1: scrape + Claude analysis → data/
  agent1_sources.py         fetchers (changelog/blog/pricing/careers), rate-limited 2s/domain
  agent2_build.py           Agent 2: manifest + copy data → dashboard/, optional local server
data/YYYY-MM/               raw output: <competitor>.json + insights.json
dashboard/                  static site (index.html, app.js, styles.css, data/)
skills/                     Claude Code skills: /competitor-scraper, /competitor-dashboard
.github/workflows/          deploy to Netlify on push to main
run.bat                     scrape + build + serve on :8080
run_monthly.bat             scrape + build, for Windows Task Scheduler
```

## Setup

```bash
pip install requests beautifulsoup4 anthropic
set ANTHROPIC_API_KEY=sk-ant-...      # Windows (use export on Mac/Linux)
```

Agent 2 needs only Python 3 stdlib.

## Usage

```bash
python scripts/agent1_scrape.py                    # current month, all competitors
python scripts/agent1_scrape.py --competitor snyk  # one competitor
python scripts/agent1_scrape.py --month 2026-02    # specific month
python scripts/agent1_scrape.py --backfill         # last 6 months

python scripts/agent2_build.py                     # build dashboard data
python scripts/agent2_build.py --serve --port 8080 # build + serve at localhost:8080
```

Windows shortcut: `run.bat` (all steps + serve).

## Monthly workflow

1. Run Agent 1 (script, or `/competitor-scraper` skill in Claude Code)
2. Run Agent 2 (`/competitor-dashboard`)
3. `git add . && git commit -m "Update competitor data YYYY-MM" && git push`
4. GitHub Action builds manifest + deploys `dashboard/` to Netlify

## Deployment (Netlify)

1. Create Netlify site from this repo, publish dir = `dashboard`
2. Add GitHub repo secrets: `NETLIFY_AUTH_TOKEN`, `NETLIFY_SITE_ID`
3. Every push to `main` (or manual `workflow_dispatch`) deploys

Repo can stay private.

## Data format

Per competitor (`data/YYYY-MM/<slug>.json`): `executive_strategic_insight`, `engineering_capacity`, `resource_allocation`, `intelligence_signals`, `securin_implications` (gaps, focus areas, threat level, product-specific).
Per month (`insights.json`): `industry_themes`, `hottest_investment_areas`, cross-competitor synthesis.

## Current data

- 2026-03: all 6 competitors + insights
- 2026-02: Snyk, CyCognito only

## Notes / limitations

- Scraping is plain `requests` + BeautifulSoup. JS-rendered pages or bot-blocked sites may return thin content, so check output quality.
- Picus changelog URL points to its blog (same as blog source).
- AI-generated analysis from public pages only. Validate before using in roadmap decisions.
- `data/` and `dashboard/data/` hold duplicate copies (Agent 2 copies one to the other).
