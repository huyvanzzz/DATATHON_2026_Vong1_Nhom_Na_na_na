# Datathon 2026 Round 1 Implementation Plan

> **For implementer:** REQUIRED WORKFLOW: implement task-by-task using TDD where code behavior is testable. Do not skip validation, leakage checks, or reproducibility steps.

**Goal:** Hoàn thành Round 1 gồm MCQ, EDA/report 4 trang, forecasting submission, GitHub repo tái lập được.

**Architecture:** Tách bài thành các workstream độc lập: data contracts, MCQ computation, EDA story marts, forecasting pipeline, explainability, report packaging. Mọi notebook nên gọi hàm từ `src/datathon/` để tránh logic rải rác và dễ test.

**Tech Stack:** Python, pandas, numpy, scikit-learn, matplotlib/seaborn, statsmodels optional, LightGBM/XGBoost optional, SHAP optional, LaTeX NeurIPS template.

---

## Skill Usage

- `brainstorming`: dùng để khóa phạm vi, giả định, non-goals, rủi ro.
- `autoresearch`: dùng để chọn nguồn phương pháp và literature notes trong `docs/research/2026-04-25-literature-notes.md`.
- `writing-plans`: dùng để chia workstream thành file plan nhỏ.
- `tdd-workflow`: dùng cho loader, schema checks, MCQ functions, feature generation, metrics, leakage checks.

## Understanding Summary

- Bài thi có 100 điểm: MCQ 20, EDA 60, Forecasting 20.
- Dữ liệu nằm trong `data/`, gồm master, transaction, analytical, operational tables.
- Report tối đa 4 trang theo template NeurIPS, có EDA và forecasting method.
- Forecast phải dự báo `Revenue` trong giai đoạn 2023-01-01 đến 2024-07-01; file nộp có cột `Date,Revenue,COGS`.
- Không dùng dữ liệu ngoài làm feature. Nguồn nghiên cứu chỉ dùng để thiết kế phương pháp và trích dẫn.
- EDA nên theo câu chuyện lớn: "Doanh thu được kéo bởi nhu cầu thật, khuyến mãi, vận hành, hay traffic?"
- Bạn sẽ implement sau; phase này chỉ tạo handoff plan.

## Assumptions

- Repo sẽ thêm package `src/datathon/` để tái sử dụng logic giữa notebook, scripts, tests.
- `data/sample_submission.csv` chỉ là format/order file, không được xem là ground truth tương lai.
- Nếu một thư viện như LightGBM/SHAP chưa cài được, dùng fallback scikit-learn `HistGradientBoostingRegressor` và permutation importance.
- Bài nộp Kaggle cần dự báo cả `Revenue` và `COGS` vì sample có cả hai cột, dù rubric nhấn mạnh Revenue.
- Các biểu đồ final xuất ra `reports/figures/` và bảng metric xuất ra `reports/tables/`.

## Explicit Non-Goals

- Không xây dashboard tương tác nếu chưa hoàn thành report 4 trang.
- Không dùng external holidays/weather/macro data vì vi phạm ràng buộc đề.
- Không tối ưu model bằng leaderboard probing.
- Không viết mọi thứ trong một notebook duy nhất.

## Workstream Map

| Workstream | File plan | Main deliverables |
|---|---|---|
| 0. Project setup and contracts | `docs/plans/2026-04-25-project-setup-and-data-contracts.md` | `src/datathon/`, tests, schema checks, reproducible commands |
| 1. MCQ | `docs/plans/2026-04-25-mcq-plan.md` | `outputs/mcq_answers.md`, notebook/script tính 10 câu |
| 2. EDA storytelling | `docs/plans/2026-04-25-eda-storytelling-plan.md` | 5 insight packages, figures, metric tables |
| 3. Forecasting | `docs/plans/2026-04-25-forecasting-tdd-plan.md` | backtest metrics, trained model, `outputs/submission.csv`, explainability |
| 4. Report/submission | `docs/plans/2026-04-25-report-and-submission-plan.md` | final PDF, GitHub README, checklist nộp bài |

## Recommended Sequence

1. Implement project skeleton and data contracts.
2. Compute MCQ answers early; this exposes join issues and schema surprises.
3. Build EDA data marts before making charts.
4. Produce first-pass EDA figures and insight text.
5. Build forecasting baseline and time-based CV.
6. Add ML model, feature importance/SHAP, and final submission.
7. Assemble NeurIPS report and prune aggressively to 4 pages.

## Decision Log

| Decision | Alternatives | Why |
|---|---|---|
| Use a single business narrative for EDA | Many unrelated charts | Rubric rewards storytelling, depth, and prescriptive insight. |
| Keep 5 EDA insight tracks | 10+ small analyses | Better depth per chart and fits 4-page limit. |
| Use expanding-window validation | Random split | Time series random split leaks future information. |
| Start with robust tabular/time-series baselines | Jump to deep learning | Faster, more explainable, easier to defend in report. |
| Explain model with Tree SHAP/permutation importance | Only report leaderboard metrics | Rubric explicitly asks explainability. |

## Risk Register

| Risk | Impact | Mitigation |
|---|---|---|
| Data leakage from future dates or sample submission | Disqualification for Part 3 | Add tests for feature availability and shifted lags. |
| MCQ Q7 ambiguity: local `sales.csv` has no region | Wrong answer | Reconstruct region revenue from transactions and document assumption; verify if another `sales_train.csv` exists. |
| EDA overfits to pretty charts without action | Low Part 2 score | Every chart must end with quantified business action. |
| Forecast features unavailable in future | Backtest looks good, submission bad | Maintain feature availability matrix before training. |
| Report exceeds 4 pages | Submission issue | Use 5 figures max, appendix only if allowed. |

## Definition Of Done

- All 10 MCQ answers computed by reproducible code.
- At least 5 EDA figures have titles, axis labels, notes, and one business action each.
- Forecasting has baseline, improved model, time-based CV metrics MAE/RMSE/R2, and no-leakage checks.
- `outputs/submission.csv` matches `data/sample_submission.csv` row order and columns.
- Report PDF fits 4 pages excluding references/appendix.
- README explains how to reproduce MCQ, EDA, training, and submission.
