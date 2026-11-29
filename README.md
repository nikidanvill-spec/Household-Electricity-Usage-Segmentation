# Household Electricity Usage Segmentation

Segmenting 241 households into six behavioural electricity-usage personas using K-Means clustering on
half-hourly smart-meter data, with a business report and presentation for a non-technical audience.

## Business problem

An electricity retailer applies one tariff structure to every residential customer, regardless of when or how
they actually consume power. This project segments households by usage behaviour (not demographics) so
pricing, demand-response, and retention programmes can be targeted to real consumption patterns. The same
approach applies directly to segmenting any customer base (e.g. policyholders or clients) by behaviour rather
than static attributes.

## Key results

- 241 households, 48 half-hourly readings each, clustered into 6 segments.
- The evening usage peak (5:30-10pm) is the single most expensive and most differentiating window across
 households.
- The final feature set (12 temporal features) produced the tightest, best-separated clusters, with a
 within-cluster sum of squares of 1,591.7 versus 2,035.2 and 2,895.7 for the two alternative feature sets
 tested.

| Segment   | Size     | Pattern                                  | Customer Type                        |
|-----------|----------|------------------------------------------|--------------------------------------|
| Cluster 1 | 83 (34%) | Low, flat usage all day                  | Low-consumption / energy-conscious   |
| Cluster 0 | 46 (19%) | Sharp evening peak (38% of day)          | Working household                    |
| Cluster 5 | 49 (20%) | Morning-oriented, secondary evening rise | Morning-active / partially home-based|
| Cluster 4 | 36 (15%) | Elevated usage across the whole day      | Larger / higher-need household       |
| Cluster 3 | 23 (10%) | Late-evening rise, low daytime           | Late-active (shift workers/students) |
| Cluster 2 | 4 (2%)   | Extreme, isolated mid-morning spike      | Outlier - investigate appliance/data |


## Approach

1. Loaded and profiled 241 x 48 half-hourly smart-meter readings.
2. Engineered 23 candidate features: full-day statistics, six time-of-day period statistics, and
 shape-of-usage ratios (peak-to-mean, morning/evening balance, time of peak).
3. Checked multicollinearity via a correlation heatmap and dropped features with |r| ≥ 0.75.
4. Ran K-Means (k=6, standardised features, 25 restarts) on three candidate feature sets and compared them on
 within-cluster sum of squares and cluster-size balance.
5. Mapped the winning clusters to business-readable customer personas and pricing/programme recommendations.

## Contents

```
Household-Electricity-Usage-Segmentation/
├── notebook/
│   └── household_electricity_segmentation.ipynb    # full analysis, code + outputs
├── report/
│   └── Household_Electricity_Business_Report.docx  # written business report
├── slides/
│   └── Household_Electricity_Business_Presentation.pptx
├── images/                                         # figures, including Power BI dashboard mockup
├── data/
│   └── power.csv                                   # 241 households × 48 half-hourly readings
└── README.md
```

## Key Documents

- **Written report** - executive summary, method, results, and pricing recommendations for a
 non-technical stakeholder.
- **Power BI Dashboard** - a Power BI-style layout showing how the segmentation would surface as a live,
 filterable report.
 - **Presentation** - an 8-slide deck including the dashboard.

## Tech stack

`pandas` · `numpy` · `scikit-learn` (KMeans, StandardScaler) · `matplotlib` / `seaborn` · Jupyter
