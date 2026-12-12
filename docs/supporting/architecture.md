# System & Pipeline Architecture (`src/fogtrust/`)

## 1. End-to-End Data & Evaluation Pipeline

1. **Ingestion & Schema Validation (`src/fogtrust/data/`)**
   - `loader.py` & `schema.py` verify all `31` expected columns of `sensor_data.csv` (`timestamp`, 24 IMU axes across `ankleL`, `ankleR`, `back`, `wrist`, `activity`, `fog`, `fog_severity`, `subjectID`, `sessionID`, `taskID`) and the `10` verified columns of `clinical_data.csv` (using actual headers `fes-i`, `pdq8`).
   - `audit.py` computes SHA-256 checksums, auto-detects timestamp units (`seconds` in FoG-STAR, scaled `×1000` to ms), measures contiguous `NaN` gap run distributions, and computes cross-node Phi failure correlation matrices (`results/data_audit.json`, [../data_audit_report.md](../data_audit_report.md)).

2. **Quality & Preprocessing (`src/fogtrust/quality/`, `src/fogtrust/preprocessing/`)**
   - `imputation.py` implements `bounded_short_gap_interpolate`, linearly filling **only** strictly interior `NaN` runs `<= short_gap_limit_ms` within each `(subjectID, sessionID, taskID)` trial and outputting a boolean `interpolated_mask_df`. Longer outages remain `NaN` so unrecorded motion is never interpolated blindly.
   - `windowing.py` generates non-crossing sliding windows (`2.0 s` / `0.5 s` stride) strictly within contiguous trials and splits at any timestamp jump. Metadata columns are isolated in `WindowDataset.metadata`.
   - `quality_score.py` & `availability.py` compute an auditable `0–100` `sensor_quality_score`, `usable_channel_count`, `available_imu_count`, and categorical states (`GOOD`, `DEGRADED`, `INSUFFICIENT`).

3. **Interpretable Feature Extraction (`src/fogtrust/features/extract.py`)**
   - Computes 11 per-channel time-domain statistics (`mean`, `std`, `min`, `max`, `range`, `rms`, `energy`, `median`, `iqr`, `madiff`, `zcr`), tri-axial vector magnitude summaries, and Freeze Index (`3–8 Hz / 0.5–3 Hz` power ratio, returning `NaN` whenever `<75%` of samples are valid) alongside explicit `missing_frac`, `interp_frac`, and `is_unavailable` flags.
   - Unavailable channels emit `NaN` so `SimpleImputer(strategy="median")` inside each LOSO training fold fits exclusively on training participants.
   - `FORBIDDEN_METADATA_COLUMNS` assertions block IDs, timestamps, or labels from entering `X`.

4. **Leakage-Free LOSO Training & Grouped Calibration (`src/fogtrust/models/`)**
   - `train.py` runs outer `LeaveOneGroupOut` grouped by `subjectID`. Within each outer training fold, `StratifiedGroupKFold` collects inner out-of-fold probabilities to fit a Platt sigmoid calibrator (`LogisticRegression` on logit scores) and tune `decision_threshold`, `confidence_margin`, and `quality_abstention_threshold`.
   - `predict.py` profiles serialized `.joblib` size, single-window NumPy/DataFrame latency (`n_jobs=1`, `time.perf_counter()`, warm-up + 200 repeats), feature extraction time, and peak RSS.

5. **Strategies, Hierarchical Routing & Stress Testing (`src/fogtrust/robustness/`)**
   - `strategies.py` evaluates Strategy A (Observed-Only), Strategy B (Bounded Interpolation + Mask), and Strategy D (2D Trust Gate: `FOG`, `NO_FOG`, `ABSTAINED — SENSOR DROPOUT`, `ABSTAINED — AMBIGUOUS MOTION`) across the identical `10,599`-window universe.
   - `hierarchical_routing.py` implements Strategy C (`All 4 IMUs` $\rightarrow$ `Ankles+Back` $\rightarrow$ `Dual-Ankle` $\rightarrow$ `ankleR_only` $\rightarrow$ `ankleL_only` $\rightarrow$ `back_only` $\rightarrow$ `wrist_only`), filtering each tier specialist on training windows where its tier sensors pass availability and routing held-out windows dynamically (`C` / `C+D`).
   - `synthetic_dropout.py` implements donor-isolated empirical dropout mask replay (Method A) and two-state Markov burst simulation with optional `ankleL–back` coupling (Method B), strictly applied inside held-out test folds.

6. **Three-State Event Engine & Risk–Coverage (`src/fogtrust/evaluation/`)**
   - `event_metrics.py` maps window predictions to `NO_FOG` / `FOG` / `UNCERTAIN_GAP`, bridging bounded `UNCERTAIN_GAP` intervals without double-counting episodes, computing strictly positive causal delays (`window_end_ms - gt_start_ms > 0 ms`), and separating ground-truth misses into `MISSED_MODEL_ERROR` vs. `UNCERTAIN_SENSOR_LOSS` across `Shuffling`, `Trembling`, and `Akinesia`.
   - `coverage_risk.py` computes strategy-specific Risk–Coverage curves (`AURC`), 95% participant bootstrap CIs, and paired Wilcoxon comparisons.

---

## 2. Key Reliability Engineering & Anti-Leakage Design Choices

| Design Choice | Module Location | Rationale & Verified Outcome |
|---|---|---|
| **Seconds-to-ms auto-scaling** | `gap_detection.py` L79–90, `configs/default.yaml` L18 | Actual `sensor_data.csv` records seconds (`1/60 s`) rather than ms (`README.txt`). |
| **Zero-FoG LOSO fold retention** | `classification.py` L83–111 | Keeps `6` zero-FoG folds for Specificity and `FA/hr` (`n=22`) while marking recall/F1 `N/A` (`n=16` FoG-positive). |
| **Full-axis + dual-modality check** | `availability.py`, `audit.py` L228–236 | Prevents partial-axis (`ankleR`, `back`, `wrist`) or acc-only/gyro-only failures from passing as healthy sensors. |
| **Partial Freeze Index NaN guard** | `extract.py` | Emits `NaN` rather than fake `0.0` spectral power whenever `<75%` of window samples are valid (`test_features.py`). |
| **Decoupled structural & quality gate** | `strategies.py`, `fold_thresholds.csv` | Keeps `minimum_usable_channels=6` distinct from fold-tuned `quality_abstention_threshold` (`45.0–75.0`). |
| **Strategy-specific AURC ranking** | `coverage_risk.py`, `cross_validation.py` L476–486 | Ranks `quality_only` (`A`), `confidence_only` (`B`), and `trust_2d` (`D`/`C+D`) over the unmasked `10,599`-window universe (`A=0.2008`, `B=0.0852`, `D=0.0903`). |
| **Held-out corruption & `fold_models_cache`** | `cross_validation.py`, `test_no_subject_leakage.py` | Isolates Markov/Empirical stress strictly inside `test_idx` (`0.0` threshold delta vs. clean RF across all 22 folds). *(Note: `cross_validation.py` L380–382 has a known metadata bug logging `test_only_mean_post_corruption_missing_pct = 0.0`; valid telemetry reads `window_predictions.csv` directly.)* |
| **Tier-filtered hierarchical routing** | `hierarchical_routing.py` | Trains tier specialists strictly on `tier_avail_masks[tier.name][train_idx]` and ranks `ankleR_only` ahead of `ankleL_only`. |
| **Unified config & profiling** | `configs/default.yaml`, `predict.py` | Shares `n_estimators=150, max_depth=14, min_samples_leaf=2, inner_cv_splits=5` (HistGB `60/5/15/64`) and logs NumPy + E2E CPU latency + 64-bit Windows peak RSS. |
