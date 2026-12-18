# Can lagged inflation and global commodity prices predict inflation across countries?

Advanced Data Analytics (UNIL/HEC Lausanne), individual project.

**Question.** Can last months' inflation and global commodity prices forecast a country's headline inflation six months
ahead? Does accuracy differ between advanced and emerging economies? Which of five approaches (last-month benchmark, OLS,
ridge, PCA regression, random forest) improves most reliably on the benchmark, out of sample, chronologically?

## Repository layout

```
data/raw/          original files, unchanged (World Bank inflation + commodity workbooks, FRED US CPI, country groups)
data/processed/    tables created by notebook 02
data/README.md     sources, variable definitions, exclusions, limitations
notebooks/         01_get_data -> 02_clean_data -> 03_model -> 04_figures (run in this order)
results/tables/    every number in the paper (CSV)
results/figures/   every figure of the paper (PNG and PDF)
paper/             the SIAM-style paper
```

## How to reproduce

```bash
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_get_data.ipynb 02_clean_data.ipynb 03_model.ipynb 04_figures.ipynb
```

Each notebook runs top to bottom from a fresh kernel; 03 takes about 5 minutes on two CPU cores. All random processes
use a fixed seed. Notebook 01 only checks the raw files and, if `REFRESH_FRED = True`, re-downloads the US CPI.

## Design in one paragraph

Target: headline CPI inflation (% y/y) six months ahead, for 181 countries (36 advanced, 145 emerging). Predictors use
information up to month t−1 only: inflation lags and trends, lagged changes in Brent, energy and food prices, and an
emerging-country dummy. Models are trained on months before 2009-06, with a gap, and evaluated on 2010-01 to 2024-09.
Hyper-parameters are tuned by time-ordered cross-validation inside the training years only. Rows with inflation above
50% are excluded from fitting and scoring. Accuracy is reported as MAE and RMSE, with Diebold–Mariano tests on loss
differences averaged across countries within each month. Five robustness runs are reported in full.

## Main results (evaluation years, MAE in percentage points)

| | All | Advanced | Emerging |
|---|---|---|---|
| Benchmark (last month's inflation) | 2.212 | 1.275 | 2.477 |
| Random forest, inflation only | 2.185 (+1.2%) | 1.157 (+9.3%) | 2.475 (+0.1%) |
| Random forest, inflation + commodities | **2.073 (+6.3%)** | **1.086 (+14.8%)** | **2.352 (+5.1%)** |

OLS, ridge and PCA regression do not reliably beat the benchmark (gains between −3% and +7%, none significant).
Only the random forest with commodities is significantly better than the benchmark (Diebold–Mariano p = 0.010 overall).
Gains are concentrated in 2020–2024. See `results/tables/` for everything else.

## Limitations

Commodity prices are global and not adjusted for exchange rates; the emerging group is observed mostly after 2009,
so many of its countries have no training rows (see the "seen countries only" check); the tuned models are not
re-estimated as the evaluation years pass.
