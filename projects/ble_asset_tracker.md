# BLE Asset Tracker (6G-Ready Smart Asset Tracker) — Project Context

**Location:** `C:\Users\kittu\OneDrive\Desktop\Desktop\My Projects (Old)\ble-asset-tracker-frontend`
**GitHub:** https://github.com/vajeedashaik/ble-asset-tracker-frontend (public, created 2026-12-15). It continues the team repo https://github.com/Velmathy938/ble-asset-tracker-frontend (last push 2026-12-06).
**Type:** Team hackathon proof of concept for the READY Innovation Hackathon 2026 (IIT Delhi TIH, SRM DEI, AIC SRM and SRM IST, per the repo's handoff doc). Not deployed; runs on local laptops.
**Git history:** 9 commits, 2026-12-06 to 2026-12-17, by three people (see section 12).
**Full title:** "6G-Ready Smart Asset Tracker: AI-Powered Indoor Localization Using BLE and Edge Intelligence"
**Written:** 2026-12-19 from the README, `docs/PROJECT_CONTEXT.md`, `ml/MODEL_CARD.md`, `ml/ML_TEST_REPORT.md`, `FINAL_POC_REPORT.md`, `docs/SIMULATION_LAB.md`, `LIVE_TRACKING_TESTS.md`, git history, and direct reads of `live_estimator.py` and `receiver.py`. **Test counts and model metrics are the repo's recorded numbers; they were not re-run.**

## 1. What this project is

It finds which room a Bluetooth (BLE) asset is in, using signal strength (RSSI) heard by several receivers. GPS and "which building" tracking do not answer that, and precise alternatives such as Ultra-Wideband or Angle of Arrival need special hardware.

It has three separate modes, and they must not be mixed up:

| Mode | Data | What it shows |
|---|---|---|
| **Dataset Replay** | Real, recorded public BLE dataset | A trained ML model predicting room and X/Y |
| **Live Tracking** (default) | Real BLE signals from an Android phone, heard by Windows laptops | Room (two calibrated zones), near/medium/far, visit history. No X/Y. |
| **Simulation Lab** | Synthetic signals generated in the browser | How localization methods behave under noise, walls and receiver failure |

**"6G-ready" describes architectural intent only.** BLE is the radio. No 6G or cellular protocol is implemented or tested.

## 2. Tech stack

- **ML (`ml/`, package `bleloc`):** Python 3.12, scikit-learn, XGBoost, pandas, NumPy, SciPy, joblib, matplotlib
- **Backend (`backend/`):** FastAPI, Uvicorn, Pydantic v2, pandas; in-memory state
- **Dashboard (repo root, `views/`):** Streamlit, Plotly
- **Live tracker UI (`backend/app/live_web/`):** plain HTML/CSS/JavaScript served by FastAPI, jsQR and a local QR generator; no build step
- **Receiver (`receiver/`):** Python, Bleak 3.1.0 (Windows BLE scanning), HTTPX
- **Simulation Lab (`simlab/`):** plain JavaScript engine, SVG floor, canvas charts, Web Worker, wrapped as a Streamlit component
- **Testing:** pytest, unittest, Node's built-in test runner, Playwright

## 3. Repository layout

| Path | Role |
|---|---|
| `app.py`, `views/`, `api_client.py`, `formatting.py`, `config.py` | Streamlit dashboard |
| `backend/app/main.py`, `replay.py`, `model_adapter.py`, `dataset.py`, `alerts.py`, `store.py` | Replay API, model loading, dataset preparation, zone alerts |
| `backend/app/live.py`, `live_session.py`, `live_estimator.py` | Live sessions, device approval, room and proximity rules |
| `backend/app/live_web/` | Track page, radar, floor map, camera checkpoints |
| `receiver/receiver.py` | Console app each Windows laptop runs to listen for the beacon |
| `ml/src/bleloc/` | Dataset loader, features, baselines, training, calibration, robustness, smoothing, model card generator |
| `simlab/frontend/engine.js` | Pure simulation and localization engine (no DOM) |
| `BLE-Setup.html`, `BLE-Presenter.html`, `output/pdf/` | Illustrated setup guide and presenter's handbook |
| `Laptop-B.zip` | Receiver-only package for the second laptop |

## 4. Dataset and ML pipeline

**Dataset:** *Indoor Environment Dataset Based on RSSI Collected with Bluetooth Devices* (Mendeley `3v9mcsvcd2` v1, DOI 10.17632/3v9mcsvcd2.1, CC BY 4.0).
- 15,881 rows, 15 anchors, 11 receiver devices, 14 rooms, 160 reference points, one floor
- 71.6% of RSSI cells are "not detected"
- No timestamps and no room outlines. The coordinate unit is not stated, so it is *treated as* metres.

**Method:**
- **Split by device:** 8 devices for training, 3 never-seen devices for the final test, so the score reflects new hardware.
- **Compared** two classical baselines (nearest anchor, trilateration) with KNN, Random Forest, XGBoost and MLP.
- **Model choice was fixed before testing** and used cross-validation only.
- **Final model:** Random Forest room classifier with sigmoid-calibrated confidence, plus a Random Forest X/Y regressor.

## 5. ML results (3 held-out devices)

| Model | Room accuracy | Macro-F1 | Mean error (m) | P90 error (m) |
|---|---:|---:|---:|---:|
| Nearest anchor (baseline) | 0.770 | 0.745 | 3.99 | 6.89 |
| Trilateration (baseline) | 0.676 | 0.641 | 4.37 | 7.86 |
| KNN | 0.910 | 0.898 | 2.18 | 3.93 |
| XGBoost | 0.930 | 0.923 | 2.11 | 3.81 |
| MLP | 0.924 | 0.914 | 2.13 | 3.76 |
| **Final: calibrated Random Forest** | **0.924** | **0.916** | **2.07** | **3.69** |

- Mean error is about 48% lower than nearest anchor (3.99 to 2.07 m).
- Median error 1.86 m; 54.7% of predictions fall within 2 m and 80.5% within 3 m.
- Calibration reduced expected calibration error from 0.046 to 0.020.
- **Unseen positions** (30 reference points held out): accuracy 0.912, mean error 2.63 m.
- **Robustness (synthetic):** losing one anchor drops accuracy to 0.793; 5 dB of added noise drops it to 0.835.
- A random row split gives 0.939, but repeated fingerprints leak between train and test. **Never quote that number.**

**Cost:** 39.4 MB bundle, median 124 ms per prediction on a laptop. MLP (0.5 MB, about 2 ms) and XGBoost (1.5 MB, about 8 ms) were nearly as accurate, which the selection rule did not weigh.

## 6. Live tracking

**Flow:** an Android phone advertises a UUID through nRF Connect. Each Windows laptop runs `receiver.py`, which scans passively and posts readings to FastAPI. The Track page shows the signal, room, proximity and history.

**Room decision** (`live_estimator.py`):
- Compares the two receivers' five-second median signals, with at least 3 readings each.
- Five 15-second calibration holds: midpoint, near A, near B, then a return visit to each. If the zones do not separate, calibration restarts.
- Entry needs a lead of at least 6 dB held for 2 seconds; staying needs 3 dB. This gap stops flicker between rooms.
- When unsure, it says "uncertain" or "signal only" instead of guessing.
- Readings go stale at 5 s and show **Signal Lost** at 15 s.

**Proximity:** near/medium/far boundaries are learned per phone and receiver from two measured holds that differ by at least 12 dB.

**Access control:** single-use role codes that expire after two minutes, host approval for each device, rotating stream IDs, and 90-minute in-memory sessions.

**Camera fallback:** laptops can confirm a checkpoint by scanning a refreshing QR tag. Video stays on the device.

## 7. Simulation Lab

- Signal model: log-distance path loss, a loss per wall, Gaussian noise and packet loss, with a fixed random seed for repeatable runs.
- Five methods compared on identical observations: strongest anchor, weighted centroid, trilateration (Gauss-Newton), KNN and Random Forest.
- Seven scenarios, including receiver failure, interference and a restricted-zone alert.
- Models train in a Web Worker and are invalidated when receivers or radio settings change.
- **All of its numbers are simulated** and optimistic, because training and test data come from the same formula.

## 8. API surface

- **Replay (contract v1):** `GET /health`, `/api/v1/floor`, `/api/v1/assets`, `/api/v1/assets/{id}/history`, `/api/v1/alerts`; `POST /api/v1/replay/start|stop|reset`
- **Live:** `/live` page and the `/api/v1/live/...` routes
- If the trained model is missing, the API returns 503. It never falls back to mock results silently.

## 9. Testing

| Suite | Recorded result |
|---|---|
| ML | 37 passed (2026-12-10) |
| Backend | 66 passed with the real model (2026-12-10); 73 passed on 2026-12-17 with the trained-bundle and raw-dataset checks skipped |
| Dashboard | 72 passed (2026-12-17) |
| Receiver | 6 passed (2026-12-17) |
| Simulation engine | 26 passed (2026-12-11) |

**Physical check (one laptop):** ten matching Android advertisements in 16 seconds, and eight live readings (−98 to −54 dBm) shown in the browser.

**Not done:** the physical two-laptop room walk, the shared HTTPS setup, real phones as viewers, and any live positioning accuracy measurement. All are marked BLOCKED or NOT RUN in `LIVE_TRACKING_TESTS.md`.

## 10. How to run

```powershell
# Live tracker (from the repo root)
py -3.12 -m venv backend\.venv
.\backend\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
.\backend\.venv\Scripts\python.exe -m uvicorn app.main:app --app-dir .\backend --host 127.0.0.1 --port 8001 --workers 1
# then open http://127.0.0.1:8001/live

# Receiver, on each laptop
.\receiver\bootstrap.ps1
.\receiver\.venv\Scripts\python.exe receiver\receiver.py --station lab-a

# Replay + Streamlit dashboard (backend :8000, dashboard :8501)
powershell -ExecutionPolicy Bypass -File .\run_all.ps1
```

The trained model (39 MB) is not in the repo. Rebuild it with `python -m bleloc.train`; see `ml/README.md`. Training takes about 27 minutes and needs a manual dataset download.

## 11. Problems found and fixed (interview material)

1. **Different answers for the same input.** Random Forest's parallel averaging gave 8 slightly different outputs over 40 identical calls. Forcing one thread made it repeatable and cut latency from 239 to 124 ms.
2. **Empty samples in training.** Six rows with no visible receiver were being used for training and testing, although the predictor rejects such input. They were removed and the model was retrained.
3. **Receivers that report at different times.** Two laptops often report 1–2 seconds apart, so calibration groups readings into shared three-second intervals, and the live window stretches from five to seven seconds for both sides when readings are sparse.
4. **Honest model selection.** XGBoost scored slightly higher on test accuracy, but the model was not swapped after seeing test results.

## 12. Who built what (from git history)

| Author | Commits | Work |
|---|---:|---|
| Velmathy M | 2 | Original Streamlit frontend, fixtures, tests, demo video |
| lynnbasha | 1 | FastAPI replay backend, dataset tooling, backend tests |
| vajeeda / vajeedashaik | 6 | Frontend-backend integration, the whole `ml/` package, Simulation Lab, live BLE tracking, receiver, radar, floor map, setup guides |

The handoff doc gives the AI/ML and final integration role to the "Team lead", which matches these commits. Four of the six commits carry a Claude co-author line.

## 13. Known limitations

- One building, one floor, one data collection campaign. No claim for other buildings.
- The trained model applies to the public dataset only. It is **not** used for live tracking.
- Live tracking tells two zones apart; it does not give coordinates.
- No ESP32, Raspberry Pi or other edge hardware was tested.
- State is in memory: a restart clears sessions and history.

## 14. Resume wording that is safe

- "Trained a BLE indoor-localization model on a public dataset (15,881 samples, 14 rooms): 92.4% room accuracy and 2.07 m mean error on 3 unseen devices, 48% lower error than a nearest-receiver baseline."
- "Built a live BLE tracker (FastAPI, Python, Bleak) that turns signal readings from Windows laptops into room and proximity updates, and reports 'uncertain' instead of guessing."

Do **not** claim: 6G implementation, live positioning accuracy, production or edge deployment, or sole authorship.

## 15. Open items

- First-round evaluation was due 2026-12-17: result not recorded. Final pitch is listed as 2027-02-05.
- My contribution and team role: [FILL: confirm section 12]
