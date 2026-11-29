<p align="center">
  <img src="logo.png" alt="SAARTHI" width="140">
</p>

# SAARTHI — Hyperlocal Monsoon Intelligence Platform

**Smart India Hackathon (SIH) prototype · "Hyperlocal Monsoon Onset & Break Prediction System"**

A hyperlocal monsoon behavior prediction system at block scale for **Sangrur district, Punjab, India**, producing a **probabilistic 7-day rainfall outlook** for the **6 legacy Bhuvan blocks** — **Dhuri, Lehra, Malerkotla, Moonak, Sangrur, Sunam** — plus block-level agricultural intelligence.

The core is a validated, leakage-free Python ML pipeline (CHIRPS-GEFS numerical forecast + local observations → block-scale outlook), served by a **Spring Boot** backend with a **vanilla HTML/JS + Leaflet** frontend. Every number shown is real; nothing is synthetic, and nothing that cannot be sourced is invented.

---

## Table of contents

- [What it produces](#what-it-produces)
- [Geographic scope](#geographic-scope)
- [Method & honest results](#method--honest-results)
- [Data leakage rules (non-negotiable)](#data-leakage-rules-non-negotiable)
- [Data sources & provenance](#data-sources--provenance)
- [Architecture](#architecture)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Forecast refresh procedure](#forecast-refresh-procedure)
- [REST API](#rest-api)
- [Environment & secrets](#environment--secrets)
- [Honesty contract](#honesty-contract)
- [Known limitations & unresolved issues](#known-limitations--unresolved-issues)
- [Documentation](#documentation)
- [License](#license)

---

## What it produces

For every forecast issue date `D` and block `B`, one output row:

```
Block: Sangrur — 2019-09-04
Expected 7-day rainfall: X mm            (observed-scale CHIRPS target, predicted)
LOW:    P1 %                             (7-day total < 10.94 mm)
NORMAL: P2 %                             (10.94 mm ≤ total ≤ 34.66 mm)
HIGH:   P3 %                             (7-day total > 34.66 mm)
P(Low) + P(Normal) + P(High) = 1
```

plus a **6-polygon block map** (Leaflet, EPSG:4326) and, on the app, **agricultural advisories** (prototype decision support, clearly labelled; no dosages, yield, or disease claims).

- **Target:** `target_7d_rainfall_mm = sum of observed CHIRPS rainfall D+1 .. D+7`, per block. Rainfall on `D` itself is **not** included; rainfall after `D+7` is **not** included.
- **Category thresholds** come from **historical Sangrur climatology (train-only percentiles p33/p66)**, not invented meteorological thresholds: `LOW < 10.94 mm`, `HIGH > 34.66 mm`, `NORMAL` in between.
- **Probabilities** come from **residual-ECDF calibration on training data only** (`P(LOW)=F(T33−p̂)`, `P(HIGH)=1−F(T66−p̂)`, `F` = ECDF of training residuals; `NORMAL = 1 − P(LOW) − P(HIGH)`); `models/probability_calibration.npz`.
- **Horizon:** primary 7 days; the operational live layer serves up to 16 days (Open-Meteo / ECMWF IFS) clearly separated from the validated 7-day package. A **wet day = ≥ 1.0 mm** is a labelled prototype heuristic.
- **Granularity:** block level. **No village-level prediction** is promised. Monsoon onset / break / revival timing is part of the original SIH vision; the current prototype proves the 7-day probabilistic core.

## Geographic scope

- **District:** Sangrur, Punjab, India. **Exactly 6 legacy Bhuvan/ISRO blocks.** Not the current 8-block structure; not silently replaceable.
- **Authoritative boundaries:** `data/raw/boundaries/sangrur_blocks_bhuvan.gpkg`, layer `sangrur_blocks` — 6 irregular `MultiPolygon`, CRS `OGC:CRS84`, block column `b_name`, `total_bounds [75.5564575, 29.7271805, 76.2043993, 30.6891803]`. Block name variant `Lehragaga` normalizes to `Lehra`. Source: Bhuvan blocks parquet (`bhuvan_blocks.parquet`, 6393 national blocks) filtered `s_name == "Punjab" AND d_name == "Sangrur"`.
- **`data/raw/boundaries/sangrur_blocks.shp` / `.geojson` is a synthetic rectangular-grid test artifact** kept for historical testing — **must NOT be used** in the real pipeline.

## Method & honest results

Models are compared objectively on a **chronological** split — never random. The selected method is honestly reported: **post-processing does not beat the raw numerical forecast here.**

### Model comparison (Notebook 04, executed top-to-bottom, 0 errors)

Dataset: `final_ml_dataset`, **6588 rows / 1098 JJAS dates, 31 features**, no imputation, seed 42. Chronological split: **train JJAS 2016–2019 (2928) · validation JJAS 2021–2022 (1464) · test JJAS 2023–2025 (2196)**. Winner selected on **validation MAE**; test reported once, unseen.

| Model | Val MAE | Test MAE (mm) | Test R² | Test bias |
|---|---:|---:|---:|---:|
| **Raw CHIRPS-GEFS (`raw_gefs`)** | **19.031** | **19.539** | 0.377 | −4.09 |
| Random Forest | 22.216 | 20.176 | 0.382 | −3.36 |
| XGBoost | 21.636 | 21.082 | 0.356 | −2.60 |
| LightGBM | 23.089 | 21.344 | 0.334 | −1.66 |
| Climatology | 24.493 | 24.640 | 0.097 | −3.38 |
| Persistence | 26.915 | 30.536 | −0.399 | +0.13 |

**Winner: Raw CHIRPS-GEFS.** ML (RF/XGBoost/LightGBM) is compared, documented, and **not claimed to add skill**. No model is called a winner without chronological evaluation; **nothing is retrained on test.**

### Probabilistic calibration (Notebook 04, verified on test)

LOW<10.939 / HIGH>34.662 mm · train-only thresholds + residual-ECDF · test accuracy **0.685** · macro F1 **0.644** · log loss 2.078 · Brier 1.087. Artifacts: `models/best_model.joblib` + `models/inference_config.json` + `models/probability_calibration.npz`, reload-verified. See `data/processed/model_results/` (model_comparison, test_predictions, category_metrics, feature_importance, category_thresholds.json, model_metadata.json) and `docs/ML_MODEL_EVALUATION.md`.

### Features (all available at `D`, never after)

One shared model across all 6 blocks. Feature groups: CHIRPS-GEFS `gefs_d1..d7` (7 daily leads from files `D+1..D+7` in issue folder `D`; **lead 0 forbidden**; no invented ensemble features); observed CHIRPS `rain_1d/3d/7d/14d/30d` ending at `D` + `rain_lag_1..7` (`D … D−6`); seasonal `sin/cos(day_of_year)`; static block centroid `lat/lon`; static SoilGrids `soil_clay/soil_sand/soil_silt/soil_soc/soil_ph`; ENSO `enso_value` (monthly Niño-3.4 anomaly, **previous-month as-of** rule). Missing is `NaN`/`null`, **never zero**; aggregates require every contributing day.

### Climate context (explanatory only, never claimed as skill)

A deliberate shadow/context layer: **ENSO** (ERSSTv5 Niño-3.4, as-of previous month), **MJO** (CNN-LSTM on RMM1/RMM2, Notebook 08 — beats persistence honestly; MJO gate tested, **stays explanatory-only**; weeks 3–4 ship climatology + observed context, never deterministic mm), **IOD** (LightGBM on monthly HadISST1.1 DMI, Notebook 07 — **does NOT beat persistence**, honestly labelled experimental; `stale` shown), block **climatology** (DOY normals, wet-day probability, terciles from CHIRPS ≤ D). Rule: **USE CLIMATE CONTEXT ONLY** — no validated experiment showed climate signals improving rainfall, so none is claimed. The rainfall winner is untouched.

### Live operational layer

Separate from the frozen validated package: `GET /api/weather/*` serves an operational NWP feed (**Open-Meteo delivery + ECMWF IFS** `models=ecmwf_ifs`, 16 `Asia/Kolkata` days, keyless, cached, `stale`-flagged, null-honest) aggregated to the 6 blocks — "Live Operational Outlook". Shadow-validation layers capture immutable JSONL records to score live skill later (`src/shadow`, `src/w3w4`, `docs/project_context/13–18`). Sector-level rule-based intelligence (`/intelligence`), **CropAtlas** crop suitability (`/cropatlas`, rule-based score explicitly **not** a probability or yield forecast; no invented crop requirements; global regions ship empty), **SAARTHI Agri-Advisor** chatbot (`POST /api/chat`, Gemini with deterministic offline fallback, honesty contract), farmer analysis (9 deterministic sections, PAU/ICAR-cited crop reference), **voice** (Bhashini fail-soft + browser fallback, EN/HI), optional **sign-in** (PBKDF2, disabled by default), and **policy-alerts** are served on top of the same shared services. A market-prices feature was **built, verified, then removed** because no verified reproducible price source exists.

## Data leakage rules (non-negotiable)

Full text: `docs/project_context/05_DATA_LEAKAGE_RULES.md`. At issue date `D`, **only information available on or before `D` may be a feature.**

**Allowed at `D`:** CHIRPS observations through `D`; CHIRPS-GEFS **issued on `D`** (`D+1..D+7` daily files for `gefs_d1..d7`, never lead-0, never future runs); ENSO available at `D` (previous-month as-of); static soil; static block `lat/lon`; calendar of `D`.

**Forbidden as input (leakage):** CHIRPS `D+1 … D+7`; any `actual_D1..D7`; centered windows; future ENSO; future GEFS runs; `target_7d_rainfall_mm` as a feature; `target` in `X`. Actual `D+1..D+7` exists **only as the label**.

**Target construction:** require all 7 days `D+1..D+7` valid for that block; `target_valid=False` otherwise — **never fill missing target with zero or interpolate.**

**Splits:** chronological only; no shuffling; no random `train_test_split`; train dates `<` validation dates `<` test dates; **2020 excluded** (CHIRPS-GEFS gap); **no retraining on test**; no silently dropped dates (failures are logged); `forecast_date + block + lead_day` unique; reproducible (`seed 42`, no duplicates on rerun).

## Data sources & provenance

**ML core (5 datasets).**

| Dataset | Role | Source / local path | Coverage & notes |
|---|---|---|---|
| **CHIRPS v3** observed rainfall | Target + recent-rainfall features (inputs `≤ D` only) | CHC UCSB `https://data.chc.ucsb.edu/products/CHIRPS/v3.0/`; local `data/raw/rainfall/Sangrur_Block_Daily_Rainfall_2010_2025.csv` | Daily per-block `rainfall_mm`, **2010-01-01 → 2025-12-31**, 5844 dates × 6 = 35,064 rows, no missing dates/values, 0 negatives. **2010 start ⇒ 2001–2009 has no observed target** (not fabricated); `CANDIDATE_DATES 8758 → VALID_DATES 5472`. **Target only as `D+1..D+7`.** |
| **CHIRPS-GEFS v3 daily** | Most important predictor | CHC archive `https://data.chc.ucsb.edu/products/CHIRPS-GEFS/v3/daily/global/YYYY/MM/DD/c3g_YYYY.MM.DD.tif`; local `data/raw/forecast/c3g_*.tif` | Global 7200×2400, 0.05°, float32, `EPSG:4326`, ~65 MB, **1 band = daily total for that date** (not a 7-stack; no lead metadata; sentinel `-9999`, masked, not zero). **7 daily files per `D` for `gefs_d1..d7`.** Archive 2001–2019 + 2021–2025 (**2020 gap**). Input only. Block means via polygon **zonal statistics** (`rasterio.mask` + `src/data/chirps_gefs.py`), not centroid sampling. Atomic `stream → .tmp → rename`, retries, `skip_existing`, `/vsicurl` streaming, cached availability. |
| **ENSO** | Climate-scale feature (as-of previous month) | NOAA CPC ERSSTv5; local `data/raw/climate/ersst5.nino.mth.91-20.ascii` | Monthly Niño-3.4 anomaly; not future. Context-only otherwise. |
| **SoilGrids v2** (0–5 cm) | Static per-block context | ISRIC `https://files.isric.org/soilgrids/`; local `data/raw/soil/` | clay, sand, silt, SOC, pH; block-averaged via polygon mask; static; closure 968–979; pH 7.66–7.87. Not an atmospheric predictor. |
| **Bhuvan 6-block boundaries** | Spatial aggregation + maps + centroids | `data/raw/boundaries/sangrur_blocks_bhuvan.gpkg` (layer `sangrur_blocks`); source `bhuvan_blocks.parquet` | 6 `MultiPolygon`, `OGC:CRS84`. Synthetic `sangrur_blocks.shp` fallback **not used**. |

**Operational / app-level.** Open-Meteo delivery + **ECMWF IFS** (keyless, live); live **SoilGrids** point queries (fail-soft, bundled block means as fallback); SoilGrids/climatology resources; cited **agronomy crop reference** (PAU Package of Practices + ICAR-IARI, `cropatlas` `crop-requirements.json` derived unchanged, no invented values; unstated dimensions declared `not_available_dimensions`); **Gemini** (optional `GOOGLE_API_KEY`) with deterministic offline advisory corpus; **Bhashini** voice (optional); policy-alert sources (`docs/policy-alerts/official-sources.md`).

**Context-only models (not skill claims).** MJO `models/mjo_cnn_lstm.keras` (RMM1/RMM2, train-only scaler, gap-safe); IOD `models/iod_best_model.joblib` (honest: does not beat persistence); ENSO indicator. MJO provenance **not verified**; IOD HadISST1.1/PSL-NOAA verified; staleness always shown; fail-soft `unavailable`.

**Raw data is never overwritten** (`data/raw/…` read-only in practice); re-derivation from raw is always possible; nothing is backfilled silently.

## Architecture

```
DATA SOURCES (CHIRPS v3 · CHIRPS-GEFS v3 daily · ENSO · SoilGrids · Bhuvan 6-block GPKG · Open-Meteo/ECMWF IFS)
        │
        ▼  Python pipeline (notebooks/ + src/, resumable, no-leakage, chronological)
ACQUISITION (NB01) → HISTORICAL DATASET (NB02) → FEATURE ENGINEERING (NB03 + NB03b gate) →
  MODEL TRAINING & HONEST COMPARISON (NB04) → LIVE INFERENCE (NB05, raw_gefs + residual-ECDF) →
  APPLICATION PACKAGE (NB06, validated contract)
        │
        ▼
data/processed/application/ (+ packaged copy in website/Saarthi/src/main/resources/forecast/)
   latest_forecast.json · blocks.json · sangrur_blocks.geojson · metadata.json · api/*.json
        │
        ▼
SPRING BOOT 3.3 backend (com.saarthi, Java 17; H2 local / PostgreSQL; fail-loud on bad package)
   core forecast API · live weather · climate context · climatology · shadow/w3w4 · risk/intelligence ·
   CropAtlas · farmer analysis · chat · voice · policy-alerts · auth
        │
        ▼
VANILLA JS + Leaflet frontend (static; fetch-first; zero console errors; no React/Streamlit)
```

See `docs/project_context/02_SYSTEM_ARCHITECTURE.md` and `docs/api/api-contract.md`. The Python forecasting science is **frozen**; NB06 only repackages it; **no new science on the app side.**

## Repository structure

```
saarthi-2/                                   # repo root (a.k.a. hyperlocal-monsoon)
├── AGENTS.md                                # entry point for AI/engineering sessions
├── README.md                                # this file
├── logo.png
├── requirements.txt                         # Python 3.11 ML deps (rasterio, geopandas, pandas, numpy, sklearn, xgboost, lightgbm…)
├── requirements-phase1b.txt                 # optional Phase-1B GEFS-vs-IFS ENS comparison extras
├── .env.example                             # secret template (copy to .env; NEVER commit real keys)
├── data/
│   ├── raw/                                 # NEVER overwritten: rainfall/, forecast/, boundaries/, climate/, soil/, mjo/, iod/…
│   └── processed/                           # validated outputs: final_ml_dataset.*, model_results/, application/, shadow/, …
├── notebooks/
│   ├── 01_chirps_gefs_acquisition.ipynb     # COMPLETE (30 cells, PASS)
│   ├── 02_build_forecasting_dataset.ipynb   # COMPLETE (42 cells; no-leakage D→D+1..D+7 join)
│   ├── 03_feature_engineering.ipynb         # COMPLETE (final_ml_dataset 6588×31 + metadata; reload-validated)
│   ├── 03b_pipeline_validation.ipynb        # independent gate → READY FOR NOTEBOOK 4
│   ├── 04_model_training_evaluation.ipynb   # COMPLETE — honest winner Raw GEFS; categories + calibration
│   ├── 05_live_inference_pipeline.ipynb     # COMPLETE — live 7-day outlook artifact
│   ├── 06_application_integration_validation.ipynb  # COMPLETE — app package + API contract, gate 25/25
│   ├── 07_IOD_LightGBM.ipynb                # experimental context; persistence wins honestly
│   ├── 08_MJO_CNN_LSTM.ipynb                # MJO context; beats persistence; explanatory only
│   ├── 09_phase3_climate_outlook_validation.ipynb   # climatology + MJO gate (ship display, no deterministic mm)
│   └── IOD_nb.ipynb                         # unmodified method reference
├── src/
│   ├── data/                                # chirps_gefs.py, boundary download, GEFS lead builders (vsicurl), dataset rebuild
│   ├── climatology/ · evaluation/ · risk/ · shadow/ · w3w4/ · utils/
├── models/                                  # best_model.joblib, inference_config.json, probability_calibration.npz, mjo/iod artifacts
├── website/Saarthi/                         # Spring Boot 3.3 app (com.saarthi) + vanilla JS/Leaflet static UI; Maven; port 5000
├── docs/
│   ├── project_context/                     # 00_MASTER_CONTEXT → 10_OPENCODE_INSTRUCTIONS (+11–18); read 00 first
│   ├── api/                                 # api-contract.md, forecast-schema.json, blocks-schema.json
│   ├── policy-alerts/ · ML_MODEL_EVALUATION.md · P0_REPOSITORY_IDENTITY.md
├── scripts/                                 # build_india_blocks.py, extract_block_boundaries.py
├── reports/ · images/ · verify_audit.py
├── SAARTHI-VOICE/                           # voice agent package (Bhashini); fail-soft
├── SAARTHI-POLICIES/                        # policy-alerts snapshot
└── saarthi-db/Saarthi-final-main/           # repository snapshot (not a second source of truth)
```

## Getting started

### A. Run the full app (recommended)

Prerequisites: **JDK 17+** (JDK 21 used), **Apache Maven 3.x**. No Python needed to run the packaged app; no secrets required for core rainfall.

```powershell
cd website/Saarthi
mvn clean package -DskipTests     # build
java -jar target/saarthi-backend-1.0.0.jar
# or on Windows: run-website.bat
mvn test                          # backend test suite
```

Open **http://127.0.0.1:5000**. Port via `PORT`. Local DB is in-memory **H2**; PostgreSQL can be configured in `application.properties`. The app **fails loudly at startup** if the forecast package is missing or does not contain exactly 6 blocks. Point at a refreshed package without rebuilding via `-Dsaarthi.forecast.path=…` / `-Dsaarthi.climate.path=…` (+ `POST /api/forecast/reload`, `POST /api/climate-context/reload`). Live weather needs no key. Optional secrets in `.env` (see below).

### B. Run / rebuild the Python pipeline

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
# Jupyter notebook server of your choice, then run notebooks/ IN ORDER:
```

1. `01_chirps_gefs_acquisition.ipynb`
2. `02_build_forecasting_dataset.ipynb`
3. `03_feature_engineering.ipynb` then `03b_pipeline_validation.ipynb` (gate must say READY)
4. `04_model_training_evaluation.ipynb`
5. `05_live_inference_pipeline.ipynb`
6. `06_application_integration_validation.ipynb`

Resumable: `SKIP_EXISTING`, `*.tif.tmp → rename`, preflight cache, processing logs; raw is never re-downloaded or overwritten. Shared raster logic lives in `src/data/chirps_gefs.py`. **Do not run the full `5472`-date bulk interactively** (`346 GB`/`2.4 TB` raw); it is a one-time background job with raw deletion — see `docs/project_context/08_UNRESOLVED_ISSUES.md`.

### Forecast refresh procedure

Regenerate with **NB05 → NB06** (no retraining), copy into the backend (relative paths only, never absolute machine paths), rebuild + restart:

```
data/processed/application/latest_forecast.json      → website/Saarthi/src/main/resources/forecast/
data/processed/application/blocks.json               → website/Saarthi/src/main/resources/forecast/
data/processed/application/sangrur_blocks.geojson    → website/Saarthi/src/main/resources/forecast/
```

…or serve the refreshed package live via `saarthi.forecast.path` + `POST /api/forecast/reload`. No backend code changes needed. **Forecast issue date D = latest complete GEFS bundle (walk-back ≤30 d, fail loudly otherwise); missing is flagged, never fabricated.**

## REST API

Core contract (full detail + schemas: `docs/api/api-contract.md`, `docs/api/forecast-schema.json`, `docs/api/blocks-schema.json`; generated fixtures `data/processed/application/api/`). Unknown block → **404**; no silent default block; absent selection → 400; fail-soft `unavailable`, never zero-fill; honest `stale` flags.

| Endpoint | Description |
|---|---|
| `GET /api/health` | status, issue/valid dates, blocks, horizon, model, freshness |
| `GET /api/forecast/latest` | full canonical 7-day package (`raw_gefs` + probabilities + provenance) |
| `GET /api/forecast/{blockId}` | one block (`bhuvan_b_269..274` or name; 404 otherwise) |
| `GET /api/forecast/summary` | district totals, extremes, category lists |
| `GET /api/forecast/freshness` · `POST /api/forecast/reload` | freshness; rollback-safe reload of refreshed package |
| `GET /api/blocks` · `GET /api/blocks/geojson` | 6 blocks + Bhuvan IDs + centroids; Leaflet-ready polygons |
| `GET /api/advisories/{blockId}` | prototype advisories + category + probabilities |
| `GET /api/weather/forecast/{block}` · `GET /api/weather/*` | live ECMWF IFS 16-day operational outlook, ET0, soil moisture, `stale`, observed-last (separate from forecast) |
| `GET /api/climate-context` · `GET /api/mjo/latest` · `POST /api/climate-context/reload` | ENSO + MJO + IOD + USE-CLIMATE-CONTEXT-ONLY; `available/stale/unavailable` |
| `GET /api/climatology/*` | block DOY normals / wet-day probability / terciles (CHIRPS ≤ D) |
| `GET /api/intelligence/*` | rule-based sector risk: agriculture, logistics, warehouse, energy_groundwater (**not ML**, no claim of predictive skill) |
| `GET /api/cropatlas/*` | rule-based crop compatibility (**not** probability/yield; honest `null` + `no_fallback`; no default block) |
| `POST /api/farmer-analysis` | 9 deterministic sections from live IFS + cited PAU/ICAR reference + soil; 404 unknown block |
| `POST /api/chat` | SAARTHI Agri-Advisor; honesty contract; Gemini or deterministic fallback; strict typing; no secrets in output |
| `/api/voice/*` | Bhashini voice, fail-soft browser fallback |
| `GET /api/panchayats` · `/api/policy-alerts/*` | panchayats; official policy updates |
| `GET /api/market/price` · `GET /api/market/status` | verified official mandi prices (Agmarknet via data.gov.in; `DATA_GOV_IN_API_KEY`); fail-soft `available:false`, **no price ever fabricated**; a market *page* was removed when no verified source existed |
| `/api/signin` · auth | optional, disabled by default; PBKDF2 hashes only |

## Environment & secrets

Copy `.env.example` → `.env` (**never commit `.env`; no real keys in the template**; keys server-side only; never in URLs/logs/responses).

| Variable | Purpose | Unset behavior |
|---|---|---|
| `GOOGLE_API_KEY` | Gemini mode for `POST /api/chat` (lookup: env → `./.env` → `../.env` → `../../.env`, relative only) | deterministic `local_fallback`, still HTTP 200 |
| `BHASHINI_USER_ID` / `BHASHINI_API_KEY` / `BHASHINI_PIPELINE_ID` | `/api/voice` (MeitY ULCA) | fail-soft; browser speech fallback |
| `DATA_GOV_IN_API_KEY` | verified official mandi-price source (if enabled) | honest "no verified market price", never guessed |
| `SAARTHI_AUTH_*` | optional sign-in (PBKDF2-SHA256 hashes via `PasswordHashTool`, never plaintext) | disabled |
| `PORT` | server port | 5000 |
| `saarthi.forecast.path` / `saarthi.climate.path` / `saarthi.chirps.path` / `saarthi.shadow.path` | external package/paths | packaged classpath copies |

Live weather (Open-Meteo + ECMWF IFS) needs **no key**. Never commit secrets; `.env`, `*.key`, credentials are gitignored.

## Honesty contract

- **Truthful & calibrated:** every figure traces to real data; confidence matches evidence; **"I don't know" / `unavailable` / `null` / `stale`** over guessing; no invented rainfall, temperature, soil, ENSO/MJO/IOD, probabilities, crop requirements, prices, yields, schemes, ensemble features, historical targets, or `gefs_d2..d7`.
- **Missing ≠ zero:** missing data is never converted to zero; aggregates require all contributing days; no interpolation of missing targets; no silent backfill; unknown block is 404, not a default.
- **Honest results:** ML does **not** beat raw CHIRPS-GEFS here — recorded plainly; MJO/IOD/ENSO are **context only**, no superiority claimed; rule-based intelligence is **not** ML; nothing retrained on test; test metrics reported once; staleness always shown.
- **No deception:** no hidden actions; no claim of being human; provenance + versioning on every artifact; errors are `{error, message, no_fallback:true, note}`.
- **Scope honesty:** prototype; 7-day block-level; 6 blocks; no village-level/onset-guarantee/yield/market claims; wet ≥1 mm and risk thresholds are labelled heuristics/planning defaults, not calibrated science; high-stakes decisions confirmed locally.
- **Safety:** human oversight; no fabrication to fill gaps; excluded datasets stay excluded in the ML core; secrets never leak.

## Known limitations & unresolved issues

From `docs/project_context/08_UNRESOLVED_ISSUES.md` (surfaced, not guessed):

1. **CHIRPS observation starts 2010-01-01**, while CHIRPS-GEFS starts 2001 → `2001–2009` has no observed `target_7d`; intended training restricted to actual coverage (or acquire earlier CHIRPS in a future background job). **Not fabricated.**
2. **CHIRPS-GEFS 2020 gap** in the archive; excluded.
3. **CHIRPS-GEFS product structure:** `v3/daily` GeoTIFF is **1 band = daily total for that date** (no 7-stack, no lead metadata, no ensemble spread exposed); 7-day horizon assembled from **7 daily files per `D`**; `05_day/10_day/15_day/pentad` are separate products. **No invented `D+1..D+7`.**
4. **Full `5472`-date bulk not materialized** in-repo (preflight cache ready; prototype uses validated subset/frozen artifact; background-job scheduling is a decision).
5. **Prototype scope holds:** 6-block level; no village downscaling; no onset/break/revival guarantee beyond the validated 7-day target; advisories are cautious prototype guidance.
6. **JJAS focus in NB04** (monsoon-season rows); live app additionally uses operational IFS; no claim beyond measured skill.
7. **MJO provenance not verified**; **IOD honestly does not beat persistence**; ENSO/MJO/IOD remain context-only.
8. **Freshness/staleness** is shown, not hidden; offline/failed sources are `unavailable`, never silently zero.

## Documentation

- **`AGENTS.md`** — engineering entry point; **read `docs/project_context/00_MASTER_CONTEXT.md` first** (single source of truth; if anything contradicts, `00` wins).
- Read order (non-negotiable): `00_MASTER_CONTEXT` → `01_PROJECT_GOALS` → `02_SYSTEM_ARCHITECTURE` → `03_DATASETS` → `04_ML_STRATEGY` → `05_DATA_LEAKAGE_RULES` → `06_NOTEBOOK_STATUS` → `07_CURRENT_DECISIONS` → `08_UNRESOLVED_ISSUES` → `09_NEXT_STEPS` → `10_OPENCODE_INSTRUCTIONS` → `11–18`.
- `docs/api/api-contract.md` — REST contract + schemas. `docs/ML_MODEL_EVALUATION.md` — verified metrics. `docs/policy-alerts/` — official policy sources/workflow. `data/processed/application/README.md`, `docs/project_context/…`.

## Contributing (engineering rules in brief)

Do not guess — inspect actual files; preserve completed work; **do not overwrite raw data**; **do not silently change 6-block geography** (no 8-block, no synthetic grid); **do not introduce excluded datasets in the ML core** (IOD/MJO/ERA5-Land/SMAP/DEM/ECMWF S2S/deep learning; climate-context additions are separate and honestly labelled); **do not leak future information** (`D+1..D+7` label only; `≤ D` inputs; chronological splits; no retraining on test); keep `forecast_date` as single source of truth; keep `forecast_date+block(+lead_day)` unique; preserve resumability; record failures, don't silently drop dates; **update `00_MASTER_CONTEXT.md` + `07_CURRENT_DECISIONS.md` when major decisions change**; no comments unless asked; keep secrets out of the repo. Keep changes incremental and reversible.

## License

No license file is currently included in this repository. Data sources retain their own upstream licenses (CHIRPS/CHC, Bhuvan/ISRO, NOAA, ISRIC SoilGrids, Open-Meteo, ECMWF, PAU/ICAR reference material, MeitY Bhashini, Google Gemini terms, etc.); check each source before redistribution.
