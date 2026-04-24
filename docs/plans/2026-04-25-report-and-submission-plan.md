# Report And Submission Implementation Plan

> **For implementer:** REQUIRED WORKFLOW: assemble report from completed artifacts only; do not invent numbers or unsupported claims.

**Goal:** Nộp một package hoàn chỉnh: MCQ answers, Kaggle submission, 4-page PDF report, GitHub repo reproducible.

**Architecture:** Report references generated figures/tables from `reports/`; source code and notebooks reproduce every number. Final submission file is produced by script, not manual editing.

**Tech Stack:** LaTeX NeurIPS template, Python-generated figures, Markdown README.

---

## Target Files

- Create: `reports/final_report.tex`
- Create: `reports/references.bib`
- Create: `reports/final_report.pdf`
- Create: `README.md`
- Create: `outputs/submission.csv`
- Create: `outputs/mcq_answers.md`
- Optional create: `appendix/` only if rules allow appendix outside 4 pages.

## 4-Page Report Structure

### Page 1: Business Framing And Data

- One paragraph: fashion e-commerce Vietnam, period 2012-07-04 to 2022-12-31, task is insight plus demand forecasting for 2023-01-01 to 2024-07-01.
- One compact data map: master, transaction, analytical, operational.
- Central question: "Doanh thu được thúc đẩy bởi demand thật, promo, operations, hay traffic?"
- Figure 1: seasonality/trend.

### Page 2: Demand, Promo, Customer

- Figure 2: promotion margin trade-off.
- Figure 3: customer value/frequency segmentation.
- For each figure: four-sentence insight block.
- Keep text quantitative and short.

### Page 3: Operations And Traffic

- Figure 4: stockout/delivery/returns/reviews.
- Figure 5: traffic source quality to revenue.
- Include prescriptive actions with trade-offs.

### Page 4: Forecasting And Final Recommendations

- Forecast pipeline diagram or compact table.
- Backtest metric table: MAE, RMSE, R2 for baseline vs final.
- Feature importance/SHAP figure.
- Final recommendations: inventory, promo governance, CRM, logistics, channel allocation.
- Reproducibility note and GitHub link.

## Report Writing Rules

- Every claim must tie to a generated table/figure or a cited method source.
- Do not put raw code in the main 4 pages.
- Use 5-7 visuals max; more visuals dilute the story.
- Use captions that include the takeaway, not just the chart name.
- References can be outside page limit if the competition allows.

## Task 1: Prepare Figure Inventory

Create `reports/tables/figure_inventory.md`:

| Figure | File | Main claim | Source data | Included in report? |
|---|---|---|---|---|

Only include a figure if the main claim is clear in one sentence.

## Task 2: Create BibTeX References

Add references for:

- M5 Accuracy competition.
- Retail demand forecasting comparative study.
- SHAP explanation source.
- RFM/CLV source.
- Promotion profitability source.
- Fashion returns source.
- Traffic-to-conversion source.
- Data storytelling systematic review.

Use sources listed in `docs/research/2026-04-25-literature-notes.md`.

## Task 3: Build README For Reproducibility

**README sections:**

- Competition objective.
- Directory structure.
- Environment setup.
- Commands:

```powershell
$env:PYTHONPATH="D:\Datathon_vin\src"; python -m pytest -q
$env:PYTHONPATH="D:\Datathon_vin\src"; python scripts/answer_mcq.py
$env:PYTHONPATH="D:\Datathon_vin\src"; python scripts/train_forecast.py --write-submission
```

- Expected outputs.
- Notes on no external data and sample submission usage.

## Task 4: Validate Submission

Add a test or script check:

- Compare row count with sample.
- Compare date sequence with sample.
- Ensure columns exactly `Date,Revenue,COGS`.
- Ensure numeric and finite predictions.

Command:

```powershell
$env:PYTHONPATH="D:\Datathon_vin\src"; python scripts/validate_submission.py outputs/submission.csv
```

## Task 5: Final Submission Checklist

- Kaggle `outputs/submission.csv` uploaded.
- Form MCQ answers copied from `outputs/mcq_answers.md`.
- PDF report compiled and under 4 pages.
- GitHub repo public or accessible.
- README includes reproduce commands.
- Student ID images ready outside repo if required by form.
- Confirm at least one team member can attend final round on 2026-05-23 at VinUni.

## Completion Checklist

- Report is coherent without appendix.
- Forecast section includes leakage controls.
- Business recommendations are quantified where possible.
- All final numbers are reproducible from repo commands.
