# Streamlit Workbench & Artifact Packaging Guide

**Scope & Baseline:** Workbench controls, UI parity specifications, verification scope, and repository packaging layout anchored on the `v1.0.0` scientific baseline (`540e5a4`). No `src/fogtrust/` modules, configs, saved CSVs, or the `19` LOSO runs are altered.

---

## 1. Windows PowerShell Launch Commands

**Entry Point:** `app/streamlit_app.py` (launches the 7-page Streamlit workbench spanning `app/streamlit_app.py` and `app/pages/1_..6_*.py` at `http://localhost:8501`).

### Option A — Activated Virtual Environment (Recommended)

```powershell
Set-Location <path-to-fog-trust-research>
.\.venv\Scripts\Activate.ps1
streamlit run app/streamlit_app.py
```

### Option B — Direct Virtual-Environment Binary

```powershell
Set-Location <path-to-fog-trust-research> ; .\.venv\Scripts\streamlit.exe run app/streamlit_app.py
```

> **Note:** Running `streamlit run app/streamlit_app.py` directly requires an active environment with `requirements.txt` installed and editable `fog-trust` (`pip install -e . --no-deps`).

---

## 2. Verification Layers & Manual Sign-Off Status

| Verification Layer | Method | What It Proves | What It Does **Not** Prove | Status |
|---|---|---|---|---|
| **1. Syntax / Compilation** | `pytest` (`test_streamlit_pages_compile_without_syntax_errors`) | All 7 `.py` files parse and compile cleanly via `py_compile`. | Runtime execution, widget wiring, data loading, Plotly charts, or browser layout. | **PASS** |
| **2. Automated UI Parity & `AppTest`** | `pytest` (`tests/test_ui_imports.py`) | `3_Model_Lab.py` exposes `"hist_gb"` and `configs/default.yaml` parity (`minimum_usable_channels=6`, `calibration_method`, `inner_cv_splits`, `min_consecutive_fog_windows`); `5_Reliability_Results.py` Track 2 renders `tier_quality_score` and fold-tuned `quality_threshold` (`test_real_reliability_results_replay_parity_if_present` returns early if `window_predictions.csv` is absent). | Multi-page browser DOM navigation, visual responsiveness, scroll/overflow layout, or human click-through acceptance. | **PASS** *(non-browser runtime)* |
| **3. Automated Browser Walkthrough** | Headless Chromium walkthrough against `http://localhost:8501` | All 7 pages load with zero Streamlit exceptions; controls switch modalities/simulations/runs/strategies; Track 2 displays `Fold Quality Gate (45)` on RF Subject 1 and `Tier Quality Score` + `Fold Quality Gate (55)` on `stage2_hierarchical_synthetic_markov_500ms`; Report Export HTML preview renders. *(LOSO training buttons intentionally unclicked to preserve the 19 frozen runs.)* | Final human manual sign-off or running an optional ad-hoc UI training job end-to-end. | **PASS** *(automated walkthrough; training buttons unclicked)* |
| **4. Manual Human Acceptance** | Interactive walkthrough by the researcher in browser | Full visual ergonomics, downloaded OS file inspection, and interactive manual verification. | Automated regression coverage across future commits. | **PENDING MANUAL SIGN-OFF** |

---

## 3. UI Configuration Parity Details

1. **`app/pages/3_Model_Lab.py`:**
   - Exposes `"hist_gb"` alongside `["random_forest", "logistic_regression", "dummy"]`.
   - Reads `int(cfg["quality"]["minimum_usable_channels"])` (`6` in `configs/default.yaml`, matching `scripts/run_stage2_experiments.py`).
   - Passes `calibration_method`, `inner_cv_splits`, `n_jobs`, and `min_consecutive_fog_windows` from `cfg` into `ModelConfig` and `EventEvalConfig` to prevent CLI-vs-UI parameter drift.
2. **`app/pages/5_Reliability_Results.py`:**
   - Track 2 of the synchronized 3-track Episode Replay plots `tier_quality_score` for hierarchical strategies (`strategy_c_hierarchical_fallback`, `strategy_cd_fallback_plus_trust_gate`) and displays each subject's fold-tuned threshold (`quality_threshold` / `quality_abstention_threshold`).

---

## 4. Seven-Page Workbench Specification (`PASS / FAIL / PENDING`)

### Page 1 — Overview (`app/streamlit_app.py`)
- **Required Inputs:** `configs/default.yaml`, `results/data_audit.json`, `results/runs/*/metrics_summary.csv`.
- **Expected Outputs:** Research prototype banner; 5 KPIs (`Participants=22`, `Trials=106`, `IMU Positions=4 (24 ch)`, `Annotated FoG Episodes=101`, `FoG Samples=19.55%`); Audit Highlights (`329,027 × 31`, `seconds` @ `60.0 Hz`, `177` macro-outages, `ankleL–back` $\phi=0.480$, severity breakdown `36/35/30`); Recent Saved LOSO Experiments (`19` runs).
- **Status:** Automated Compile & Browser Walkthrough: **PASS** · Manual Human Sign-Off: `[ ] PASS` / `[ ] FAIL` (**PENDING**)

### Page 2 — Dataset Explorer (`app/pages/1_Dataset_Explorer.py`)
- **Required Inputs:** `data/raw/FoG-STAR/sensor_data.csv` (or custom uploaded CSV), `data/raw/FoG-STAR/clinical_data.csv`, `results/data_audit.json`.
- **Expected Outputs:** Cohort KPIs (`Rows=329,027`, `Columns=31`, `Subjects=22`, `FoG Samples=64,327`, `FoG Rate=19.55%`), missingness table, cohort-only clinical table (`22` rows), downloadable audit report.
- **Status:** Automated Compile & Browser Walkthrough: **PASS** *(local mode verified; custom uploader covered by schema tests)* · Manual Human Sign-Off: `[ ] PASS` / `[ ] FAIL` (**PENDING**)

### Page 3 — Sensor Quality (`app/pages/2_Sensor_Quality.py`)
- **Required Inputs:** `data/raw/FoG-STAR/sensor_data.csv`, `results/data_audit.json`.
- **Expected Outputs:** Trial samples & missingness metrics, Plotly tri-axial waveform (`acc`/`gyro`) with unbridged `NaN` gaps and shaded GT FoG intervals, node availability table, gap-duration buckets, Cross-Node $\phi$ Heatmap.
- **Status:** Automated Compile & Browser Walkthrough: **PASS** · Manual Human Sign-Off: `[ ] PASS` / `[ ] FAIL` (**PENDING**)

### Page 4 — Model Lab (`app/pages/3_Model_Lab.py`)
- **Required Inputs:** `configs/default.yaml`, `data/raw/FoG-STAR/sensor_data.csv`.
- **Expected Outputs:** Unified parameter controls (`random_forest`, `hist_gb`, `logistic_regression`, `dummy`, `hierarchical_4_imu_tiers`, `minimum_usable_channels=6`, `inner_cv_splits=5`, `calibration_method="sigmoid"`).
- **Status:** Automated Compile, `AppTest` Parity & Browser Control Walkthrough: **PASS** *(LOSO train button not triggered during walkthrough)* · Manual Human Sign-Off: `[ ] PASS` / `[ ] FAIL` (**PENDING**)

### Page 5 — Missing-Data Lab (`app/pages/4_Missing_Data_Lab.py`)
- **Required Inputs:** `configs/default.yaml`, `data/raw/FoG-STAR/sensor_data.csv`.
- **Expected Outputs:** Synthetic separation warning banner; live Plotly preview contrasting `Method B: Markov Burst` vs. `Method A: Empirical Dropout Replay` (`subjectID != subj_preview`), highlighting bounded `<= 100 ms` interpolations alongside preserved `NaN` outages.
- **Status:** Automated Compile & Browser Preview Walkthrough: **PASS** *(training button not triggered)* · Manual Human Sign-Off: `[ ] PASS` / `[ ] FAIL` (**PENDING**)

### Page 6 — Reliability & Results (`app/pages/5_Reliability_Results.py`)
- **Required Inputs:** `results/runs/<run_id>/{metrics_summary.csv, fold_metrics.csv, fold_thresholds.csv, window_predictions.csv, gt_event_attribution.csv}`, `data/raw/FoG-STAR/sensor_data.csv` (Track 1 raw waveform).
- **Expected Outputs:** Strategy Comparison Table, Risk–Coverage (`AURC`) plot, Covered Confusion Matrix, Severity Outcome bar chart (`DETECTED`, `MISSED_MODEL_ERROR`, `UNCERTAIN_SENSOR_LOSS`), per-subject bars & paired Wilcoxon comparisons, Synchronized 3-Track Episode Replay, plus Tier Usage & Permutation Importance.
- **Status:** Automated Compile, `AppTest` Parity & Browser Walkthrough: **PASS** · Manual Human Sign-Off: `[ ] PASS` / `[ ] FAIL` (**PENDING**)

### Page 7 — Report Export (`app/pages/6_Report_Export.py`)
- **Required Inputs:** `results/runs/<run_id>/*`, `results/data_audit.json`.
- **Expected Outputs:** Download buttons for CSV/JSON/HTML outputs and scrollable embedded `HTML Research Report Preview`.
- **Status:** Automated Compile & Browser Walkthrough: **PASS** *(OS Save-As verification deferred to manual sign-off)* · Manual Human Sign-Off: `[ ] PASS` / `[ ] FAIL` (**PENDING**)

---

## 5. GitHub Packaging & Reproducibility Matrix

### 5.1 Audited Artifact Sizes & Usage

| Artifact Group | Count / Location | Total Size | Consumed By | Distribution Tier |
|---|---|---|---|---|
| **Dataset Audit & Top-Level Summaries** | `5` files in `results/` (`data_audit.json`, `exp_r3_event_activity_clinical_analysis.json`, `exp_r3_fog_threshold_sensitivity.csv`, `permutation_importance_all_4_imus.csv`, `post_audit_all_metrics.csv`) + `v1_release_manifest.json` | **`63.4 KB`** *(+ manifest)* | Page 1, Page 2, Page 3, `scripts/generate_research_summary.py` | Tracked in Git (`140` files total in `results/` including `139` verified lightweight artifacts). |
| **Lightweight Per-Run Summaries & HTML (`runs/*`)** | `134` files across `19` runs (`event_predictions.csv`, `gt_event_attribution.csv`, `run_metadata.json`, `fold_metrics.csv`, `research_report.html`, `metrics_summary.csv`, `fold_thresholds.csv`, `permutation_importance.csv`) | **`3.07 MB`** | Page 1, Page 6 summaries, Page 7 HTML preview & downloads, `scripts/generate_research_summary.py` | Tracked in Git. |
| **Per-Window Predictions (`window_predictions.csv`)** | `19` files (`~9.4 MB` max each) in `results/runs/*/` | **`169.25 MB`** (`98.2%` of `results/runs/`) | **Required** by Page 6 Risk–Coverage (`AURC`), Confusion Matrix, Episode Replay Tracks 2–3, Hierarchical Tier counts, Page 7 CSV download, and `generate_research_summary.py --verify-only`. | Excluded from Git; shipped via GitHub Release `fog-trust-v1.0-results-runs.zip` (`23.18 MB` compressed, `SHA256SUMS.txt`). |
| **Model Checkpoints (`.joblib` / `.pkl`)** | `0` persisted files | **`0 MB`** | Models fit and profile in memory inside LOSO runs (`profile_model_efficiency`). | Ignored (`*.joblib`, `/models/`). |
| **Raw Dataset (`FoG-STAR`)** | `data/raw/FoG-STAR/` (`sensor_data.csv`, `clinical_data.csv`, docs) | **`114.09 MB`** | Pages 2–5, Page 6 Episode Replay Track 1, full experimental reproduction. | Excluded from Git; fetched via `python scripts/download_fog_star.py` (Zenodo `17838806`, CC BY 4.0). |
| **Preliminary Pre-Audit Archive** | `results/archive_pre_audit_v0/` | **`105.66 MB`** | Archived development provenance only. | Excluded from public repository and `v1.0.0` release. |

### 5.2 Fresh-Clone Capabilities

1. **Immediate `git clone` (Tracked Lightweight Results + Visuals):**
   - Renders Page 1 (`Overview`) KPIs and saved-run summary table, renders Page 6 summary/severity charts (gracefully noting when `window_predictions.csv` is absent), renders Page 7 HTML previews and summary CSV downloads, and passes `package_release_artifacts.py --mode verify` + `pytest` (`50` passed; `2` conditional real-file tests return early).
2. **Release Archive Extraction (`fog-trust-v1.0-results-runs.zip`) + Zenodo Raw Download (`python scripts/download_fog_star.py`):**
   - Extracting the release archive restores all `19` `window_predictions.csv` files (`169.25 MB`), unlocking full Page 6 Risk–Coverage, Confusion Matrix, Episode Replay Tracks 2–3, and `scripts/generate_research_summary.py`.
   - Downloading `data/raw/FoG-STAR/` unlocks Pages 2–5, Episode Replay Track 1 waveforms, full CLI reproduction, and `--mode verify --strict-full` checksum validation.
