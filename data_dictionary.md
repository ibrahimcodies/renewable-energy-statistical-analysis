# Data dictionary

## Source table

**IRENASTAT — Renewable energy share of electricity capacity and generation (%) by Region/country/area, Indicator and Year**

Official source: https://www.irena.org/Data/Downloads/IRENASTAT

Direct table: https://pxweb.irena.org/pxweb/en/IRENASTAT/IRENASTAT__Power%20Capacity%20and%20Generation/RE-SHARE_2026_H2_PX.px

The verified live table contains 234 geographic entries, two indicators, and year labels 2000–2025. The API response was retrieved during the analysis run and preserved in `data_raw/irena_share_raw.csv`.

## Cleaned CSV: `data_clean/irena_share_clean.csv`

| Variable | Type | Definition | Unit | Transformation |
|---|---|---|---|---|
| `country` | character/factor in R | IRENASTAT country/area label | none | Renamed from the source geographic label; 10 published regional/global aggregates excluded. |
| `year` | integer | Observation year | calendar year | Converted from the source year label. |
| `capacity_share` | numeric | Renewable energy share of electricity capacity | percent (%) | Reshaped from the source indicator; no scaling or imputation. |
| `generation_share` | numeric | Renewable energy share of electricity generation | percent (%) | Reshaped from the source indicator; no scaling or imputation. |

The cleaned CSV contains only rows with both `capacity_share` and `generation_share` observed. This complete-case restriction is necessary for the paired regression. The source has 28 missing capacity values and 255 missing generation values among the 224 country/area entries after aggregate exclusion. Generation has no non-missing observations for 2025 in this release, so the regression sample ends in 2024.

## Excluded aggregates

`World`, `Africa`, `Asia`, `C America + Carib`, `Eurasia`, `Europe`, `Middle East`, `N America`, `Oceania`, and `S America`.

These are official published aggregates, not individual country/area observations. The project retains the remaining 224 country/area entries as published and does not infer country status for territories or other entries.

## Result files

- `results/validation_summary.csv` — raw row counts, geography counts, year coverage, missingness, duplicates, and range checks.
- `results/descriptive_statistics.csv` — overall descriptive statistics.
- `results/yearly_summary.csv` — annual country counts and median/IQR summaries.
- `results/model_coefficients.csv` — fixed-effects coefficient, country-clustered standard error, test statistic, p-value, and confidence interval.
- `results/model_fit.csv` — observation count and within/overall R-squared.
- `results/model_diagnostics.csv` — residual summary and RMSE.
- `results/geography_audit.csv` — audit trail showing which published geographic labels were excluded.
- `results/provenance.txt` — retrieval and transformation notes.
