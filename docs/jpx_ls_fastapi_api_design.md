# JPX LS Research Dashboard – FastAPI API Design (Aligned with Screen & DuckDB Spec)

## Purpose
This document defines the **FastAPI API layer** required to serve the JPX Long-Short Research Dashboard.
FastAPI acts as the **contract** between:
- DuckDB (analytics storage),
- the Frontend (React / Next.js / any SPA),
- and offline research pipelines.

FastAPI is **strongly recommended** to:
- standardize access to runs, metrics, and positions,
- enable reproducible analytics,
- decouple UI from database internals,
- provide OpenAPI documentation for future automation.

---

## Architecture Overview

```
[ Research Pipelines ]
        |
        |  (append-only inserts)
        v
     DuckDB
        |
        |  (SQL analytics)
        v
     FastAPI
        |
        |  (JSON / REST)
        v
     Frontend Dashboard
```

FastAPI is **read-heavy**, stateless, and optimized for analytical queries.

---

## API Design Principles
- **Read-only by default** (no mutation endpoints in MVP)
- **Explicit run_id** in all analytical endpoints
- **Date-range driven** analytics (`from`, `to`)
- **Preset-aware** (`train` / `val` / `test`)
- **Deterministic responses** (same inputs → same outputs)

---

## Endpoint Summary

### Runs
| Method | Endpoint | Purpose |
|------|---------|--------|
| GET | `/runs` | List & filter runs |
| GET | `/runs/{run_id}` | Run metadata |
| GET | `/runs/{run_id}/summary` | Aggregated metrics |
| GET | `/runs/{run_id}/equity` | Equity & drawdown series |
| GET | `/runs/{run_id}/daily` | Daily performance table |
| GET | `/runs/{run_id}/features` | Feature importance |
| GET | `/runs/{run_id}/days/{date}` | Day detail (LS positions) |

### Compare
| Method | Endpoint | Purpose |
|------|---------|--------|
| GET | `/compare` | Multi-run comparison |

---

## 1) GET /runs

### Purpose
Populate the **Runs List screen** with sortable metrics.

### Query Parameters
| Name | Type | Description |
|----|----|------------|
| preset | str | `train` / `val` / `test` |
| from | date | Custom start date |
| to | date | Custom end date |
| q | str | Free-text search |
| model | str | Filter by model type |
| tag | str | Filter by tag |
| sort | str | `total_return`, `sharpe`, `maxdd`, `wr_day`, `wr_pos` |
| order | str | `asc` / `desc` |
| dd_lte | float | MaxDD threshold |
| sr_gte | float | Sharpe threshold |

### Response (Example)
```json
{
  "runs": [
    {
      "run_id": "uuid",
      "run_name": "jpxls-ranker-prime-test",
      "model_type": "Ranker",
      "period": {"from": "2026-01-01", "to": "2026-12-31"},
      "total_return": 0.42,
      "sharpe": 1.35,
      "max_drawdown": -0.18,
      "wr_day": 0.54,
      "wr_pos": 0.57,
      "turnover": 1.12,
      "updated_at": "2026-01-07T14:00:00Z"
    }
  ]
}
```

---

## 2) GET /runs/{run_id}

### Purpose
Return metadata required for **Run Detail header & sidebar**.

### Response
```json
{
  "run_id": "uuid",
  "run_name": "jpxls-ranker-prime-test",
  "model_type": "Ranker",
  "created_at": "2026-01-07T14:00:00Z",
  "commit_hash": "a1b2c3d",
  "data_version": "jquants_2026-01-05",
  "period_preset": "test",
  "config": {...},
  "tags": ["per-heavy","sector-aug"]
}
```

---

## 3) GET /runs/{run_id}/summary

### Purpose
Summary metrics for a run over a given range.

### Query Parameters
- `preset` OR `from` + `to`

### Response
```json
{
  "total_return": 0.42,
  "sharpe": 1.35,
  "max_drawdown": -0.18,
  "wr_day": 0.54,
  "wr_pos": 0.57,
  "turnover": 1.12,
  "avg_long_exposure": 0.98,
  "avg_short_exposure": -0.97
}
```

---

## 4) GET /runs/{run_id}/equity

### Purpose
Equity curve & drawdown chart.

### Query Parameters
- `from`, `to`

### Response
```json
{
  "series": [
    {
      "date": "2026-01-04",
      "daily_return": 0.002,
      "cum_return": 0.012,
      "drawdown": -0.004
    }
  ]
}
```

---

## 5) GET /runs/{run_id}/daily

### Purpose
Daily performance table in **Run Detail screen**.

### Query Parameters
- `from`, `to`, `limit`, `offset`

### Response
```json
{
  "rows": [
    {
      "date": "2026-01-04",
      "daily_pnl": 0.0021,
      "daily_return": 0.0021,
      "cum_return": 0.012,
      "drawdown": -0.004,
      "wr_day": true,
      "wr_pos_today": 0.56,
      "long_pnl": 0.0014,
      "short_pnl": 0.0007
    }
  ]
}
```

---

## 6) GET /runs/{run_id}/features

### Purpose
Feature importance panel.

### Query Parameters
- `top`, `q`, `group`

### Response
```json
{
  "features": [
    {
      "rank": 1,
      "feature_name": "PER",
      "importance": 0.183,
      "group": "financial"
    }
  ]
}
```

---

## 7) GET /runs/{run_id}/days/{date}

### Purpose
**Day Detail screen** (LS positions & contributors).

### Response
```json
{
  "summary": {
    "date": "2026-01-04",
    "day_pnl": 0.0021,
    "long_pnl": 0.0014,
    "short_pnl": 0.0007,
    "wr_pos_today": 0.56,
    "gross_exposure": 1.95,
    "net_exposure": 0.01
  },
  "positions": [
    {
      "code": "7203",
      "name": "TOYOTA",
      "sector": "Automobiles",
      "side": "LONG",
      "weight": 0.012,
      "asset_return": 0.008,
      "contribution_pnl": 0.000096,
      "result": "+"
    }
  ]
}
```

---

## 8) GET /compare

### Purpose
Compare multiple runs.

### Query Parameters
- `run_ids` (comma-separated)
- `from`, `to`

### Response
```json
{
  "runs": [
    {
      "run_id": "uuid",
      "total_return": 0.42,
      "sharpe": 1.35,
      "max_drawdown": -0.18
    }
  ],
  "equity_series": {
    "uuid": [{ "date": "2026-01-04", "cum_return": 0.012 }]
  }
}
```

---

## Error Handling
- `404`: run_id or date not found
- `400`: invalid date range
- `422`: invalid query parameters

All errors return:
```json
{ "error": "message" }
```

---

## Authentication (Optional, Future)
- MVP: no auth or simple token
- Later: JWT / OAuth if shared across teams

---

## Why FastAPI Is Recommended
FastAPI is not strictly mandatory, but **highly recommended** because it:
- isolates DuckDB SQL from the frontend,
- provides typed contracts & OpenAPI docs,
- supports pagination, filtering, and caching cleanly,
- allows future extensions (auth, write APIs, live trading views).

Without FastAPI, the frontend would embed SQL logic and duplicate metric definitions.

---

## MVP Recommendation
Implement read-only endpoints first:
- `/runs`
- `/runs/{run_id}`
- `/runs/{run_id}/equity`
- `/runs/{run_id}/daily`
- `/runs/{run_id}/days/{date}`

This enables most of the dashboard UX.

---

## Next Steps
1. Implement DuckDB connection layer
2. Create Pydantic response models
3. Add SQL templates per endpoint
4. Connect frontend charts & tables
