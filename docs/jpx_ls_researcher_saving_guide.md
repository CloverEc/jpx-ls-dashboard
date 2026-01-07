# JPX LS Research Dashboard – Researcher Saving Guide (Runs, Artifacts, and Metrics)

## Purpose
This guide standardizes how researchers create and save experiment runs so that:
- the **Runs List** stays sortable and comparable,
- any run can be **reproduced** later,
- the dashboard can **drill down** from PnL → daily → positions consistently.

This aligns with the dashboard screen spec and DuckDB schema.

---

## What is a “Run”?
A **run** is a single, immutable experiment instance that captures:
- data split (train/val/test)
- universe definition (which stocks are tradable)
- model type and parameters
- feature set
- predictions/positions and backtest outputs
- metrics (daily + summary)

Once a run is saved, treat it as **append-only** and **do not overwrite** it. Create a new run for changes.

---

## Required Outputs (Artifacts)
For every run, produce and store the following artifacts:

1) **`metrics_daily`** (must)
- one row per date with daily_return/daily_pnl, long/short pnl, exposures, turnover
- supports equity curve & daily table

2) **`positions`** (must)
- one row per date per code with side, weight, asset_return, contribution_pnl
- supports Day Detail

3) **`feature_importance`** (must)
- feature_name + importance + rank (+ group/method)
- supports Run Detail sidebar

4) **Run metadata** (must)
- model_type
- config_json (full config)
- commit_hash (git)
- data_version (dataset snapshot id)
- period presets (train/val/test)

Optional but recommended:
- `predictions.parquet` (scores per date/code)
- `result.json` (full evaluation dump)
- `run_artifacts` table entries (URIs + checksums)

---

## Run Naming & Tags (Recommended Standard)
### Run Name Pattern
Use something searchable and stable:

```
{project}-{model}-{universe}-{feature_set}-{preset}-{yyyymmddHHMM}
```
Example:
```
jpxls-ranker-prime_shortable-fset_v12-test-20260107T1400
```

### Tags
Keep tags short and composable:
- `per-heavy`
- `sector-aug`
- `shortable-only`
- `ridge-baseline`
- `no-per-fill0`

Store tags as a JSON array (e.g., `["per-heavy","sector-aug"]`).

---

## Config JSON (What to include)
`config_json` should be sufficient to reproduce the run.

### Must-have fields
- `universe`: filters, eligibility, shortable constraints
- `splits`: train/val/test date ranges
- `labels`: target definition and horizon
- `features`: feature set id and generation params
- `model`: model type + hyperparameters
- `backtest`: transaction costs, slippage, rebalancing rule, caps, leverage
- `risk_rules`: DD limit (e.g., -25%), exposure caps, liquidity constraints
- `evaluation`: metrics settings (annualization, etc.)

### Example (high-level)
```json
{
  "universe": {"name":"JPX_Prime_Shortable","min_volume":1000000},
  "splits": {"train":["2015-01-01","2025-06-30"], "val":["2025-07-01","2025-12-31"], "test":["2026-01-01","2026-12-31"]},
  "model": {"type":"Ranker","params":{"alpha":0.1}},
  "features": {"set_id":"fset_v12","per_fill":"0"},
  "backtest": {"mode":"open_close","fee_bps":2.0,"slippage_bps":1.0},
  "risk_rules": {"max_dd":-0.25}
}
```

---

## Data Versioning
Always record a `data_version` string that identifies the exact dataset snapshot used, e.g.:
- git tag of data repo
- hash/checksum of a parquet bundle
- “jquants_2026-01-05_snapshot”

If `data_version` changes, treat it as a **new run** even if configs are identical.

---

## How to Compute & Store Metrics (Standard)
### Daily win (WR day)
- `wr_day_flag = (daily_pnl > 0)`
- later aggregated as `wr_day = avg(wr_day_flag)`

### Position win (WR pos)
For a given day:
- `result_flag = (contribution_pnl > 0)` for each position row
- `wr_pos_today = avg(result_flag)` across that day’s positions

Across a period:
- `wr_pos = avg(result_flag)` across all positions rows in that period

### Sharpe
Compute from daily returns over the selected range:
- annualized `sqrt(252)`
- store either:
  - only in `metrics_summary`, or
  - compute on the fly for custom ranges

### Max Drawdown
Compute from cumulative return series:
- store in `metrics_summary` for presets

---

## Folder / URI Layout for Artifacts (Recommended)
Even if you load data into DuckDB, keep canonical artifacts on disk/S3:

```
artifacts/
  runs/
    {run_id}/
      config.json
      result.json
      metrics_daily.parquet
      positions.parquet
      feature_importance.parquet
      predictions.parquet   (optional)
```

Store artifact pointers in `run_artifacts`:
- `artifact_type`: e.g., `positions`, `metrics_daily`
- `uri`: local path or `s3://...`
- `checksum`: sha256 (recommended)

---

## Ingestion Checklist (Before saving a run)
1. **Unique run_id** generated (UUID recommended)
2. `runs` row inserted with:
   - run_name, model_type, commit_hash, data_version, config_json, tags_json
3. `run_periods` inserted for train/val/test
4. `metrics_daily` inserted for the full evaluation period(s)
5. `positions` inserted for every trading day
6. `feature_importance` inserted (top N or full list)
7. (Optional) `metrics_summary` computed for presets for fast sorting
8. Basic validation:
   - no missing dates inside the period
   - weights sum approximately to target (e.g., net ~0 for LS)
   - contribution_pnl sums ≈ daily_pnl (within tolerance)

---

## Validation Rules (Recommended)
### Consistency
- For each day: `sum(contribution_pnl)` ≈ `daily_pnl`
- For each day: `wr_pos_today` equals `avg(result_flag)`

### Completeness
- `metrics_daily` has exactly one row per trading day
- `positions` contains both LONG and SHORT rows when expected

### Reproducibility
- `commit_hash` present
- `config_json` present
- `data_version` present

---

## When to Create a New Run vs Update
Create a **new run** when any of these change:
- feature set or feature generation logic
- model hyperparameters
- universe rules (shortable filter, liquidity, etc.)
- backtest assumptions (fees/slippage/rebalance)
- data_version (dataset snapshot)

Only “update” (if you must) for:
- adding optional metadata fields
- adding artifact URIs/checksums
- backfilling `security_master` names/sectors

---

## Practical Tips
- Treat runs as **immutable records**
- Use tags to make future filtering easy
- Prefer preset summaries (`metrics_summary`) for UI speed
- Keep artifacts (parquet/json) as the source of truth; DuckDB is the query layer

---

## Recommended Implementation Pattern

### 1. Database Location
By default, store the DuckDB file at:
```
data/dashboard.duckdb
```
This ensures all researchers are writing to a common (or standard) location.

### 2. Using the `ExperimentRecorder`
Instead of writing raw SQL, use the provided Python utility to ensure schema compliance:

```python
from jpx_dashboard.recorder import ExperimentRecorder

recorder = ExperimentRecorder(db_path="data/dashboard.duckdb")
recorder.start_run(
    run_name="my-experiment-v1",
    config=config_dict,
    ...
)
recorder.log_daily(daily_df)
recorder.log_positions(positions_df)
recorder.save()
```
This class handles UUID generation, JSON serialization, and table insertions automatically.

---

## Minimal Example: What a researcher must save
At minimum, to make the dashboard fully functional:
- `runs`, `run_periods`
- `metrics_daily`, `positions`
- `feature_importance`
