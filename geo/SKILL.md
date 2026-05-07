---
name: nexus-geo
description: GEO Sentinel — Generative Engine Optimization tracking using WebSearch. Scans AI search results for brand mentions, scores visibility, and generates actionable reports.
---

# NEXUS Handler: geo (GEO Sentinel)

**What it does:** Tracks your brand's visibility in AI-generated search results (Generative Engine Optimization). Uses WebSearch to simulate AI search queries, scores mention rate across personas, and generates prioritized action reports.

**Cost:** $0 (uses Claude Code's built-in WebSearch). No external API required.

---

## Commands

```
/nexus geo [sub-command] [domain-slug | all]
```

| Sub-Command | Description |
|-------------|-------------|
| `profil <slug>` | View/edit domain profile |
| `scan <slug>` | Run new scan |
| `skor <slug>` | Show latest score |
| `trend <slug>` | Delta table across last 4 scans |
| `report <slug>` | Generate wrapped report |
| `aksiyon <slug>` | Generate prioritized action list |
| `all` | Run scan for all configured domains |

---

## Setup: Domain Profile

Create a profile file for each domain you want to track:

**`wiki/state/geo-sentinel/<slug>/profile.yaml`:**

```yaml
brand_name: "Your Brand"
domains:
  - yourdomain.com
locale: tr  # or en, de, etc.

personas:
  - short_name: "buyer"
    intent: "Someone looking for [your service]"
  - short_name: "researcher"
    intent: "Someone researching [your category]"

queries:
  - id: 1
    text: "best [your service category] in [your city]"
    persona: buyer
  - id: 2
    text: "[your service] recommendations"
    persona: researcher
  - id: 3
    text: "how to find [your service]"
    persona: researcher

competitors:
  - name: "Competitor A"
    domain: competitor-a.com
  - name: "Competitor B"
    domain: competitor-b.com

baseline_score: 0  # will be updated after first scan
```

---

## Handler: geo scan `<slug>`

**Flow:** Handler runs WebSearch → collects raw results → scores them

### Steps

1. Read `wiki/state/geo-sentinel/<slug>/profile.yaml`
2. For each query, run WebSearch:
   - Collect: `raw_text` (snippet content), `urls` (URL list)
3. Save raw results to `/tmp/geo_raw_<slug>.json`:
   ```json
   [
     {"query_id": 1, "text": "<raw_text>", "urls": ["url1", "url2"]},
     ...
   ]
   ```
4. Run scoring script:
   ```bash
   python scripts/geo-sentinel/scan.py --slug <slug> --ingest /tmp/geo_raw_<slug>.json
   ```
5. Read output: `wiki/state/geo-sentinel/<slug>/<YYYY-MM-DD>/score.json`
6. Show summary:
   ```
   📊 <slug> — <date>
   Score: X/100 [color]  Mention: Y%  Delta: +Z
   ```

### Parallel scan (geo all)

Run scan for all configured slugs sequentially → update `wiki/state/geo-sentinel/dashboard.md`.

---

## Handler: geo skor `<slug>`

1. Find the most recent `score.json` under `wiki/state/geo-sentinel/<slug>/`
2. Run: `python scripts/geo-sentinel/score.py --slug <slug>`
3. Show: score table + persona coverage + Share of Voice

---

## Handler: geo report `<slug>`

1. Read latest `scan.json` and `score.json`
2. Generate `wiki/state/geo-sentinel/<slug>/<date>/wrapped.md`:

```markdown
# GEO Report — <brand_name> — <date>

## Score Summary
Score: X/100 (color) | Mention: Y% | Delta: +Z

## Persona Coverage
| Persona | Coverage |
|---------|----------|

## Queries and Results
| # | Query | Brand Mentioned | Competitor |
|---|-------|-----------------|------------|

## Competitor Share of Voice
| Brand | % |
|-------|---|

## Recommended Actions
[prioritized action list based on score]
```

---

## Handler: geo aksiyon `<slug>`

1. Run: `python scripts/geo-sentinel/actions.py --slug <slug> --show`
2. Output: `wiki/state/geo-sentinel/<slug>/<date>/actions.json`
3. Show top 3 highest-priority actions with impact icon + why + timeline

---

## Handler: geo trend `<slug>`

1. Run: `python scripts/geo-sentinel/score.py --slug <slug> --trend`
2. Output: Delta table for last 4 scans (date / score / mention / SoV% / delta / color)
3. Show net change interpretation

---

## State File Structure

```
wiki/state/geo-sentinel/
├── dashboard.md                    # Cross-domain summary
├── <your-domain-slug>/
│   ├── profile.yaml               # Brand seed (you edit this)
│   ├── tracker.md                 # Human-readable tracker
│   └── YYYY-MM-DD/
│       ├── scan.json              # Raw WebSearch results
│       ├── score.json             # Calculated metrics
│       └── wrapped.md             # Client-ready report
└── <another-domain-slug>/
```

---

## Scoring Logic

**Score (0-100):**
- Brand mention detected in AI snippet: +points per query
- Competitor mention without brand: -points
- Brand appears in top position: bonus points
- Mention rate = (queries with brand mention / total queries) × 100

**Color thresholds:**
- 🔴 < 30: Critical — not visible in AI results
- 🟡 30-60: Developing — partial visibility
- 🟢 60+: Strong — consistent AI presence

---

## Scripts

The scoring scripts are in `scripts/geo-sentinel/`:

```
scripts/geo-sentinel/
├── scan.py      # Ingests raw WebSearch JSON, saves scan.json
├── score.py     # Reads scan.json, calculates metrics, saves score.json
├── wrap.py      # Generates wrapped.md from score.json
└── actions.py   # Maps score data to prioritized action playbook
```

See the `/scripts` directory in this repo for the full implementation.

---

## Monetization Note

This system powers a GEO consulting service: scan client domains, generate `wrapped.md` reports, deliver as white-labeled consulting output. The underlying tool (this script) stays internal; clients receive the report.

---

## Setup Requirements

- Python 3.x
- `wiki/state/geo-sentinel/` directory structure
- At least one `profile.yaml` configured
- Scripts from `scripts/geo-sentinel/` in your repo
- Claude Code with WebSearch tool enabled
