# Datathon Task Index

Use this file as the execution checklist. Details live in `docs/plans/`.

## Phase 0: Setup

- [ ] Create `src/datathon/` package.
- [ ] Add data loaders and schema contracts.
- [ ] Add integrity checks for raw CSVs.
- [ ] Add regression metric utilities.
- [ ] Add feature leakage guard tests.

## Phase 1: MCQ

- [ ] Implement `answer_q1()` inter-order gap.
- [ ] Implement `answer_q2()` segment gross margin.
- [ ] Implement `answer_q3()` Streetwear return reason.
- [ ] Implement `answer_q4()` lowest bounce traffic source.
- [ ] Implement `answer_q5()` promo usage share.
- [ ] Implement `answer_q6()` age group order intensity.
- [ ] Resolve Q7 regional revenue ambiguity and implement answer.
- [ ] Implement `answer_q8()` cancelled payment method.
- [ ] Implement `answer_q9()` size return rate.
- [ ] Implement `answer_q10()` installment payment value.
- [ ] Render `outputs/mcq_answers.md`.

## Phase 2: EDA

- [ ] Build `daily_sales_mart`.
- [ ] Build `order_item_fact`.
- [ ] Build customer RFM/CLV proxy table.
- [ ] Build product-month operations table.
- [ ] Build traffic-source quality table.
- [ ] Export five final figures.
- [ ] Write four-sentence insight block per figure.
- [ ] Save `reports/tables/eda_key_metrics.csv`.

## Phase 3: Forecasting

- [ ] Validate sample submission contract.
- [ ] Generate date features.
- [ ] Generate lag/rolling features with leakage tests.
- [ ] Build feature availability matrix.
- [ ] Implement seasonal baselines.
- [ ] Implement expanding-window CV.
- [ ] Train tabular ML candidate model.
- [ ] Compare baseline vs final metrics.
- [ ] Generate feature importance/SHAP artifacts.
- [ ] Write `outputs/submission.csv`.
- [ ] Validate submission format.

## Phase 4: Report And Packaging

- [ ] Create figure inventory.
- [ ] Create BibTeX references.
- [ ] Draft 4-page NeurIPS report.
- [ ] Compile final PDF.
- [ ] Write README reproduce commands.
- [ ] Final checklist before Kaggle/form submission.
