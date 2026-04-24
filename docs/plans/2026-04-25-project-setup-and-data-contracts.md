# Project Setup And Data Contracts Implementation Plan

> **For implementer:** REQUIRED WORKFLOW: write a failing test first, implement the smallest code to pass, then refactor.

**Goal:** Tạo nền tảng repo sạch để MCQ, EDA, forecast và report dùng chung logic, có kiểm tra schema/leakage.

**Architecture:** `src/datathon/` chứa loader, schema, metrics, feature utilities. Notebook chỉ gọi hàm đã test; output cố định vào `outputs/`, `reports/figures/`, `reports/tables/`.

**Tech Stack:** Python, pandas, numpy, pytest, scikit-learn.

---

## Target Files

- Create: `src/datathon/__init__.py`
- Create: `src/datathon/config.py`
- Create: `src/datathon/io.py`
- Create: `src/datathon/schema.py`
- Create: `src/datathon/metrics.py`
- Create: `src/datathon/features.py`
- Create: `tests/test_io_schema.py`
- Create: `tests/test_metrics.py`
- Create: `outputs/.gitkeep`
- Create: `reports/figures/.gitkeep`
- Create: `reports/tables/.gitkeep`
- Optional create: `pyproject.toml` if repo does not already have dependency config.

## Task 1: Create Reproducible Project Skeleton

**Step 1: Write failing test**

Create `tests/test_io_schema.py`:

```python
from pathlib import Path

from datathon.config import DATA_DIR


def test_data_dir_points_to_existing_folder():
    assert Path(DATA_DIR).exists()
```

**Step 2: Run test to verify it fails**

Run:

```powershell
python -m pytest tests/test_io_schema.py -q
```

Expected: FAIL because `datathon.config` does not exist.

**Step 3: Implement minimal code**

Create `src/datathon/config.py`:

```python
from pathlib import Path

PROJECT_ROOT = Path(__file__).resolve().parents[2]
DATA_DIR = PROJECT_ROOT / "data"
OUTPUT_DIR = PROJECT_ROOT / "outputs"
REPORTS_DIR = PROJECT_ROOT / "reports"
FIGURES_DIR = REPORTS_DIR / "figures"
TABLES_DIR = REPORTS_DIR / "tables"
RANDOM_SEED = 42
```

**Step 4: Run test to verify it passes**

Run:

```powershell
$env:PYTHONPATH="D:\Datathon_vin\src"; python -m pytest tests/test_io_schema.py -q
```

Expected: PASS.

**Step 5: Commit**

```powershell
git add src/datathon tests outputs reports
git commit -m "chore: scaffold datathon project structure"
```

## Task 2: Add CSV Loader Contracts

**Files:**

- Modify: `src/datathon/io.py`
- Modify: `tests/test_io_schema.py`

**Step 1: Write failing tests**

Add tests that required files exist and date parsing works:

```python
from datathon.io import load_table


def test_load_sales_parses_date_column():
    df = load_table("sales")
    assert "Date" in df.columns
    assert str(df["Date"].dtype).startswith("datetime64")
    assert df["Date"].is_monotonic_increasing


def test_load_orders_parses_order_date():
    df = load_table("orders")
    assert str(df["order_date"].dtype).startswith("datetime64")
```

**Step 2: Run test to verify it fails**

Run:

```powershell
$env:PYTHONPATH="D:\Datathon_vin\src"; python -m pytest tests/test_io_schema.py -q
```

Expected: FAIL because `load_table` does not exist.

**Step 3: Implement minimal loader**

```python
import pandas as pd

from datathon.config import DATA_DIR

DATE_COLUMNS = {
    "sales": ["Date"],
    "sample_submission": ["Date"],
    "orders": ["order_date"],
    "customers": ["signup_date"],
    "promotions": ["start_date", "end_date"],
    "shipments": ["ship_date", "delivery_date"],
    "returns": ["return_date"],
    "reviews": ["review_date"],
    "inventory": ["snapshot_date"],
    "web_traffic": ["date"],
}


def load_table(name: str) -> pd.DataFrame:
    path = DATA_DIR / f"{name}.csv"
    return pd.read_csv(path, parse_dates=DATE_COLUMNS.get(name, []))
```

**Step 4: Run test**

Expected: PASS.

## Task 3: Add Schema Validation

**Files:**

- Modify: `src/datathon/schema.py`
- Modify: `tests/test_io_schema.py`

**Step 1: Write failing tests**

```python
from datathon.schema import validate_required_columns


def test_sales_schema_has_required_columns():
    missing = validate_required_columns("sales")
    assert missing == []


def test_orders_schema_has_required_columns():
    missing = validate_required_columns("orders")
    assert missing == []
```

**Step 2: Implement schema map**

```python
from datathon.io import load_table

REQUIRED_COLUMNS = {
    "sales": ["Date", "Revenue", "COGS"],
    "sample_submission": ["Date", "Revenue", "COGS"],
    "orders": ["order_id", "order_date", "customer_id", "zip", "order_status", "payment_method", "device_type", "order_source"],
    "order_items": ["order_id", "product_id", "quantity", "unit_price", "discount_amount", "promo_id", "promo_id_2"],
    "products": ["product_id", "product_name", "category", "segment", "size", "color", "price", "cogs"],
    "customers": ["customer_id", "zip", "city", "signup_date", "gender", "age_group", "acquisition_channel"],
    "promotions": ["promo_id", "promo_name", "promo_type", "discount_value", "start_date", "end_date", "applicable_category", "promo_channel", "stackable_flag", "min_order_value"],
    "geography": ["zip", "city", "region", "district"],
    "payments": ["order_id", "payment_method", "payment_value", "installments"],
    "shipments": ["order_id", "ship_date", "delivery_date", "shipping_fee"],
    "returns": ["return_id", "order_id", "product_id", "return_date", "return_reason", "return_quantity", "refund_amount"],
    "reviews": ["review_id", "order_id", "product_id", "customer_id", "review_date", "rating", "review_title"],
    "inventory": ["snapshot_date", "product_id", "stock_on_hand", "units_received", "units_sold", "stockout_days", "days_of_supply", "fill_rate", "stockout_flag", "overstock_flag", "reorder_flag", "sell_through_rate", "product_name", "category", "segment", "year", "month"],
    "web_traffic": ["date", "sessions", "unique_visitors", "page_views", "bounce_rate", "avg_session_duration_sec", "traffic_source"],
}


def validate_required_columns(name: str) -> list[str]:
    df = load_table(name)
    return [col for col in REQUIRED_COLUMNS[name] if col not in df.columns]
```

**Step 3: Run tests**

Expected: PASS.

## Task 4: Add Business Integrity Checks

**Files:**

- Modify: `src/datathon/schema.py`
- Modify: `tests/test_io_schema.py`

**Checks to implement:**

- `products.cogs < products.price` for every product.
- `payments.order_id` unique.
- `orders.order_id` unique.
- `shipments.order_id` unique or at most one shipment per order.
- `sales.Date` unique and continuous enough to support daily forecasting.
- `sample_submission.Date` unique and sorted.

**TDD example:**

```python
from datathon.schema import run_integrity_checks


def test_integrity_checks_pass_on_raw_data():
    results = run_integrity_checks()
    failed = {name: value for name, value in results.items() if not value}
    assert failed == {}
```

## Task 5: Add Metrics Utilities

**Files:**

- Create: `src/datathon/metrics.py`
- Create: `tests/test_metrics.py`

**Step 1: Write failing tests**

```python
import numpy as np

from datathon.metrics import mae, rmse, r2


def test_regression_metrics_are_correct_for_simple_case():
    y_true = np.array([1.0, 2.0, 3.0])
    y_pred = np.array([1.0, 2.0, 5.0])

    assert mae(y_true, y_pred) == 2.0 / 3.0
    assert round(rmse(y_true, y_pred), 6) == round((4.0 / 3.0) ** 0.5, 6)
    assert round(r2(y_true, y_pred), 6) == round(1 - 4.0 / 2.0, 6)
```

**Step 2: Implement wrappers**

Use `sklearn.metrics.mean_absolute_error`, `root_mean_squared_error`, `r2_score`.

## Task 6: Add Feature Leakage Guard

**Files:**

- Create or modify: `src/datathon/features.py`
- Create: `tests/test_features.py`

**Required behavior:**

- Lag features must be shifted by at least one day.
- Rolling features must only use past observations.
- Future horizon features must be generated from date or pre-known internal schedules only.

**Test case:**

```python
import pandas as pd

from datathon.features import add_lag_features


def test_lag_feature_uses_previous_day_only():
    df = pd.DataFrame({
        "Date": pd.date_range("2022-01-01", periods=3),
        "Revenue": [10, 20, 30],
    })
    out = add_lag_features(df, target="Revenue", lags=[1])
    assert pd.isna(out.loc[0, "Revenue_lag_1"])
    assert out.loc[1, "Revenue_lag_1"] == 10
    assert out.loc[2, "Revenue_lag_1"] == 20
```

## Completion Checklist

- `python -m pytest -q` passes.
- Importing `datathon` works with documented `PYTHONPATH` or editable install.
- All raw CSV schemas are validated before any analysis.
- The repo has output folders but no generated large artifacts committed unless needed.
