# Hierarchical reconciliation of offshore wind forecasts

Day-ahead offshore wind forecasts exist at three levels: **wind farms**, **bidding zones**, and **clusters and total** above the zones. Forecasts made separately at each level don't add up. This repository measures that gap and reconciles the forecasts so every level adds up.

```
Total (6 zones)
├── BE_FR ............ BE, FR
│   └── BE ........... 10 Belgian offshore farms
├── DK1_DK2_DE ....... DE, DK1, DK2
│   └── DK1_DK2 ...... DK1, DK2
└── PT
```

## The notebooks

Run them in order. Each one stands on its own and ends with a summary. Notebooks 01–03 are the main analysis; 04 is an alternative set-up kept to reproduce an earlier version of the slides.

| # | Notebook | What it does |
|---|---|---|
| 01 | `01_farm_vs_zone_checks.ipynb` | Checks the farm data against the BE zone: do the actuals add up, are the issue times aligned, how big is the forecast gap, which weather input to use, and a simple top-down split. |
| 02 | `02_farm_to_zone_reconciliation.ipynb` | **Farm → zone.** Reconciles the 10 BE farms with the BE zone forecast (bottom-up, OLS, WLS, MinT, top-down) and shows where the adjustments go. Also a variant that uses the TSO forecast as the BE forecast. |
| 03 | `03_zone_to_total_reconciliation.ipynb` | **Zone → total.** Part A reconciles the 6 bidding zones with the 3 cluster forecasts and the total forecast, using the same methods. Part B compares two zone levels under the same TSFM upper levels, the **TSO** forecasts and the **enhanced TSO** forecasts, and answers: how large is the coherency gap, does reconciliation close it and improve the zones (and where do the corrections go), and how do the reconciled TSO forecasts compare with the enhanced TSO forecasts? Part C draws the presentation figures (saved to `figures/`). |
| 04 | `04_zone_to_total_ensemble_2024_2025.ipynb` | **Zone → total, earlier slide version.** Re-implements the run behind the earlier slides (`10_total_tso_bottom.ipynb` in the earlier Coreso project) and reproduces its numbers exactly: **ensemble** forecasts, capacity-weighted total, group forecasts = sums of the zone forecasts, weights from a rolling 30-day window (ending D−2, re-estimated daily), scored **Feb 2024–Dec 2025** (gap 487 / 297 MW, 9.0% / 5.5%). Not comparable with 01–03; figures go to `figures/ensemble_2024_2025/`. |

## How to run

1. Install Python 3.10 or newer, then the packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Open the folder in Jupyter and run each notebook top to bottom:
   ```bash
   jupyter lab
   ```
   Or run them all from the command line:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace 0*.ipynb
   ```

Run the notebooks from this folder: every path is relative to `data/`.

## Figures (`figures/`)

PNG versions of the presentation charts, written by notebook 03 (part C) every time it runs: coherency gap (sample week and table), total MAE before and after reconciliation, change in error per zone, rMAE per zone for the four set-ups, and MAE of the total for every set-up. Notebook 04 writes the same charts for the ensemble 2024–2025 set-up to `figures/ensemble_2024_2025/`.

## Data (`data/`)

| Folder | Contents | Used in |
|---|---|---|
| `farms/<farm>/<weather>_timesfm3.csv` | TimesFM3 forecasts for the 10 BE offshore farms, issued 18:00 Brussels, four weather inputs (ICON-EU, ICON global, GFS global, ERA5). Columns: `cutoff` (issue time), `timestamp_cet` (delivery hour with UTC offset), `predictions` (forecast), `0.1` `0.5` `0.9` (quantiles), `Generation (MW)` (actual). | 01, 02 |
| `farms_old_utc_run/<farm>/icon_eu_timesfm3.csv` | An earlier farm run issued at 18:00 UTC, kept only to show the old 1–2 h head start didn't explain the gap. | 01 (section 5) |
| `zones/<zone>_forecasts_2024_2025.parquet` | Bidding-zone forecasts for BE, FR, DE, DK1, DK2, PT: actual, TSO, TimesFM3 and other models. | 01, 02, 03 |
| `clusters/<cluster>_2024_2025.parquet` | Cluster forecasts for BE_FR, DK1_DK2_DE, DK1_DK2. | 03 |
| `total/all_settings_comparison_2024_2025.parquet` | Top-level (6-zone total) forecasts. Notebook 03 uses the TimesFM3 forecast with the original weather points. | 03 |

All values are in MW.

## Set-up

### Main analysis (notebooks 01–03)

* **Model:** TimesFM3 at every level. Farms use ICON-EU weather (ERA5 is reanalysis, so it is excluded from scoring).
* **Forecast:** issued 18:00 Brussels, for next-day delivery (D+1, Brussels time).
* **Period:** every reported number covers **February–December 2025**. January 2025 only provides the first month of errors for the reconciliation weights.
* **Out of sample:** each month is reconciled with weights estimated from the previous month's errors.
* **Hours:** only hours where every node has a forecast and an actual (and, in 03, a TSO forecast).

### How the three set-ups differ

Notebooks 01–03 are the main analysis. Notebook 04 is the set-up behind the earlier version of the zone → total slides; it is kept only to reproduce them and is **not comparable** with 01–03. The rolling-window check is a robustness test of 02 and 03 (not a separate notebook); it leaves every conclusion unchanged.

| | **Main: 01–03** | **Earlier slides: 04** | **Robustness check of 02–03** |
|---|---|---|---|
| Zone forecasts (enhanced TSO) | TimesFM3 | Ensemble | as main |
| Total forecast | TimesFM3, original weather points | Ensemble, capacity-weighted weather points | as main |
| Cluster forecasts | the clusters' own TimesFM3 forecasts | sums of the ensemble zone forecasts | as main |
| Farm forecasts (01–02) | TimesFM3, ICON-EU weather | (farms not used) | as main |
| Reconciliation weights | errors of the previous calendar month | errors of the 30 complete delivery days ending 2 days before each delivery day, re-estimated daily | 30 days ending D−2, re-estimated daily |
| Hours | joined on issue + delivery time; every node complete | joined on delivery time; every zone has an actual, a TSO forecast and all six model forecasts | as main |
| Period scored | Feb–Dec 2025 (Jan 2025 = warm-up) | Feb 2024–Dec 2025 (Jan 2024 = warm-up) | Feb–Dec 2025 |
| Gap, TSO / enhanced zones | 526 / 301 MW (9.2% / 5.3%) | 487 / 297 MW (9.0% / 5.5%) | unchanged |
| MinT, Σ zone MAEs, TSO zones | −17% | −16% | −18% |
| MinT, enhanced zones | +2 to +5% | +0.3 to +1.7% | +1 to +5% |
| MinT, Σ farm MAEs (BE) | 243 → 171 MW | – | 243 → 171 MW |
| Figures | `figures/` | `figures/ensemble_2024_2025/` | – |

The data files are the same for every set-up; only the choices above differ.

## Methods

Every method returns forecasts that add up at every level.

| Method | What it does |
|---|---|
| Bottom-up | Keeps the lowest level and sums it up. |
| Top-down | Keeps the top forecast and splits it by the forecast shares of the level below. |
| OLS | Minimizes the sum of squared adjustments subject to the aggregation constraints. |
| WLS struct | Weights each node by the number of series under it. |
| WLS var | Uses a diagonal matrix of previous-month mean squared errors (uncentred error second moments). |
| MinT shrink | Weights by the previous-month error covariance with Schäfer–Strimmer shrinkage (as `hts::shrink.estim` in R). |

**Scores:** MAE and RMSE against actuals. MAAdj = mean |reconciled − original forecast|, the size of the adjustment.

## Main results (Feb–Dec 2025)

**Farm → zone (notebook 02)**
* The BE zone forecast and the sum of the 10 farm forecasts differ by 179 MW on average.
* MinT keeps the BE forecast (MAE 139.2 → 139.7 MW) and puts ~97% of the gap on the farms: the sum of farm MAEs drops from 243 to 171 MW.
* Bottom-up makes BE much worse (MAE 222 MW), because the farm forecasts are weaker than the zone forecast.

**Zone → total (notebook 03)**
* The total forecast (MAE 677 MW) is worse than the sum of the zone forecasts (605 MW); the clusters show the same pattern.
* Bottom-up is best: total MAE 605 MW, zones unchanged. MinT gives 618 MW but makes the zones 2–5% worse.

**TSO vs enhanced TSO (notebook 03, part B)** — *enhanced TSO* = TimesFM3 zone forecasts that take the TSO forecast and weather as covariates
* Gap between the TSFM total and the summed zone forecasts: 526 MW (9.2% of output) with TSO zones, 301 MW (5.3%) with enhanced TSO zones.
* MinT closes the TSO gap completely and cuts Σ zone MAEs by 17% (DK1 −41%, FR −31%; BE +2% and PT +10% slightly worse); the zone forecasts absorb 86–96% of the corrections.
* The enhanced TSO zones beat the reconciled TSO zones even before reconciliation (Σ zone MAEs 927 vs 1,084 MW); reconciling them closes the remaining gap but makes them 2–5% worse, so adding them up is enough.

**Robustness:** re-estimating the weights daily from a rolling 30-day window (ending two days before delivery) instead of the previous month changes these results by less than 2 percentage points and no conclusion (see *How the three set-ups differ*).

**Earlier slide version (notebook 04, ensemble, Feb 2024–Dec 2025)**
* Gap: 487 MW (9.0%) with TSO zones, 297 MW (5.5%) with enhanced zones.
* MinT on the TSO zones: Σ zone MAEs −16% (DK1 −43%, FR −23%); on the enhanced zones: +0.3 to +1.7%. Same conclusions as notebook 03.

**Overall:** the bidding zones are the anchor. Reconcile the farms up to the zone with MinT (or top-down), and build the clusters and total bottom-up from the zones.

## Interpretation and limitations

These notebooks analyse saved forecasts; they do not train or run the underlying forecasting models. Farm weather variants are explicitly named; the original zone and upper-level inputs used Open-Meteo Historical Forecast API automatic `best_match` selection. ERA5 is reanalysis.

The zone/upper-level weather inputs are stitched historical forecast series, not reconstructed issue-time NWP runs. TSO input publication vintages are unavailable. Results should therefore be interpreted as retrospective comparisons, rather than a fully reconstructed operational backtest.

The previous-calendar-month weighting in notebooks 02–03 is a calendar split, not an issue-time availability check: on the first delivery day of a month, the preceding month is not yet fully observed at the previous day's 18:00 issue time. Notebook 04 instead uses the explicitly delayed rolling window described above. Linear reconciliation can produce negative generation forecasts; no nonnegativity constraint is imposed.

No licence is assigned in this package; data redistribution and reuse permissions must be established separately.
