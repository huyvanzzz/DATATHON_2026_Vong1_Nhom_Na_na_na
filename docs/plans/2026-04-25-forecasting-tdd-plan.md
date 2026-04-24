# Forecasting TDD Implementation Plan

> **For implementer:** REQUIRED WORKFLOW: baseline first, validate with time-based CV, then add features/models only when they beat baseline without leakage.

**Goal:** Tạo pipeline dự báo doanh thu tái lập được, có backtest MAE/RMSE/R2, giải thích feature drivers, và xuất `outputs/submission.csv`.

**Architecture:** `src/datathon/forecasting.py` orchestration, `features.py` feature generation, `metrics.py` evaluation, `scripts/train_forecast.py` end-to-end run. Use expanding-window CV and preserve sample submission order.

**Tech Stack:** pandas, numpy, scikit-learn, statsmodels optional, LightGBM/XGBoost optional, SHAP optional.

---

## Target Files

- Create/modify: `src/datathon/features.py`
- Create: `src/datathon/forecasting.py`
- Create: `tests/test_features.py`
- Create: `tests/test_forecasting.py`
- Create: `scripts/train_forecast.py`
- Create: `notebooks/03_forecasting_experiments.ipynb`
- Create: `outputs/backtest_metrics.csv`
- Create: `outputs/feature_importance.csv`
- Create: `outputs/submission.csv`
- Create: `reports/figures/fig06_forecast_backtest.png`
- Create: `reports/figures/fig07_feature_importance.png`

## Forecasting Principles

- Optimize Revenue first because rubric emphasizes it.
- Predict COGS too because submission format has `Date,Revenue,COGS`.
- Do not use actual future Revenue/COGS from `sample_submission.csv`.
- Maintain a feature availability matrix: a feature is valid for 2023-2024 only if it can be known or generated before that date.
- Prefer simple, defensible models over opaque complexity if metrics are close.

## Task 1: Validate Forecast Horizon And Submission Contract

**Test:**

```python
from datathon.forecasting import load_forecast_horizon


def test_forecast_horizon_matches_sample_submission_order():
    horizon = load_forecast_horizon()
    assert list(horizon.columns) == ["Date"]
    assert horizon["Date"].is_monotonic_increasing
    assert horizon["Date"].min().strftime("%Y-%m-%d") == "2023-01-01"
    assert horizon["Date"].max().strftime("%Y-%m-%d") == "2024-07-01"
```

**Implementation note:** `load_forecast_horizon()` should read `data/sample_submission.csv` but return only `Date`.

## Task 2: Build Date Features

**Features:**

- `year`, `month`, `day`, `day_of_week`, `day_of_year`, `week_of_year`, `quarter`
- `is_month_start`, `is_month_end`, `is_weekend`
- cyclic encodings: `sin_day_of_year`, `cos_day_of_year`, `sin_month`, `cos_month`
- trend index: days since first training date

**Tests:**

- Same date always produces same features in train and future.
- No target columns required to generate date features.

## Task 3: Build Lag And Rolling Features

**Revenue/COGS lag features:**

- lags: 1, 7, 14, 28, 365 days if enough data.
- rolling means/std: 7, 28, 90, 365 days, shifted by 1 day.

**Tests:**

- First row lag is null.
- `Revenue_lag_1` at date D equals Revenue at D-1.
- Rolling features are shifted and never include current target.

**Future handling:**

- For recursive forecasting, predicted values may fill lag features step by step.
- Alternative safer baseline: model only date features for full horizon, then blend with recursive model.

## Task 4: Build Internal Exogenous Feature Availability Matrix

Create `outputs/forecast_feature_availability.md` with table:

| Feature family | Source | Available for 2023-2024 at prediction time? | Use in final? |
|---|---|---|---|
| Date/calendar derived | Date | Yes | Yes |
| Sales lags/rolling | `sales.csv` plus recursive forecasts | Yes with recursive generation | Yes |
| Promotion schedule | `promotions.csv` | Only if dates extend into horizon | Use only if future schedule exists |
| Web traffic actuals | `web_traffic.csv` | Likely no for future | No actual future values |
| Inventory actuals | `inventory.csv` | Likely no for future | No actual future values |
| Orders/order_items actuals | Transaction tables | Historical only | Aggregated historical features for EDA, not future actuals |

**Rule:** If feature not available for every future date without using future actuals, exclude from final model or forecast that feature separately using training-only data.

## Task 5: Seasonal Baselines

Implement and backtest:

1. Naive previous-day baseline.
2. Seasonal 7-day baseline.
3. Day-of-year historical average baseline.
4. Day-of-year average scaled by annual trend, similar to existing `data/baseline.ipynb`.

**Tests:**

- Baseline returns one prediction per validation date.
- No NaNs after warmup.
- Metrics use only validation true values.

**Deliverable:** `outputs/backtest_metrics.csv` with model name, fold, target, MAE, RMSE, R2.

## Task 6: Expanding-Window CV

**Recommended folds:**

- Fold 1: train through 2018-12-31, validate 2019-01-01 to 2019-07-01.
- Fold 2: train through 2019-12-31, validate 2020-01-01 to 2020-07-01.
- Fold 3: train through 2020-12-31, validate 2021-01-01 to 2021-07-01.
- Fold 4: train through 2021-12-31, validate 2022-01-01 to 2022-07-01.
- Optional: validate full 2022 if horizon-like validation is needed.

**Why:** Horizon length resembles competition horizon while preserving chronological order.

## Task 7: Tabular ML Model

**Candidate models:**

- `HistGradientBoostingRegressor` as built-in fallback.
- `RandomForestRegressor` for baseline nonlinear comparison.
- LightGBM/XGBoost if installed and time permits.

**Target strategy:**

- Train separate models for Revenue and COGS.
- Consider log1p target transform if variance is high; inverse with expm1.

**Model inputs:**

- Date features.
- Lag/rolling features.
- Historical seasonal aggregates available at forecast time.
- Future-known promo features only if `promotions.csv` has horizon dates.

## Task 8: Backtest Selection And Blending

**Selection rule:**

- Keep model only if it beats best baseline on mean Revenue MAE and does not degrade RMSE severely.
- If models win different folds, blend by validation-weighted average.

**Deliverables:**

- `outputs/backtest_metrics.csv`
- `reports/figures/fig06_forecast_backtest.png`
- short note: best model, worst fold, likely failure mode.

## Task 9: Explainability

**Preferred path:**

- For tree model: compute SHAP if package available.
- Fallback: scikit-learn permutation importance on validation folds.

**Report outputs:**

- Top 10 features for Revenue.
- Business interpretation: seasonality, recent sales momentum, annual trend, promotion if valid.
- Warning about feature importance not proving causality.

## Task 10: Generate Submission

**Script command:**

```powershell
$env:PYTHONPATH="D:\Datathon_vin\src"; python scripts/train_forecast.py --write-submission
```

**Required checks:**

- Columns exactly `Date,Revenue,COGS`.
- Row count equals `data/sample_submission.csv`.
- Date order identical to sample.
- No null, inf, negative Revenue, or negative COGS.
- Output path: `outputs/submission.csv`.

## Task 11: Final Forecasting Report Snippet

Write 1 compact report section:

- Data split and target.
- Feature families.
- Validation design.
- Model ladder and final selected model.
- Metrics table.
- Feature importance/SHAP business interpretation.
- Leakage controls.

## Completion Checklist

- Baseline and final model metrics are both reported.
- Validation is chronological.
- All feature engineering is reproducible.
- Submission format is validated by test.
- Explainability artifacts exist even if final model is simple.
