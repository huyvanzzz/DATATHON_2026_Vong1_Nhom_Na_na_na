# EDA Storytelling Implementation Plan

> **For implementer:** REQUIRED WORKFLOW: build validated data marts first, then charts, then insight text. Every chart must answer "what, why, likely next, action".

**Goal:** Tạo 5 insight EDA có chiều sâu kinh doanh để tối đa hóa phần 60 điểm.

**Architecture:** Tạo data marts trong `src/datathon/eda_marts.py`, chart functions trong `src/datathon/plots.py`, notebook `notebooks/02_eda_storytelling.ipynb` chỉ orchestrate và export figures.

**Tech Stack:** pandas, numpy, matplotlib/seaborn, scipy optional.

---

## Target Files

- Create: `src/datathon/eda_marts.py`
- Create: `src/datathon/plots.py`
- Create: `tests/test_eda_marts.py`
- Create: `notebooks/02_eda_storytelling.ipynb`
- Create: `reports/figures/fig01_seasonality_revenue.png`
- Create: `reports/figures/fig02_promo_margin_tradeoff.png`
- Create: `reports/figures/fig03_customer_value_segments.png`
- Create: `reports/figures/fig04_operations_returns_satisfaction.png`
- Create: `reports/figures/fig05_traffic_quality_revenue.png`
- Create: `reports/tables/eda_key_metrics.csv`

## Central Story

Main question:

> "Doanh thu của fashion e-commerce này đang được thúc đẩy bởi nhu cầu thật, khuyến mãi, hiệu quả vận hành, hay chất lượng traffic?"

Report flow:

1. Demand: seasonality and trend.
2. Margin: promotion effectiveness and trade-off.
3. Customer: valuable and repeatable segments.
4. Operations: stockout, delivery, reviews, returns.
5. Marketing: traffic source quality as leading indicator.

## Task 1: Build `daily_sales_mart`

**Files:**

- Modify: `src/datathon/eda_marts.py`
- Create: `tests/test_eda_marts.py`

**Expected columns:**

- `Date`, `Revenue`, `COGS`
- `gross_margin`, `gross_margin_rate`
- `year`, `month`, `week`, `day_of_week`, `day_of_year`
- `revenue_7d_mean`, `revenue_30d_mean`
- `revenue_yoy_growth` where safe

**Tests:**

- `gross_margin == Revenue - COGS`.
- rolling columns do not create duplicate rows.
- dates are sorted and unique.

## Task 2: Build `order_item_fact`

**Inputs:** `orders`, `order_items`, `products`, `promotions`, `payments`, `shipments`, `returns`, `reviews`, `geography`.

**Expected derived fields:**

- `gross_line_revenue = quantity * unit_price`
- `net_line_revenue = gross_line_revenue - discount_amount`
- `line_cogs = quantity * products.cogs`
- `line_margin = net_line_revenue - line_cogs`
- `discount_rate = discount_amount / gross_line_revenue`
- `has_promo`, `has_second_promo`, `promo_type`, `promo_channel`
- `is_returned`, `return_quantity`, `refund_amount`, `return_reason`
- `delivery_days = delivery_date - ship_date`
- `order_to_ship_days = ship_date - order_date`
- `region`, `city`, `category`, `segment`, `size`

**Join safeguards:**

- Check row count after joining products equals order_items row count.
- Joining returns/reviews may expand rows; aggregate return/review to order_id/product_id before merge.
- Do not join raw reviews directly if multiple reviews per item cause revenue duplication.

## Task 3: Insight 1 - Seasonality And Revenue Trend

**Chart:** monthly line chart of Revenue with 7/30-day rolling average and year-over-year comparison.

**Metrics:**

- Monthly total revenue.
- Monthly gross margin rate.
- Top/bottom months by historical average.
- YoY growth by year and month.
- Outlier days using robust z-score or IQR.

**Insight template:**

- What happened: identify peak months, trough months, trend direction.
- Why happened: connect to promo calendar or traffic seasonality where supported.
- What will happen: if same seasonal pattern repeats, high-demand windows should recur.
- What to do: pre-build inventory/media 4-6 weeks before peak; reduce stockout risk.

## Task 4: Insight 2 - Promotion Effectiveness And Margin Trade-Off

**Chart:** clustered bar for revenue/margin/return rate by promo type/channel; boxplot for discount rate by category.

**Metrics:**

- Revenue per order item with promo vs without promo.
- Gross margin rate with promo vs without promo.
- Average order value by promo flag.
- Return rate and refund amount by promo flag/type.
- Uplift proxy around promo periods: compare promo window to same-length pre-window by category.

**Diagnostic warning:**

Promo is not randomized. Avoid causal language like "promo caused". Use "associated with" unless you add matched comparison by category/time.

**Business action examples:**

- Keep promo types with positive net margin and low return rate.
- Tighten `min_order_value` for promos that lift volume but destroy margin.
- Limit stackable promos if double promo has worse margin/return profile.

## Task 5: Insight 3 - Customer Segmentation By Value And Frequency

**Chart:** heatmap `age_group x acquisition_channel` or `region x age_group` for return-adjusted revenue per customer; grouped bar for repeat purchase rate.

**Customer features:**

- `frequency = number_of_orders`
- `monetary = total_payment_value` or net revenue attributed to customer
- `recency = max_date - last_order_date`
- `return_adjusted_value = monetary - refund_amount`
- `repeat_flag = frequency >= 2`
- `tenure_days = max_date - signup_date`

**Segments:**

- Simple RFM quantiles first.
- Optional clustering only after RFM table is validated.

**Business action examples:**

- Remarketing priority for high-value/high-frequency customers.
- Win-back for high monetary but low recent activity.
- Reduce CAC in channels with low repeat and high return-adjusted loss.

## Task 6: Insight 4 - Operations Impact On Returns And Satisfaction

**Charts:**

- Scatter: `stockout_days` vs `units_sold` or category revenue proxy.
- Heatmap: `fill_rate` bucket vs return rate/review rating.
- Bar: delivery delay by region and return reason.

**Metrics:**

- `stockout_days`, `fill_rate`, `sell_through_rate` by category/month.
- Delivery days by region.
- Rating average by delay bucket.
- Return rate by size/category/return reason.
- Refund amount by return reason.

**Join approach:**

- Inventory is monthly product-level; aggregate order item fact to product-month before joining.
- Use `Date.to_period("M")` or month-end mapping consistently.

**Business action examples:**

- Raise safety stock for high sell-through/high stockout SKUs.
- Fix size guidance for categories with high `wrong_size`.
- Prioritize logistics lanes with high delay and low ratings.

## Task 7: Insight 5 - Traffic Quality To Revenue Conversion

**Chart:** line chart sessions and revenue; scatter sessions vs revenue by traffic source; bar for bounce rate and session duration by source.

**Metrics:**

- Daily sessions, unique visitors, page views by source.
- Bounce rate and average session duration by source.
- Correlation between traffic and revenue at lags 0, 1, 3, 7, 14 days.
- Revenue per session proxy by day/source where attribution is possible through `orders.order_source`.

**Important distinction:**

`web_traffic.traffic_source` is daily by source, while `orders.order_source` is order-level. Use both:

- `web_traffic`: volume/engagement source quality.
- `orders`: realized orders/revenue by source.

**Business action examples:**

- Reallocate budget to sources with low bounce, long session, and strong revenue/order share.
- Optimize landing page for sources with high bounce and weak conversion.
- Use traffic as leading indicator only if lag correlation is stable.

## Task 8: Write Insight Text

For each chart, write exactly four short sentences:

1. `Mô tả:` what happened, where, and how large.
2. `Giải thích:` likely driver backed by related table.
3. `Dự báo:` likely next pattern if current trend continues.
4. `Hành động:` action, expected business benefit, and trade-off.

## Task 9: Export Final Artifacts

**Command target:**

```powershell
$env:PYTHONPATH="D:\Datathon_vin\src"; jupyter nbconvert --execute notebooks/02_eda_storytelling.ipynb --to notebook --inplace
```

**Expected outputs:**

- 5 figure PNG files.
- `reports/tables/eda_key_metrics.csv`.
- Markdown/LaTeX-ready captions and insight text.

## Completion Checklist

- All 5 insights use at least two related tables or a strong reason why one table is sufficient.
- Every figure has title, axis labels, unit, and caption.
- Every recommendation is specific enough to act on.
- No chart is included only because it looks interesting.
