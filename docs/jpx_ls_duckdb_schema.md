# JPX LS Research Dashboard – DuckDB Table Design (Aligned with Screen Spec)

## Scope
This schema is designed to support the following screens and workflows:

- **Runs List**: sortable metrics (TotalRet, SR, MaxDD, WR day/pos, Turnover)
- **Run Detail**: equity curve, drawdown, daily table, metadata/config, feature importance
- **Day Detail**: daily LS positions list, +/− result, top/bottom contributors
- (Optional) **Compare**: multi-run metrics and curves

The database is optimized for **read-heavy analytics** and **append-only** ingestion of experiment runs.

**Default Connection:** `data/dashboard.duckdb`

---

## Conventions

### Identifiers
- `run_id`: **UUID** string (recommended) or deterministic hash of config.
- `asof_date`: date in `YYYY-MM-DD` (DuckDB `DATE`).
- `code`: JPX security code as `VARCHAR` (e.g., `"7203"`).

### Units
- Returns are stored as **decimal fraction** (e.g., 0.0123 = 1.23%).
- PnL is stored in **native PnL units** (you choose: yen, bps, notional-based currency).  
  If you want percent-only, store PnL = return and keep `pnl_unit = "return"`.

### Required vs Optional
Tables below are split into:
- **Core**: required for MVP screens
- **Optional**: add later for richer analytics

---

## Core Tables

### 1) `runs` (Run Registry)
Stores one row per experiment run.

```sql
CREATE TABLE IF NOT EXISTS runs (
  run_id           VARCHAR PRIMARY KEY,
  run_name         VARCHAR NOT NULL,
  model_type       VARCHAR NOT NULL,        -- e.g., 'Ranker', 'Ridge', 'LGBM'
  created_at       TIMESTAMP NOT NULL DEFAULT now(),
  commit_hash      VARCHAR,                 -- git commit (recommended)
  data_version     VARCHAR,                 -- e.g., dataset snapshot id / tag
  universe_name    VARCHAR,                 -- e.g., 'JPX_Prime_Shortable'
  period_preset    VARCHAR,                 -- default preset: 'test'/'val'/'train'
  notes            VARCHAR,

  -- Stored as JSON strings to keep schema flexible
  config_json      JSON,                    -- full run configuration
  tags_json        JSON                     -- JSON array: ["per-heavy","sector-aug"]
);
```

**Indexes (optional):**
```sql
CREATE INDEX IF NOT EXISTS idx_runs_model_type ON runs(model_type);
CREATE INDEX IF NOT EXISTS idx_runs_created_at ON runs(created_at);
```

---

### 2) `run_periods` (Train/Val/Test split)
Defines canonical splits per run (supports presets in UI).

```sql
CREATE TABLE IF NOT EXISTS run_periods (
  run_id       VARCHAR NOT NULL,
  preset       VARCHAR NOT NULL,          -- 'train'|'val'|'test'
  date_from    DATE NOT NULL,
  date_to      DATE NOT NULL,             -- inclusive end
  PRIMARY KEY (run_id, preset),
  FOREIGN KEY (run_id) REFERENCES runs(run_id)
);
```

---

### 3) `metrics_daily` (Equity Curve + Daily Table)
One row per run per day. Supports Run Detail charts and daily table.

```sql
CREATE TABLE IF NOT EXISTS metrics_daily (
  run_id          VARCHAR NOT NULL,
  asof_date       DATE NOT NULL,

  -- Daily metrics
  daily_return    DOUBLE,        -- decimal fraction
  daily_pnl       DOUBLE,
  long_pnl        DOUBLE,
  short_pnl       DOUBLE,

  -- Exposures (optional but recommended)
  gross_exposure  DOUBLE,        -- sum(|w|)
  net_exposure    DOUBLE,        -- sum(w)
  turnover        DOUBLE,        -- daily turnover

  -- Win rates / hit ratios
  wr_day_flag     BOOLEAN,       -- daily_pnl > 0 (or daily_return>0)
  wr_pos_today    DOUBLE,        -- position-level win rate for that day (0..1)

  PRIMARY KEY (run_id, asof_date),
  FOREIGN KEY (run_id) REFERENCES runs(run_id)
);
```

> Note: cumulative series (cum_return, drawdown) can be computed on the fly via SQL window functions or stored in a materialized view.

---

### 4) `positions` (Day Detail LS list)
One row per run per day per code.

```sql
CREATE TABLE IF NOT EXISTS positions (
  run_id          VARCHAR NOT NULL,
  asof_date       DATE NOT NULL,
  code            VARCHAR NOT NULL,

  side            VARCHAR NOT NULL,      -- 'LONG' or 'SHORT'
  weight          DOUBLE NOT NULL,       -- portfolio weight (signed or absolute)
  asset_name      VARCHAR,               -- optional, can be joined from master
  sector          VARCHAR,               -- optional

  -- Realized performance for that day (or bar)
  asset_return    DOUBLE,                -- decimal fraction
  contribution_pnl DOUBLE,               -- side-adjusted contribution
  result_flag     BOOLEAN,               -- contribution_pnl > 0

  PRIMARY KEY (run_id, asof_date, code),
  FOREIGN KEY (run_id) REFERENCES runs(run_id)
);
```

**Recommended indexes (DuckDB supports indexes but often scans are fine; use if needed):**
```sql
CREATE INDEX IF NOT EXISTS idx_positions_run_date ON positions(run_id, asof_date);
CREATE INDEX IF NOT EXISTS idx_positions_code_date ON positions(code, asof_date);
```

---

### 5) `feature_importance` (Run Detail sidebar)
Stores feature ranking / coefficients for a run.

```sql
CREATE TABLE IF NOT EXISTS feature_importance (
  run_id          VARCHAR NOT NULL,
  feature_name    VARCHAR NOT NULL,
  importance      DOUBLE NOT NULL,
  rank            INTEGER,
  feature_group   VARCHAR,               -- e.g., 'price'|'financial'|'sector'
  method          VARCHAR,               -- e.g., 'gain','coef','permutation'
  PRIMARY KEY (run_id, feature_name),
  FOREIGN KEY (run_id) REFERENCES runs(run_id)
);
```

---

## Optional Tables (Add Later)

### 6) `run_artifacts` (File pointers / checksums)
Track stored parquet/json artifacts on disk/object storage.

```sql
CREATE TABLE IF NOT EXISTS run_artifacts (
  run_id        VARCHAR NOT NULL,
  artifact_type VARCHAR NOT NULL,        -- 'predictions','positions','result_json', etc.
  uri           VARCHAR NOT NULL,        -- file path or s3://...
  checksum      VARCHAR,
  created_at    TIMESTAMP NOT NULL DEFAULT now(),
  PRIMARY KEY (run_id, artifact_type),
  FOREIGN KEY (run_id) REFERENCES runs(run_id)
);
```

### 7) `metrics_summary` (Cached period aggregates)
Precomputed aggregates for Runs List sorting by preset (fast UI).

```sql
CREATE TABLE IF NOT EXISTS metrics_summary (
  run_id          VARCHAR NOT NULL,
  preset          VARCHAR NOT NULL,      -- 'train'|'val'|'test' or 'custom'
  date_from       DATE NOT NULL,
  date_to         DATE NOT NULL,

  total_return    DOUBLE,
  sharpe          DOUBLE,
  max_drawdown    DOUBLE,
  wr_day          DOUBLE,
  wr_pos          DOUBLE,
  turnover        DOUBLE,

  computed_at     TIMESTAMP NOT NULL DEFAULT now(),
  PRIMARY KEY (run_id, preset, date_from, date_to),
  FOREIGN KEY (run_id) REFERENCES runs(run_id)
);
```

### 8) `security_master` (Optional, for names/sectors)
```sql
CREATE TABLE IF NOT EXISTS security_master (
  code        VARCHAR PRIMARY KEY,
  asset_name  VARCHAR,
  sector      VARCHAR,
  market      VARCHAR
);
```

---

## Views / Queries for the UI

### Equity curve + drawdown (computed on the fly)
```sql
-- Example: produce cumulative return and drawdown series for a run in a date range.
WITH base AS (
  SELECT
    asof_date,
    daily_return,
    COALESCE(daily_return, 0.0) AS r
  FROM metrics_daily
  WHERE run_id = $run_id
    AND asof_date BETWEEN $from AND $to
  ORDER BY asof_date
),
cum AS (
  SELECT
    asof_date,
    daily_return,
    exp(sum(ln(1.0 + r)) OVER (ORDER BY asof_date)) - 1.0 AS cum_return
  FROM base
),
dd AS (
  SELECT
    asof_date,
    daily_return,
    cum_return,
    (cum_return - max(cum_return) OVER (ORDER BY asof_date)) AS drawdown
  FROM cum
)
SELECT * FROM dd ORDER BY asof_date;
```

### Runs List metrics (from `metrics_summary`)
```sql
SELECT
  r.run_id, r.run_name, r.model_type,
  p.date_from, p.date_to,
  s.total_return, s.sharpe, s.max_drawdown,
  s.wr_day, s.wr_pos, s.turnover,
  r.created_at, r.commit_hash
FROM runs r
JOIN run_periods p
  ON p.run_id = r.run_id AND p.preset = 'test'
LEFT JOIN metrics_summary s
  ON s.run_id = r.run_id AND s.preset = 'test'
     AND s.date_from = p.date_from AND s.date_to = p.date_to
ORDER BY s.sharpe DESC;
```

### Day Detail (positions list)
```sql
SELECT
  code, asset_name, sector, side, weight,
  asset_return, contribution_pnl,
  CASE WHEN contribution_pnl > 0 THEN '+' ELSE '-' END AS result
FROM positions
WHERE run_id = $run_id AND asof_date = $date
ORDER BY contribution_pnl DESC;
```

### Top/Bottom contributors (Day Detail cards)
```sql
-- Top
SELECT code, contribution_pnl
FROM positions
WHERE run_id = $run_id AND asof_date = $date
ORDER BY contribution_pnl DESC
LIMIT 5;

-- Bottom
SELECT code, contribution_pnl
FROM positions
WHERE run_id = $run_id AND asof_date = $date
ORDER BY contribution_pnl ASC
LIMIT 5;
```

---

## Minimum Data Required for MVP
To satisfy the MD screen spec, you need at least:
- `runs`
- `run_periods`
- `metrics_daily`
- `positions`
- `feature_importance`

If the Runs List must be fast and sortable across many runs, add:
- `metrics_summary`

---

## Notes on Performance
- DuckDB is fast for scans; start without heavy indexing.
- Prefer **partitioning by `run_id`** in file-based artifacts (parquet) and load into DuckDB.
- For UI latency, `metrics_summary` acts as a cache.

---

## Versioning & Reproducibility (Recommended Fields)
Store these in `runs`:
- `commit_hash`
- `data_version`
- `config_json`
- `tags_json`
- `universe_name`
- `notes`

These are the “minimum viable reproducibility” signals for research workflows.
