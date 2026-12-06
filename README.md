# Region 5 Major Power Outage Forecasts

**Open the dashboard: https://conor-stewart26.github.io/region5_dashboard_nov27/**
(It runs Python in your browser, so the first load takes about 30 seconds.)

An interactive dashboard for my ALY4850 capstone (Northeastern University). It asks a practical question:
**on Monday morning, which counties in FEMA Region 5 (Illinois, Indiana, Michigan, Minnesota, Ohio and
Wisconsin) are most likely to have a major power outage that week?** A major outage means at least 5% of a
county's homes are without power at the same time.

![Monday forecast vs. what happened, week of March 31, 2025](preview_map.png)

*Week of March 31, 2025: Model 7's Monday forecast (left) and the counties that had a major outage (right).*

## What's in the dashboard

| Tab | What it shows |
|---|---|
| Overview | Headline scores and a plain-language summary |
| Weekly risk map | Any Monday in 2024–2025: each county's predicted chance next to what happened |
| County explorer | One county's outage history (2015–2025) and its weekly forecasts |
| Model comparison | Precision–recall curves, bootstrap test of the gains, scores for Models 1–8 |
| Where it works | Gains by season, state and metro/nonmetro, and calibration |
| Peak storms | Each state's largest outage and whether the Monday forecast saw it coming |
| About | Data sources, methods and limitations |

## Main results (2024–2025 test weeks)

- **Model 7** (logistic regression with Monday's weather forecast) has a PR-AUC of **0.222**, about 30% higher
  than the county-history baseline (**0.171**). It was better in all 2,000 week-block bootstrap resamples.
- **Gradient boosting** scores **0.226**, but its edge over Model 7 is within chance on PR-AUC.
- The predicted chances are well calibrated: a 20% chance comes true about 20% of the time.

## Data

EAGLE-I outage data (Oak Ridge National Laboratory), U.S. Census Bureau housing and business data, USDA
Rural-Urban Continuum Codes, and NOAA storm reports, outlooks and warnings.

## How it's built

Shiny for Python, exported with [Shinylive](https://shiny.posit.co/py/docs/shinylive.html) so it runs
entirely in the browser with no server. The app code and data are packed in `app.json`; the `shinylive/`
folder holds the in-browser Python engine.

---
Conor Stewart · ALY4850 Capstone · Instructor: Prof. Ajit Appari
