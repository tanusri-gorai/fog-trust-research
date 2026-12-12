# Limitations, Threats to Validity, and Responsible-Use Boundaries

> **Clinical & Safety Disclaimer:** FoG-Trust is an offline academic research prototype for retrospective analysis of public wearable-sensor datasets (`FoG-STAR`, Zenodo `17838806`, CC BY 4.0). It is **not** a medical device, diagnostic system, treatment selector, fall-prevention tool, or live patient-monitoring service. Predictions and abstention states produced by this software must never be used to make healthcare or safety decisions, and performance on a structured laboratory cohort does not establish real-world or clinical effectiveness.

---

## Executive Threat Summary

| Threat Dimension | Primary Validity Axis | Core Boundary in Frozen `v1.0.0` (`540e5a4`) | Traceability (`supporting/evidence_traceability.md`) |
|---|---|---|---|
| **1. Dataset size & participant diversity** | External / Statistical | Single-center `N = 22` OFF-meds PD cohort; `6` subjects have `0` FoG (`n = 16` FoG-positive) | `CE-01`, `CE-02` |
| **2. Limited annotated FoG episodes** | External / Construct | `101` total episodes (`36` Akinesia, `35` Trembling, `30` Shuffling); mixed manifestations | `CE-02`, `CE-18` |
| **3. Participant-level generalization** | External / Internal | Inter-subject heterogeneity (`0–13` episodes/subject); protocol divergence vs. `11/5/6` CNN & `defog` | `CE-02`, `CE-13`, `CE-19` |
| **4. Class imbalance** | Construct | `19.55%` sample-level FoG (`64,327/329,027`); `22.04%` test windows (`2,336/10,599`) | `CE-02`, `CE-09` |
| **5. Natural missingness characteristics** | Internal / Construct | Zenodo v3.0 CSV retains `177` macro-outages (`10.52–77.62 s`, `0.0% <= 100 ms`), non-random FoG overlap (`17.69%` vs. `14.66%`), $\phi = 0.480$ | `CE-03`–`CE-05`, `CE-08` |
| **6. Synthetic sensor failure assumptions** | Internal / External | `Markov 100–1000 ms` parameters stress-swept rather than CSV-fitted; offline injection omits BLE stack dynamics; stale `0.0` `run_metadata` logging bug | `CE-06`–`CE-08`, `CE-33` |
| **7. Event-level evaluation limitations** | Construct / Internal | `10 fps` video rater precision; `0.5 s` stride quantizes causal delay (`>= +33.3 ms`); bounded `UNCERTAIN_GAP` bridging & `Model Error` vs. `Sensor Loss` split | `CE-16`–`CE-18` |
| **8. False alarm interpretation** | Construct / Internal | Sensitivity–`FA/hr` coupling (`63.68–176.59 FA/hr`); stance/turning mimicry (`15.6%–16.4%`); `k=2` lag trade-off; ambiguity FP event splitting | `CE-23`–`CE-25` |
| **9. Statistical power & multiple comparisons** | Statistical Conclusion | Underpowered F1 comparisons (`p = 0.2719`, `0.3942`); `27` Wilcoxon + `32` Spearman tests uncorrected; pooled vs. subject-level divergence | `CE-10`, `CE-11`, `CE-26`, `CE-27` |
| **10. Clinical interpretation limitations** | Construct / External | FoG monitoring != PD diagnosis (`0` controls); severity-confounded Spearman correlations; no closed-loop cueing safety proof | `CE-26`, `CE-32` |
| **11. Computational benchmarking limitations** | External / Construct | Host desktop Python CPU (`n_jobs = 1`), `10.19–22.84 ms` 4-IMU E2E (`CE-31` refuted), `43.68 MB` 7-tier `Hier RF`, `1.73–3.15 GB` RSS; 3-ch `HistGB` untested (`CE-34`) | `CE-28`, `CE-31`, `CE-34` |
| **12. Offline evaluation vs. real-world deployment** | External / Internal | Scripted `7`-task lab sessions (`1.523` hrs) vs. unscripted daily home living (`[6]` external shift), strap re-donning, & live battery/BLE constraints | `CE-08`, `CE-28`, `CE-29` |

---

## 1. Internal Validity

Internal validity governs whether differences across missing-data policies (`A`, `B`, `C`, `D`, `C+D`), models (`Dummy`, `LR`, `RF`, `HistGB`), and corruption stress tests reflect genuine pipeline behavior rather than data leakage, simulator artifacts, or post-processing bias.

### 1.1 Anti-Leakage Controls & Donor-Pool Bound (`CE-06`)
- Outer `LeaveOneGroupOut` splits strictly by `subjectID`; contiguous-trial windowing (`build_windows_never_bridges_timestamp_jump`) never crosses session/task boundaries or timestamp jumps; `SimpleImputer(strategy="median")`, feature scalers, inner `5`-fold `StratifiedGroupKFold` Platt sigmoid calibrators (`CalibratedClassifierCV`), and operating gates (`decision_threshold`, `confidence_margin`, `quality_abstention_threshold`) are fit strictly on outer training participants (`0.0` threshold difference across all `22` `fold_thresholds.csv` vs. clean `RF`). Preliminary pre-audit results containing quality/routing leakage defects (`results/archive_pre_audit_v0/`) are excluded (`CE-30`).
- **Residual Donor-Pool Bound:** Because donor empirical replay excludes each fold's held-out subject (`subjectID != held_out_subject`), synthetic outage patterns in fold $s$ reflect only the macro-outage topologies present in the remaining `21` participants.

### 1.2 Non-Random Natural Missingness & Paper-to-CSV Regime Discrepancy (`CE-04`, `CE-05`, `CE-08`)
- In released Zenodo v3.0 `sensor_data.csv`, missingness is **not independent of motor state or body node**: sample missingness rises from `14.6623%` during non-FoG to `17.694%` during FoG, with `40.68%` of all `177` `NaN` gap runs overlapping active FoG and strong co-failure between `ankleL` and `back` ($\phi = 0.4799$, $P(\text{back missing} \mid \text{ankleL missing}) = 83.8\%$).
- Although Borzì et al. (`2026`) `[1]` Technical Validation prose describes mostly `<100 ms` isolated bursts (`3.1%–8.2%`) and rare gaps confined to `1–2` IMUs, direct inspection confirms released `sensor_data.csv` retains **`0.0% <= 100 ms`** (`min = 10.52 s`, `max = 77.62 s`) and `1.006%` simultaneous `3`-node dropouts (`3,310` rows). Natural window missingness (`15.20%` of windows with `raw_missing_fraction > 0`; `4.46%` mean `raw_missing_fraction`) therefore reflects prolonged node dropouts rather than short packet jitter.

### 1.3 Synthetic Failure Simulator Assumptions & Logging Defect (`CE-07`, `CE-08`, `CE-33`)
- **Stress-Swept Markov Parameters:** Because released `sensor_data.csv` contains zero gaps $\le 100\text{ ms}$, two-state Markov burst runs (`100`, `250`, `500`, `1000 ms`, `20%` target rate, `80%` `ankleL–back` coupling) test parameterized stress regimes rather than locally fitted sub-second BLE radio distributions.
- **Idealized Corruption Injection:** Masking `NaN` blocks into pre-segmented held-out copies cannot capture BLE GATT connection supervision timeouts, out-of-order retransmission queues, packet jitter, or inter-IMU clock drift (`~2–5 ms` in `[1, 3]`).
- **Frozen Telemetry Logging Bug (`CE-33`):** `run_metadata.json` in `cross_validation.py` (L380–382) logs `test_only_mean_post_corruption_missing_pct = 0.0` due to a missing lookup key. All valid reporting reads actual post-corruption window missingness directly from `window_predictions.csv` (`26.44%–26.76%` mean `raw_missing_fraction` across `Markov 100–1000 ms` affecting `95.50%–100.00%` of windows; `32.59%` mean affecting `90.57%` / `9,599/10,599` windows under `Empirical Replay`).

### 1.4 Ambiguity Abstention Event-Splitting Confound (`CE-23`, `CE-24`)
- Abstaining on borderline frames (`ABSTAINED — AMBIGUOUS MOTION`) raises calibrated specificity (`RF D` `0.9202` vs. `B` `0.8809`, $p = 0.0012$), **but on higher-false-positive models it splits continuous false-positive intervals across `> 2,000 ms` uncertain gaps into separate false alerts** (`LogisticRegression` `178 -> 250` FP = `164.12 FA/hr`; `Hier Markov 500ms` `C` `259` -> `C+D` `269` false events = `176.59 FA/hr`). Ambiguity abstention without temporal persistence can therefore increase false-alert counts even while improving window specificity.

---

## 2. External Validity

### 2.1 Small Single-Center Cohort & Inter-Subject Skew (`CE-01`, `CE-02`)
- `FoG-STAR` `[1]` comprises `$N = 22$` participants recruited at a single center, recorded strictly in the **OFF-medication condition** (`Levodopa` withheld, `0` healthy controls, `~1.523` hours total). Six participants (`[6, 7, 8, 10, 14, 18]`) contribute `0` FoG episodes, leaving `n = 16` FoG-positive folds for sensitivity, `F1`, `PR-AUC`, and `event_recall`. Episode counts per FoG-positive participant range from `1` (`Subjects 5, 16`) to `12–13` (`Subjects 9, 2`). Generalization to ON-medication states, mild PD, or atypical parkinsonism is unestablished.

### 2.2 Limited Episode Corpus & Low *Shuffling* Recall (`CE-02`, `CE-18`)
- The cohort contains `101` clinician consensus episodes (`min = 0.6 s`, `median = 5.3 s`, `max = 108.68 s`; `Akinesia = 36`, `Trembling = 35`, `Shuffling = 30`), including `6` mixed-manifestation episodes noted in `[1]` Table 9 (`110` sub-segments). While *Akinesia* (`97.2%–100.0%` natural recall) and *Trembling* (`77.1%–91.4%`) are well detected, *Shuffling* (`30` episodes) consistently yields lower event recall (`53.3%` natural `RF D` and `Hier C+D`; `63.3%` `HistGB D`; `66.7%` Empirical Replay `Hier C+D`). Free-living patients exhibiting predominantly mild shuffling could see substantially lower sensitivity.

### 2.3 Structured Laboratory Protocol vs. Free-Living Gait (`CE-25`, `CE-29`)
- FoG-STAR's `106` trials capture seven structured laboratory tasks (`Timed Up-and-Go`, `360°` turns, dual-tasking, doorway/obstacle walking). Unsupervised home monitoring introduces unscripted postural transitions, prolonged sitting, non-PD gait events, and IMU strap re-wearing misalignment absent here. Moreover, Cheng et al. (`2026`) `[6]` (open abstract + supplement `MOESM4_ESM.docx`; full Version-of-Record main text not yet inspected) showed cross-cohort degradation from lab (`Daphnet` `AUROC 0.84`) to unsupervised home data (`TLVMC defog` `0.61`) and threshold collapse without local target recalibration (`sensitivity 0.001–0.136` at `0.5`). Cross-dataset generalization of FoG-Trust remains untested.

### 2.4 Protocol Non-Equivalence Against Reference Studies (`CE-13`)
- Borzì et al. (`2025`, `2026`) `[1, 2]` evaluate `RF` (with training `SMOTE`) and `1D-CNN` (`AUC 0.912 ± 0.019`) using a fixed **`11` train / `5` validation / `6` test** partition, and Soumma et al. (`2025`) `[5]` evaluate `4 s` `GASF-CNN` under `70/10/20%` `tdcsfog` splits with `50%/0%` `DHWT` FoG oversampling. FoG-Trust's `ankleL_gyro` benchmark (`RF D F1 = 0.6706`, `83/101` events) uses `22`-fold LOSO on an un-resampled window universe; numeric differences reflect both split protocol and architecture rather than an exact reproduction of `[2]` or `[5]`.

### 2.5 Host CPU Profiling vs. Embedded Wearable Deployment (`CE-28`, `CE-31`, `CE-34`)
- Latency and RAM measurements (`1.889 ms` NumPy / `6.7693 ms` DF wrapper `HistGB`; `12.0002 ms` / `14.5977 ms` `RF`; `9.31–12.08 ms` clean `4-IMU` feature extraction; `1,727.6–3,151.5 MB` peak RSS) reflect single-threaded (`n_jobs = 1`) host desktop Python execution rather than ARM Cortex-M microcontrollers, smartwatches, or mobile BLE background services. No `4-IMU` pipeline achieves `< 10 ms` E2E execution (`10.1934 ms` `LR`, `13.7365 ms` `HistGB`, `22.1923 ms` `RF`, `22.8406 ms` `Hier RF`, `CE-31` refuted), and the `7`-tier hierarchical ensemble totals `43.68 MB` (`45,796,991 B`). The `3`-channel `ankleL_gyro + HistGB` `< 10 ms` configuration remains an untested hypothesis (`CE-34`).

---

## 3. Construct Validity

- **Class Imbalance & Label Sensitivity (`CE-02`, `CE-15`):** FoG comprises `19.5507%` of raw samples and `22.04%` of LOSO windows (`DummyClassifier PR-AUC = 0.2204`), so `AUROC` (`0.857–0.910`) can appear optimistic relative to precision/`FA/hr`. Varying `fog_fraction_threshold` across `0.10 / 0.25 / 0.50` on natural `4-IMU RF D` yields stable `F1 = 0.6904 / 0.7074 / 0.7206` (`FA/hr = 68.93 / 63.68 / 66.30`), though threshold sensitivity was not re-swept across `HistGB`, `Hier C+D`, or `Empirical Replay`.
- **Heuristic `sensor_quality_score` Limits (`CE-21`, `CE-22`):** The `0–100` quality score captures packet completeness, usable axes (`minimum_usable_channels = 6`), interior continuity, and non-interpolated purity, but cannot detect finite sensor clipping, strap looseness, electromagnetic interference, or orientation mounting errors. Blending completeness 50/50 with confidence (`trust_2d`) slightly weakens continuous margin ranking vs. pure confidence on mild natural gaps (`RF AURC 0.0903 D` vs. `0.0852 B`).
- **Window Mean Missingness vs. Affected Window Prevalence (`CE-03`, `CE-05`, `CE-07`):** Mean window `raw_missing_fraction` (`4.46%` natural, `26.44%–32.59%` synthetic) differs from the proportion of affected windows (`15.20%` [`1,611/10,599`] natural; `90.57%–100.00%` synthetic) and `Strategy D`'s dropout abstentions (`248/10,599 = 2.34%`, leaving `97.66%` quality pass).
- **Counterfactual `AURC` vs. Operational Collapse (`CE-22`):** Scalar `AURC` sweeps continuous confidence rankings over `10%–100%` of the unmasked window universe `[7]`. Under `Markov 100 ms` `Strategy A`, hard gating drops operational coverage to `0.00%` (`0/101` events), while the counterfactual continuous sweep yields `AURC = 0.1614*`. `AURC` must always be read alongside operational `coverage_percent`.
- **Calibration Metric Divergence (`CE-12`):** Platt sigmoid calibration `[8]` lowers `10`-bin `ECE` `[9]` on natural `4-IMU` models (`LR 0.1458 -> 0.0963`, `RF D 0.0373 -> 0.0258`, `HistGB D 0.0333 -> 0.0294`, `Hier C+D 0.0443 -> 0.0258`), yet slightly increases `4-IMU RF` `Brier` (`0.1140 -> 0.1168 B`, `0.0975 -> 0.1000 D`) and increases both `ECE` (`0.0215 -> 0.0280`) and `Brier` (`0.0900 -> 0.0927`) on `ankleR D`. `ECE` also depends on bin count (`M = 10` vs. `15` in `[9]`).
- **Event Latency Quantization, `FA/hr` & Diagnostic Boundary (`CE-16`, `CE-17`, `CE-23`–`CE-25`, `CE-32`):** Ground-truth video annotations are quantized at `10 fps` (`100 ms`) `[1]` and predictions step at `0.5 s` (`500 ms`), giving causal trigger delays (`>= +33.3 ms`; natural/gated medians `383.3–1083.3 ms`) without wireless transport or cueing actuation time. False positives concentrate during `Turn Right/Left` (`0.1619–0.1637`) and `Stand` (`0.1558`) vs. `Walking` (`0.0288`), echoing `[2]`. Persistence (`k = 2`) cuts `RF D` alerts `63.68 -> 45.30 FA/hr` at `+200 ms` lag and `-4.95%` recall (`0.7723 -> 0.7228`). Finally, `FoG` monitoring across `22` diagnosed PD patients (`0` controls) does not evaluate PD screening or clinical diagnosis.

---

## 4. Statistical Conclusion Validity

- **Small-Sample Power ($N = 22$ / $n = 16$) (`CE-02`, `CE-11`, `CE-27`):** Paired participant-level tests cover at most `n = 22` participants (`n = 16` FoG-positive; `n = 15` on incomplete clinical scales `h_y`, `fes-i`, `moca`, `disease_duration`). Non-significant F1 differences (`RF D vs B` `+0.0410`, $p = 0.2719$; `ankleR_only D vs 4-IMU D` `+0.0163`, $p = 0.3942$; `PR-AUC +0.0442`, $p = 0.0507$) lack statistical power and must never be read as equivalence proofs.
- **Unadjusted Multiple Testing (`CE-26`, `CE-27`):** `27` paired Wilcoxon comparisons (Table 5) and `32` exploratory Spearman correlations (`8` clinical scales × `4` metrics, Table 4D) are unadjusted for family-wise Type I error (`p = 0.0496`, `0.0418`, `0.0311`, `0.0297`, `0.0338`, `0.0180` require confirmatory replication).
- **Pooled vs. Participant-Level Divergence (`CE-10`, `CE-11`, `CE-27`):** Pooled `10,599`-window averages weight subjects by recording length (`Subject 2`: `34,215` samples / `13` episodes vs. `Subject 22`: `6,249` samples and `Subject 5`: `1` episode). Thus `HistGB D` leads pooled `F1` (`0.7200` vs. `0.7074`) yet performs significantly worse per subject on coverage (`-4.8650%`, $p = 0.0103$), specificity (`-0.0580`, $p = 0.0055$), and `FA/hr` (`+36.2350`, $p = 0.0003$), while `ankleR_only D` leads pooled `F1` (`0.7597`) without significant subject-level `F1` gain ($p = 0.3942$) and with worse `FA/hr` (`+32.3750`, $p = 0.0176$).
- **Severity Confounding & External Citation Boundaries (`CE-26`, `CE-35`):** Strong clinical Spearman links (`UPDRS-III -> specificity r = -0.6645, p = 0.0007`; `H&Y -> specificity r = -0.6436, p = 0.0016`; `H&Y -> event_recall r = +0.7156, p = 0.0027`) are observational and confounded by motor severity (severe gait impairment produces more FoG bouts and more shuffling non-FoG false positives). Additionally, IEEE/MIT-paywalled works (`[3, 4, 8]`) remain verified via Crossref/PubMed/corroboration without full-text inspection, and `Cheng et al. (2026)` `[6]` remains assessed via its open-access abstract and `MOESM4_ESM.docx` supplement pending Version-of-Record main-text inspection.
