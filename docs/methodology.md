# FoG-Trust Methodology & Experimental Protocol

> **Protocol Anchor:** All parameter settings match `configs/default.yaml` and the empirical findings in [data_audit_report.md](data_audit_report.md) (`results/data_audit.json`), with claim traceability indexed in [supporting/evidence_traceability.md](supporting/evidence_traceability.md).

---

## 1. Problem Statement & Research Questions

Wearable inertial measurement units (IMUs) support objective monitoring of Freezing of Gait (FoG) in Parkinson's disease outside brief clinical consultations. In realistic multi-node Wireless Body Area Networks (WBANs) operating over Bluetooth Low Energy (BLE), packet contention, limb occlusion, and temporary sensor disconnections produce incomplete data streams. Standard FoG classifiers either require complete inputs—hiding sensor failure behind survivorship bias—or extrapolate across missing intervals without signaling unreliability.

**FoG-Trust** evaluates how naturally occurring and burst-simulated missingness in the public **FoG-STAR** dataset ($n = 22$, 4 IMUs, 60 Hz) affect window- and event-level FoG monitoring across four research questions:

### RQ1 — Empirical Anatomy & Impact of Natural Sensor Loss
> *What is the empirical structure of missingness in FoG-STAR (gap duration distribution, node independence vs. co-failure, and association with FoG state), and how does it degrade participant-independent FoG detection?*

- **Initial Hypothesis (`H1`):** Short BLE gaps (<100 ms) are frequent and largely recoverable via local interpolation, whereas longer or multi-node outages degrade recall if ignored or blindly imputed.
- **Empirical Outcome (`CE-04`, `CE-08`):** Although the FoG-STAR paper `[1]` describes short <100 ms bursts, auditing the released Zenodo v3.0 `sensor_data.csv` shows `0.0% <= 100 ms`—all `177` contiguous `NaN` runs are multi-second macro-outages (`10.52–77.62 s`) with `ankleL–back` co-failure ($\phi = 0.480$). Both natural macro-outages and controlled test-only Markov bursts (`100–1000 ms`) are therefore evaluated separately.

### RQ2 — Comparison of Missing-Data Handling Strategies
> *Under strict Leave-One-Subject-Out (LOSO) evaluation on a fixed 10,599-window test universe, how do observed-only filtering, bounded short-gap interpolation with masks, hierarchical sensor-subset fallback, and quality-gated abstention compare on window PR-AUC/F1 and event sensitivity vs. false alerts per hour?*

- **Initial Hypothesis (`H2`):** Bounded short-gap interpolation with missingness masks outperforms naive dropping on minor corruption, while hierarchical subset routing preserves recall during peripheral sensor disconnections.
- **Empirical Outcome (`CE-19`, `CE-20`):** On natural FoG-STAR data (`15.20%` of windows with raw `NaN`s, `4.46%` mean window-level `raw_missing_fraction`), fixed `4-IMU Strategy D` raises specificity (`0.9202`, $p = 0.0012$) and cuts `FA/hr` (`63.68`, $p = 0.0311$) without benefiting from fallback (`Hier C+D` vs. `D` coverage $p = 0.5446$ NS). Under severe held-out **Empirical Replay** (`32.59%` mean `raw_missing_fraction`), `Hier C+D` rescues coverage (`80.09%` vs. `60.40%`, $p = 0.0033$) and eliminates sensor-loss-attributed misses (`0/101` vs. `29/101`), at higher `FA/hr` (`111.60` vs. `68.27`, $p = 0.0111$).

### RQ3 — Selective Prediction & Two-Dimensional Abstention (Risk–Coverage)
> *Does pairing an interpretable input-quality gate with grouped-calibrated model confidence reduce selective error, and how does it separate model-error misses from sensor-loss misses?*

- **Initial Hypothesis (`H3`):** Combining signal quality and confidence in a 2D Trust Gate reduces selective error and yields a transparent Risk–Coverage trade-off (AURC) alongside distinct attribution of missing-data uncertainty vs. model errors.
- **Empirical Outcome (`CE-17`, `CE-21`, `CE-22`):** Gating (`D` / `C+D`) significantly improves participant-level specificity (`RF p = 0.0012`; `Hier p = 0.0496`) and `FA/hr` on `RF` (`p = 0.0311`) while isolating sensor-loss misses explicitly. On noisy models, ambiguity abstention can split long false-positive runs across `> 2 s` gaps and elevate event-level `FA/hr`, highlighting the need to inspect `FA/hr` alongside window metrics.

### RQ4 — Edge Compute Feasibility & Protocol-Aware Benchmarking
> *Can a lightweight tree-based quality-aware pipeline execute within sub-10 ms single-window CPU latency and a compact footprint, and how does it compare with a single-ankle reference protocol under uniform LOSO evaluation?*

- **Initial Hypothesis (`H4`):** Compact tree models with interpretable time/spectral features can meet `<10 ms` CPU end-to-end single-window latency.
- **Empirical Outcome (`CE-13`, `CE-28`, `CE-31` Refuted / `CE-34` Untested):** Compact `HistGB` (`0.29 MB`) reduces NumPy classifier inference to `1.889 ms`, **but `<10 ms` 4-IMU end-to-end CPU execution is refuted (`10.19–22.84 ms` across clean 4-IMU runs due to `9.31–12.08 ms` 24-channel feature extraction)**; pairing `3`-channel `ankleL_gyro` extraction (`3.2781 ms`) with `HistGB` remains an untested hypothesis (`CE-34`).

---

## 2. Audit-Driven Protocol Decisions

1. **Timestamp Conversion:** `sensor_data.csv` records `timestamp` in **seconds** (`dt = 1/60 s = 16.6667 ms`) rather than milliseconds as stated in `README.txt`; `audit_timestamps` detects units automatically and scales `× 1000.0` to milliseconds consistently.
2. **LOSO Fold Handling for Zero-FoG Subjects:** Six of `22` participants (`[6, 7, 8, 10, 14, 18]`) exhibit `0` FoG episodes. For those `6` outer folds, recall/F1/PR-AUC are undefined (`N/A`), while **Specificity** and **False Alerts/Hour** remain evaluable across all `22` folds (`n = 16` FoG-positive folds for F1/PR-AUC/event recall; `n <= 22` for coverage/specificity/`FA/hr`). Pooled metrics summarize all `10,599` test windows (`1.523` recording hours) alongside paired participant-level Wilcoxon signed-rank tests.
3. **Dual Evaluation of Natural Macro-Outages & Simulated Bursts:** Because natural `NaN` outages in the released CSV all exceed `10.5 s`, short-gap interpolation triggers `0.00%` naturally; evaluating both uncorrupted natural data and held-out-only synthetic bursts/replay isolates macro-outage resilience from short-burst recovery cleanly.

---

## 3. Leakage-Controlled Cross-Validation Mandate

1. **Outer Grouping First:** Outer evaluation uses `LeaveOneGroupOut` strictly grouped by `subjectID` (`22` folds).
2. **Contiguous Trial Segmentation:** Sliding windows (`2.0 s` / `120` samples, `0.5 s` / `30`-sample stride = `75%` overlap) are constructed strictly inside `(subjectID, sessionID, taskID)` segments and never cross session/task boundaries or timestamp jumps.
3. **Training-Fold-Only Fitting:** `SimpleImputer(strategy="median")`, feature scalers, inner `5`-fold `StratifiedGroupKFold` Platt sigmoid calibrators (`CalibratedClassifierCV(method="sigmoid")`), `decision_threshold`, `confidence_margin`, and `quality_abstention_threshold` are fit exclusively on each fold's training subjects. Clinical scores (`clinical_data.csv`) are excluded from predictors (`include_clinical_metadata: false`).
4. **Held-Out-Only Corruption Injection & Donor Isolation:** Synthetic Markov burst generation (`100–1000 ms`, `20%` target rate, `80%` `ankleL–back` coupling) and donor empirical dropout replay (`subjectID != held_out_subject`) modify only a copy of the held-out participant's test fold (`0.0` threshold delta vs. clean training across all `22` folds).

---

## 4. Feature Representation & Quality Scoring

- **Window Labeling:** Default positive label `fog_fraction >= 0.25`, with `EXP-R3` sensitivity checks at `0.10` and `0.50`.
- **Feature Extraction (`src/fogtrust/features/extract.py`):** Per-channel time-domain summaries (`mean`, `std`, `min`, `max`, `range`, `rms`, `energy`, `median`, `iqr`, `madiff`, `zcr`), tri-axial vector magnitude summaries, `3–8 Hz / 0.5–3 Hz` Freeze Index (emitting `NaN` whenever `<75%` of window samples are valid), and explicit missingness/interpolation fractions and unavailability flags. Unavailable channels emit `NaN` for fold-internal median imputation, and `FORBIDDEN_METADATA_COLUMNS` assertions block ID/label leakage.
- **Window Quality Scoring (`src/fogtrust/quality/`):** Computes an interpretable `0–100` `sensor_quality_score` combining completeness, `usable_channel_count` (requiring all 3 axes for both `acc` and `gyro`), interior gap continuity, and non-interpolated purity, assigning `GOOD`, `DEGRADED`, or `INSUFFICIENT` (`minimum_usable_channels = 6`).

---

## 5. Evaluation Strategies & Hierarchical Routing

All policies are evaluated over the identical fixed `10,599`-window test universe (`coverage %` and covered selective metrics reported jointly alongside scalar `AURC` from `10%–100%` unmasked confidence/trust sweeps):

- **Strategy A (`strategy_a_observed_only`):** Accepts only strictly complete raw windows (`raw_missing_fraction = 0`, excluding `INSUFFICIENT` quality); incomplete windows abstain (`ABSTAINED — SENSOR DROPOUT`).
- **Strategy B (`strategy_b_short_gap_interp`):** Applies bounded interior linear interpolation (`<= 100.0 ms`, never across trial boundaries), preserves longer outages as `NaN`, exposes missingness masks, and classifies all windows without abstention (`100%` coverage when all channels pass structural training imputation).
- **Strategy D (`strategy_d_trust_gate`):** Applies a 2D Trust Gate combining fold-tuned `quality_abstention_threshold` (`>= 45–75`) + `minimum_usable_channels = 6` with fold-tuned calibrated confidence margin around `decision_threshold`, emitting `FOG`, `NO_FOG`, `ABSTAINED — SENSOR DROPOUT`, or `ABSTAINED — AMBIGUOUS MOTION`.
- **Strategy C (`strategy_c_hierarchical_fallback`) & `C+D`:** Trains 7 fold-independent specialists filtered on tier-available training windows (`all_4_imus` $\rightarrow$ `ankles_and_back` $\rightarrow$ `dual_ankle` $\rightarrow$ `ankleR_only` $\rightarrow$ `ankleL_only` $\rightarrow$ `back_only` $\rightarrow$ `wrist_only`) and routes each held-out window dynamically to the richest tier satisfying channel availability (`C`) plus 2D Trust Gating (`C+D`).

---

## 6. Three-State Causal Event Engine & Attribution

Window predictions map to `NO_FOG`, `FOG`, or `UNCERTAIN_GAP` (`event_metrics.py`), bridging bounded uncertain intervals (`max_uncertain_bridge_ms`, `merge_gap_seconds`, `min_episode_seconds`) so transient sensor losses do not fragment single freezing episodes into duplicate detections or convert gaps silently into confirmed `NO_FOG`.

- **Causal Detection Delay:** Computed strictly from overlapping triggering windows after ground-truth onset (`window_end_ms - gt_start_ms > 0 ms`), guaranteeing zero negative non-causal lead times across all `19` runs (`min = +33.3 ms`).
- **Ground-Truth Episode Attribution:**
  - `DETECTED`: overlapped by a predicted `FOG` episode.
  - `MISSED_MODEL_ERROR`: sufficient sensor evidence was available, yet predictions stayed `NO_FOG` / `AMBIGUOUS_MOTION`.
  - `UNCERTAIN_SENSOR_LOSS`: insufficient sensor evidence (`SENSOR_DROPOUT` / `UNCERTAIN_GAP`) prevented reliable classification.

---

## 7. Scope Boundaries

- **Retrospective Offline Benchmark Only:** Experiments analyze the public laboratory `FoG-STAR` cohort ($n = 22$ OFF-medication PD participants, `0` healthy controls).
- **Non-Clinical Research Prototype:** FoG-Trust is **not** a medical device, PD diagnostic tool, treatment recommender, or real-time safety service.
