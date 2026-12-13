# PakHealth Atlas — Pakistan Healthcare Access & Disease Burden Analysis

> District-level analysis of healthcare infrastructure, disease burden, and
> maternal/infant mortality across Pakistan (2015–2024). Built as a
> portfolio data-analytics project by **NovaMind Technologies**.

![status](https://img.shields.io/badge/status-complete-2fa96b)
![python](https://img.shields.io/badge/python-3.11-1c7a52)
![license](https://img.shields.io/badge/data-synthetic-c99a3c)

## Project Description

PakHealth Atlas analyzes a synthetic but epidemiologically-grounded panel of
40 Pakistani districts across 7 provinces/territories, 2015–2024
(4,695 district-months, 22 raw columns), covering:

- **Healthcare infrastructure:** doctors/nurses/hospital beds per 10,000,
  public health spending per capita
- **Disease burden:** dengue, tuberculosis, and hepatitis case counts
  (dengue is seasonally modeled with a monsoon peak)
- **Vital statistics:** live births, maternal deaths, infant deaths
- **Socioeconomic context:** literacy rate, poverty rate, water/sanitation
  access, vaccination coverage

The project follows a full professional data-analyst workflow: data
understanding → cleaning → feature engineering → exploratory data analysis
(11 chart families) → statistical testing → 52 answered business questions →
KPI dashboard → executive report.

**Note:** the dataset is synthetic, generated to be internally consistent
and realistic (urban districts have better infrastructure and outcomes,
dengue peaks Aug–Nov, mortality improves over the decade, etc.) but it is
**not real Pakistani health data** and should not be used for actual policy
analysis.

## Folder Structure

```
pak_health/
├── README.md                    # this file
├── EXECUTIVE_REPORT.md          # findings, risks, recommendations
├── pak_health_analysis.ipynb    # full analysis notebook (67 cells, executed)
├── dashboard.html               # standalone interactive KPI dashboard
├── generate_data.py             # synthetic dataset generator (reproducible, seeded)
├── pak_health_raw.csv           # raw generated dataset (with injected data-quality issues)
└── pak_health_clean.csv         # cleaned dataset (output of notebook Step 2)
```

## Installation Guide

```bash
git clone <this-repo>
cd pak_health
pip install pandas numpy matplotlib seaborn scipy plotly jupyter

# regenerate the dataset (optional — pak_health_raw.csv is already included)
python generate_data.py

# run the analysis
jupyter notebook pak_health_analysis.ipynb

# view the dashboard — just open in a browser, no server needed
open dashboard.html
```

## Technologies Used

- **Python** — pandas, NumPy, SciPy (statistical tests), scikit-learn-style
  feature engineering
- **Visualization** — Matplotlib, Seaborn (11 chart families: distribution,
  outlier detection, category comparison, relationship, correlation, time
  series, geographic, composition), Plotly (treemap/sunburst)
- **Dashboard** — vanilla HTML/CSS/JS + Chart.js, fully self-contained
  (no build step, no server required)
- **Notebook tooling** — nbformat/nbconvert for reproducible, pre-executed
  delivery

## Results

- 67-cell executed Jupyter notebook covering the full analyst workflow
- 52 answered business questions grounded directly in the cleaned data
- Statistical validation (t-tests, confidence intervals, correlation vs.
  covariance) of the urban-rural mortality gap and the
  spending/vaccination-outcome relationships
- Interactive, filterable HTML dashboard (province/district/year/urban-rural
  filters, sortable district table, 5 linked charts)
- Executive report with findings, risks, recommendations, and future work

## Key Insight (headline)

> A small set of low-capacity rural districts carries a disproportionate
> share of national disease burden once results are normalized per-capita —
> the opposite ranking you'd get from raw case counts alone. See
> `EXECUTIVE_REPORT.md` for the full write-up.

## Future Improvements

- [ ] Extend to tehsil/union-council granularity
- [ ] Add terrain/accessibility and security-access control variables
- [ ] Build a causal (difference-in-differences) design around a real,
      dated policy intervention
- [ ] Add COVID-era (2020–2022) health-system-shock indicators for
      cross-comparison with the author's separate COVID-19 analysis project
- [ ] Deploy the dashboard as a live Streamlit/Dash app with data refresh

---
*Companion project to the author's COVID-19 Global Data Analysis project —
same analytical rigor, different public-health domain.*
