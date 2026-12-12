# Related Work and Literature Synthesis

> **Traceability:** All nine foundational references below (`Refs [1]–[9]`) align 1-to-1 with Section 8 of [research_report.md](research_report.md) and [supporting/evidence_traceability.md](supporting/evidence_traceability.md). Sources behind publisher paywalls or awaiting Version-of-Record publication have their exact verification boundary documented transparently.

---

## 1. Core Wearable FoG, WBAN & Missing-Data Literature (`Refs [1]–[6]`)

| Ref # | Full Title | Complete Authors | Year | Venue & Vol/Pages | Verified Identifiers / URLs | Datasets Used | Methodology & Main Findings Relevant to FoG-Trust | Verification Scope & Limitations | Relationship to FoG-Trust |
|---|---|---|---|---|---|---|---|---|---|
| **1** | *A multi-level annotated sensor dataset of gait freezing manifestations and severity in Parkinson’s disease* | Borzì, L.; Demrozi, F.; Bacchin, R. A.; Turetta, C.; Tebaldi, M.; Sigcha, L.; Zolfaghari, S.; Rinaldi, D.; Fazzina, G.; Balestro, G.; Picelli, A.; Pravadelli, G.; Olmo, G.; Tamburin, S.; Lopiano, L.; Artusi, C. A. *(16 authors)* | 2026 | *Scientific Data*, Vol. 13(1), Art. 305 *(Jan/Feb 2026)* | DOI: `10.1038/s41597-026-06645-1` · PMID: `41588027` · PMCID: `PMC12946194` · Zenodo: `10.5281/zenodo.17838806` · Repos: `github.com/CristianTuretta/FoG-STAR` & `github.com/Lu1g1n0/FoG-detection-using-a-single-ankle-mounted-sensor` | **FoG-STAR** ($n=22$ PD OFF-meds, 4 Nordic Thingy:52 / MPU-9250 6-axis IMUs @ 60 Hz, 7 tasks, 101 episodes) | Synchronized BLE WBAN + dual-neurologist video rating @ 10 fps (`ICC 0.80` episode count, `0.88` `%TF`); retains BLE drops as `NaN` with no interpolation. Paper prose describes `3.1%–8.2%` missingness mostly `<100 ms` isolated bursts plus rare 1–2 IMU gaps; Table 9 lists `110` manifestation segments across 6 mixed episodes. | Open-access full text verified (`PMC12946194`). Released Zenodo v3.0 CSV exhibits `0.0% <= 100 ms` (`177` outages `10.52–77.62 s`), elevated missingness during FoG (`17.69%` vs. `14.66%`), `ankleL–back` coupling $\phi=0.480$, and `1.006%` 3-node simultaneous loss (`n=22` OFF-meds lab cohort). | Primary dataset, `NaN` preservation origin, and empirical vs. published gap discrepancy motivator ([data_audit_report.md](data_audit_report.md)). |
| **2** | *Freezing of gait detection: The effect of sensor type, position, activities, datasets, and machine learning model* | Borzì, L.; Demrozi, F.; Bacchin, R. A.; Turetta, C.; Sigcha, L.; Rinaldi, D.; Fazzina, G.; Balestro, G.; Picelli, A.; Pravadelli, G.; Olmo, G.; Tamburin, S.; Lopiano, L.; Artusi, C. A. *(14 authors)* | 2025 | *Journal of Parkinson’s Disease*, Vol. 15(1), pp. 163–181 *(Feb 2025)* | DOI: `10.1177/1877718X241302766` · PMID: `40091409` · PMCID: `PMC13347412` | **FoG-STAR** (`22` PD, `101` ep, `11,280` win) + **O’Day et al.** (`7` PD) & **Guo / Multimodal** (`12` PD) | `0.5–20 Hz` Butterworth filter, `2 s` windows / `75%` overlap, subject split **`11` train / `5` val / `6` test**; 1D-CNN (`AUC 0.912 ± 0.019`, `35 KB`, `60 ms`) beats RF (`0.613 ± 0.014`); ankles beat back (`0.774`) & wrist (`0.638`); left-ankle `gyro` (`0.920`) beats `acc` (`0.889`, $p<0.001$ Mann–Whitney U ROC); stance (`46%`) & turning (`36%`) dominate `65.3%` false episodes vs. walk (`4%`). | Open-access full text verified (`PMC13347412`). Uses fixed `11/5/6` split rather than 22-fold LOSO; does not test BLE dropout stress, quality gating, calibration, or Risk–Coverage curves. | Motivates 4-IMU ablations, single-ankle gyro comparison, stance/turning FP anatomy, and `k=2` persistence evaluation. |
| **3** | *A Low-Cost Wireless Body Area Network for Human Activity Recognition in Healthy Life and Medical Applications* | Demrozi, F.; Turetta, C.; Kindt, P. H.; Chiarani, F.; Bacchin, R. A.; Valè, N.; Pascucci, F.; Cesari, P.; Smania, N.; Tamburin, S.; Pravadelli, G. *(11 authors)* | 2023 | *IEEE Trans. Emerging Topics in Computing*, Vol. 11(4), pp. 839–850 *(Oct 2023)* | DOI: `10.1109/TETC.2023.3274189` | Multi-node BLE WBAN recordings (HAR & clinical acquisition; corroborated via `[1, 2]`) | Android smartphone gateway (`1–12` BLE nodes + video camera) with single-session $\Delta t$ offset alignment (`~2–5 ms` inter-IMU uncertainty reported in `[1]`), establishing the WBAN hardware architecture used in FoG-STAR. | Crossref bibliographic metadata verified; IEEE Xplore full text behind paywall (acquisition architecture corroborated via `[1, 2]`). Focuses on WBAN/HAR acquisition rather than selective FoG prediction. | Hardware/BLE gateway context underlying `ankleL–back` co-dropout coupling and multi-node outages. |
| **4** | *Wearable Assistant for Parkinson’s Disease Patients With the Freezing of Gait Symptom* | Bächlin, M.; Plotnik, M.; Roggen, D.; Maidan, I.; Hausdorff, J. M.; Giladi, N.; Tröster, G. *(7 authors)* | 2010 | *IEEE Trans. Inf. Technol. Biomed.*, Vol. 14(2), pp. 436–446 *(Mar 2010)* | DOI: `10.1109/TITB.2009.2036165` · PMID: `19906597` · UCI `Daphnet` dataset | **Daphnet** (`10` PD, >`8` hrs, `237` FoG events; 3 accelerometers @ `64 Hz`) | Online spectral **Freeze Index** (`3–8 Hz / 0.5–3 Hz` power ratio) + energy thresholding on sliding windows for closed-loop rhythmic auditory cueing (`73.1%` sensitivity, `81.6%` specificity). | Crossref DOI and PubMed `19906597` abstract verified; IEEE Xplore full text behind paywall. Accelerometer-only, $n=10$, no gyroscope or BLE dropout modeling. | Source of FoG-Trust's `acc_freeze_index` / `gyro_freeze_index` spectral features (`extract.py`) and `<75%`-valid `NaN` guard. |
| **5** | *Freezing of Gait Detection Using Gramian Angular Fields and Federated Learning from Wearable Sensors* (**FOGSense**) | Soumma, S. B.; Alam, S. M. R.; Rahman, R.; Mahi, U. N.; Mamun, A.; Mostafavi, S. M.; Ghasemzadeh, H. *(7 authors)* | 2025 | *47th Annual Int. Conf. IEEE EMBS (EMBC 2025)*, pp. 1–7 *(Jul 2025)* | DOI: `10.1109/EMBC58623.2025.11254302` · PMID: `41336735` · `arXiv:2411.11764` · Code: `github.com/shovito66/FOGSense` | **Kaggle TLVMC `tdcsfog`** (`62` PD subjects, lower-back 3-axis accelerometer `64 Hz`) | `4 s` windows, Differential Hopping Windowing (**DHWT**: `0%` non-FoG / `50%` FoG overlap), GASF image transform, 3-branch Conv2D + FedAvg, `70/10/20%` shuffled split; **Dynamic Weight Transfer (`Algorithm 1`)** swaps in single-axis weights when another axis fails (`96.25%` acc / `96.27%` F1 for `AccV`). | Full `arXiv:2411.11764` text, IEEE Crossref, PubMed, and GitHub verified. Oversamples FoG (`DHWT`) and transfers across axes of one back accelerometer without temporal BLE burst modeling, `NaN` masking, AURC, or 2D abstention. | Establishes prior art for single-sensor FoG and missing-axis fallback; FoG-Trust targets multi-IMU BLE co-failure and un-resampled Risk–Coverage abstention instead. |
| **6** | *Explainable deep learning for freezing-of-gait detection from wearable accelerometry: a leakage-controlled cross-dataset external validation study* | Cheng, Q.; Zhang, G.; Wang, F.; Zhang, J. *(4 authors)* | 2026 | *Scientific Reports* *(Early Access Preview, Nov 2026; vol/art pending Version of Record)* | DOI: `10.1038/s41598-026-81436-7` · Nature OA Abstract + ESM `MOESM4_ESM.docx` (Tables S1–S6) | **Daphnet** (`10` PD, `180` ep, LOSO) + **TLVMC** (`100` subjects: `62` lab `tdcsfog`, `38` home `defog`) | Compares RF, XGBoost, 1D-CNN, and CNN-LSTM with train-only scaling, calibrated thresholds (`0.5`, `Youden`, `Spec90`), causal 5-window median filter, SHAP, and Integrated Gradients. Discrimination transfers (`0.84` LOSO -> `0.80` `tdcsfog` / `0.61` home `defog`), whereas fixed `0.5` probability threshold fails (`0.001–0.136` sensitivity); `k=5` median filter cuts FPs `3–7×` while hurting recall & latency. | Crossref, OA abstract, and Tables S1–S6 verified; full Version-of-Record main text uninspected on Accelerated Article Preview (`CE-35`). Evaluates clean accelerometry only without BLE dropout or abstention. | Establishes prior art for leakage-controlled LOSO, calibration evaluation, causal persistence trade-offs, and XAI attribution; motivates local calibration verification. |

---

## 2. Selective Prediction & Probability Calibration Literature (`Refs [7]–[9]`)

| Ref # | Full Title | Complete Authors | Year | Venue & Vol/Pages | Verified Identifiers / URLs | Methodology & Main Findings Relevant to FoG-Trust | Verification Scope & Limitations | Relationship to FoG-Trust |
|---|---|---|---|---|---|---|---|---|
| **7** | *Selective Classification for Deep Neural Networks* | Geifman, Y.; El-Yaniv, R. *(2 authors)* | 2017 | *Advances in Neural Information Processing Systems (NeurIPS 2017)*, Vol. 30, pp. 4878–4887 | `arXiv:1705.08500` (`10.48550/arXiv.1705.08500`) · Official PDF: `proceedings.neurips.cc/paper_files/paper/2017/file/4a8423d5e91fda00bb7e46540e2b0cf1-Paper.pdf` | Formalizes selective classifier pairs $(f, g)$, coverage $\phi(f,g)=E_P[g(x)]$, selective risk $R(f,g)=E_P[\ell(f(x),y)g(x)]/\phi(f,g)$, empirical **risk–coverage curves** (tracing `El-Yaniv & Wiener, 2010`), and Selection with Guaranteed Risk (**SGR**) on vision benchmarks (`CIFAR`, `ImageNet`, `MNIST`). | Full 10-page NeurIPS OA PDF & OpenAlex page range verified. Note: paper formalizes selective risk & risk–coverage curves; scalar `AURC` integrates that empirical curve. | Direct theoretical basis for `ABSTAINED — AMBIGUOUS MOTION` and fixed-universe Risk–Coverage curves (`coverage_risk.py`). |
| **8** | **Published Chapter:** *Probabilities for SV Machines* *(Precursor MS Research manuscript, 1999)* | Platt, J. C. | 2000 | In Smola, A. J., Bartlett, P. L., Schölkopf, B., & Schuurmans, D. (Eds.), *Advances in Large-Margin Classifiers*, pp. 61–74, MIT Press | DOI: `10.7551/mitpress/1113.003.0008` · ISBN: `9780262194488` | Fits a two-parameter logistic sigmoid $q_i = \sigma(a z_i + b)$ by regularized negative log-likelihood on held-out / out-of-fold classifier margins without altering rank order. | Crossref chapter metadata, editors, pages `61–74`, and ISBN verified; MIT Press chapter PDF behind `HTTP 403` paywall (formulation corroborated via `[9]` §4.1). | Basis for grouped inner-OOF Platt sigmoid calibration (`CalibratedClassifierCV` on training logits). |
| **9** | *On Calibration of Modern Neural Networks* | Guo, C.; Pleiss, G.; Sun, Y.; Weinberger, K. Q. *(4 authors)* | 2017 | *Proc. 34th Int. Conf. on Machine Learning (ICML 2017)*, *PMLR* Vol. 70, pp. 1321–1330 | `proceedings.mlr.press/v70/guo17a.html` | Formalizes **Reliability Diagrams**, binned **Expected Calibration Error (`ECE`, Eq. 3)**, `MCE`, and `NLL` across 6 vision and 4 NLP benchmarks; compares Histogram Binning, Isotonic Regression, binary **Platt scaling** (§4.1), and Temperature Scaling. | Full 10-page PMLR OA PDF & BibTeX verified. Uses `M=15` bins for multiclass DNNs; FoG-Trust computes `M=10` bin ECE + Brier for binary tabular outputs. | Basis for FoG-Trust's `expected_calibration_error` and raw-vs-Platt Brier/ECE audit. |

---

## 3. Nine-Theme Synthesis & Research Positioning

| Theme | Prior Methods & Literature (`Refs [1]–[9]`) | Established Limitations in Literature | Specific Empirical Position of FoG-Trust |
|---|---|---|---|
| **1. Wearable IMU FoG Detection** | Spectral Freeze Index `[4]`, time/FFT/PCA Random Forests `[2, 6]`, XGBoost `[6]`, 1D-CNN & CNN-LSTM `[2, 6]`, GASF 2D-CNN `[5]`. | Deep models (`1D-CNN` AUROC `0.912` in `[2]`, `0.84` LOSO in `[6]`) improve discrimination, yet external transfer drops (`0.84 -> 0.80 / 0.61` in `[6]`) and cohorts remain small ($n=10–22$ in `[1, 2, 4, 6]`). | Builds directly on `[4]` (`freeze_index`) and `[1, 2]` (`FoG-STAR`, `ankleL_gyro`), focusing on interpretable tabular pipelines (`RF`, `HistGB`) under uniform `22`-subject LOSO evaluation. |
| **2. Multi-Location Gait Monitoring** | Systematic body-node comparisons across ankles, thigh, lower back (`L3–L5`), and wrist (`[1, 2]`; `9`-ch vs. trunk in `[6]`). | Ankles outperform back and wrist `[2]` (`AUC 0.911–0.924` vs. `0.774` / `0.638`), and ankle `gyro` outperforms `acc` ($p<0.001$ in `[2]`). Single-sensor wearability `[5, 6]` trades off spatial redundancy. | Quantifies 6-channel vs. 24-channel LOSO ablations at fixed tree depth/count (`150` RF trees), showing `ankleR_only D` pooled `F1 = 0.7597` vs. `all_4_imus D` `0.7074` is non-significant at subject level ($p=0.3942$) while raising false alerts (`105.04` vs. `63.68` FA/hr, $p=0.0176$). |
| **3. Sensor Missingness & BLE Failures** | BLE smartphone WBAN telemetry `[3]`, `NaN` preservation `[1]`, and single-axis fallback `[5]`. | `[1]` describes mostly `<100 ms` isolated bursts (`3.1%–8.2%`) plus rare 1–2 IMU gaps; `[5]` addresses single-axis loss without BLE temporal burst modeling or multi-node correlation. Yet released Zenodo v3.0 `sensor_data.csv` contains `177` macro-outages (`10.52–77.62 s`), `0.0% <= 100 ms`, `ankleL–back` $\phi=0.480$, and `1.006%` 3-node simultaneous drops. | Measures FoG-STAR's empirical co-failure topology (`results/data_audit.json`) and evaluates natural macro-outages separately from held-out-only Markov bursts (`100–1000 ms`) and Empirical Replay. |
| **4. Signal Quality Assessment** | Raw sample-rate checks `[1]`; per-axis test F1 sorting `[5]`. | Prior FoG pipelines `[2, 5, 6]` assume complete inputs, extrapolate silently across dropouts, or drop incomplete frames prior to evaluation without tracking coverage loss. | Defines an auditable `0–100` `sensor_quality_score` (`completeness`, `usable_channels`, `continuity`, `purity`) with structural channel gating (`minimum_usable_channels=6`), reporting honestly when quality weighting affects ranking (`AURC 0.0903 D` vs. `0.0852 B`). |
| **5. Uncertainty & Abstention** | Platt scaling `[8]`, reliability/ECE `[9]`, selective classification $(f,g)$ `[7]`, threshold shift `[6]`. | `[6]` demonstrates external threshold collapse (`sensitivity 0.001–0.136` at `0.5`); `[7]` evaluates reject-option risk on vision DNNs rather than wearable WBAN sensor streams. | Combines fold-internal Platt calibration (`Brier`, `10`-bin `ECE`) with a 2D Trust Gate explicitly distinguishing `ABSTAINED — SENSOR DROPOUT` from `ABSTAINED — AMBIGUOUS MOTION`. |
| **6. Hierarchical Sensor Fallback** | Fixed multi-sensor subset benchmarks `[2, 6]`; single-axis weight transfer `[5]` (`AccV -> AccAP -> AccML`). | `[5]` swaps single-axis models on clean resampled `tdcsfog`; `[2, 6]` evaluate fixed subsets rather than dynamic runtime routing across 4 anatomical IMU nodes under dropouts. | Evaluates `7`-tier fold-trained fallback (`all_4_imus -> ... -> wrist_only`) and isolates **where** fallback succeeds: on Empirical Replay (`32.59%` miss), `C+D` recovers coverage (`80.09%` vs. `60.40%`, $p=0.0033$) and cuts sensor-loss misses (`0/101` vs. `29/101`) at higher `FA/hr` (`111.60` vs. `68.27`), whereas natural `4-IMU D` needs no routing. |
| **7. Event Detection & False Alarms** | Online scoring `[4]`, consecutive-window aggregation & lag `[2]`, `DFE` `[5]`, causal `5`-window median filter `[6]`. | Both `[2]` (`65.3%` false episodes; `46%` stance / `36%` turning FPs) and `[6]` (median filtering cuts FPs `3–7×` at recall/delay cost) highlight high false-alarm burdens in stationary/turning activities. | Enforces strictly causal detection lag (`window_end_ms - gt_start_ms > 0 ms`, median `383.3–1083.3 ms`), bridges bounded `UNCERTAIN_GAP`s, attributes misses to *Model Error* vs. *Sensor Loss*, and measures `Turn`/`Stand` FP anatomy + `k=2` persistence trade-offs (`63.68 -> 45.30 FA/hr`). |
| **8. Risk–Coverage Benchmarking** | Selective risk $R(f,g)$ vs. coverage $\phi(f,g)$ `[7]`. | Prior FoG evaluations `[2, 5, 6]` rarely benchmark missing-data policies over an identical fixed window denominator alongside selective risk–coverage curves. | Evaluates all policies over an identical `10,599`-window universe (`AURC`, operating coverage %, and selective error), separating counterfactual continuous sweep `AURC` from hard-gate operational collapse (`0.00%` in Markov `Strategy A`). |
| **9. Edge Compute Efficiency** | Low-power Android BLE WBAN `[3]`, compact Keras 1D-CNN (`35 KB`, `8.3 K` params, `60 ms` in `[2]`), mobile TFLite sync `[5]`. | Prior studies rarely separate pure classifier inference time from 24-channel feature extraction latency and host process peak RSS under unified CPU profiling. | Separates NumPy inference, feature extraction, E2E single-window latency, serialized size, and peak RSS (`1728–3152 MB`): `HistGB` achieves `1.889 ms` inference & `0.29 MB`, while showing 24-ch feature extraction prevents `<10 ms` 4-IMU CPU E2E execution (`10.19–22.84 ms`). |

### Summary of Scoped Novelty Boundaries
FoG-Trust builds upon established methods rather than claiming invention of wearable IMU FoG detection `[4]`, multi-position comparisons `[1, 2, 6]`, leakage-controlled LOSO or XAI `[2, 5, 6]`, single-sensor fallback `[5]`, selective classification `[7]`, or sigmoid/ECE calibration `[8, 9]`. Its specific contribution is the **leakage-controlled, fixed-universe empirical synthesis** of quality-aware abstention and 7-tier multi-IMU routing across both observed macro-outages and correlated BLE dropout stress (`CE-29`, `CE-32`).

---

## 4. Verified BibTeX Register (`Refs [1]–[9]`)

```bibtex
@article{borzi2026fogstar,
  title   = {A multi-level annotated sensor dataset of gait freezing manifestations and severity in Parkinson's disease},
  author  = {Borz{\`\i}, Luigi and Demrozi, Florenc and Bacchin, Ruggero Angelo and Turetta, Cristian and Tebaldi, Michele and Sigcha, Luis and Zolfaghari, Samaneh and Rinaldi, Domiziana and Fazzina, Giuliana and Balestro, Giulio and Picelli, Alessandro and Pravadelli, Graziano and Olmo, Gabriella and Tamburin, Stefano and Lopiano, Leonardo and Artusi, Carlo Alberto},
  journal = {Scientific Data},
  volume  = {13},
  number  = {1},
  pages   = {305},
  year    = {2026},
  doi     = {10.1038/s41597-026-06645-1}
}

@article{borzi2025freezing,
  title   = {Freezing of gait detection: The effect of sensor type, position, activities, datasets, and machine learning model},
  author  = {Borz{\`\i}, Luigi and Demrozi, Florenc and Bacchin, R. A. and Turetta, Cristian and Sigcha, Luis and Rinaldi, Domiziana and Fazzina, Giuliana and Balestro, Giulio and Picelli, Alessandro and Pravadelli, Graziano and Olmo, Gabriella and Tamburin, Stefano and Lopiano, Leonardo and Artusi, Carlo Alberto},
  journal = {Journal of Parkinson's Disease},
  volume  = {15},
  number  = {1},
  pages   = {163--181},
  year    = {2025},
  doi     = {10.1177/1877718X241302766}
}

@article{demrozi2023wban,
  title   = {A Low-Cost Wireless Body Area Network for Human Activity Recognition in Healthy Life and Medical Applications},
  author  = {Demrozi, Florenc and Turetta, Cristian and Kindt, Philipp H. and Chiarani, Fabio and Bacchin, Ruggero Angelo and Val{\`e}, Nicola and Pascucci, Francesco and Cesari, Paola and Smania, Nicola and Tamburin, Stefano and Pravadelli, Graziano},
  journal = {IEEE Transactions on Emerging Topics in Computing},
  volume  = {11},
  number  = {4},
  pages   = {839--850},
  year    = {2023},
  doi     = {10.1109/TETC.2023.3274189}
}

@article{bachlin2010wearable,
  title   = {Wearable Assistant for Parkinson's Disease Patients With the Freezing of Gait Symptom},
  author  = {B{\"a}chlin, Marc and Plotnik, Meir and Roggen, Daniel and Maidan, Inbal and Hausdorff, Jeffrey M. and Giladi, Nir and Tr{\"o}ster, Gerhard},
  journal = {IEEE Transactions on Information Technology in Biomedicine},
  volume  = {14},
  number  = {2},
  pages   = {436--446},
  year    = {2010},
  doi     = {10.1109/TITB.2009.2036165}
}

@inproceedings{soumma2025fogsense,
  title     = {Freezing of Gait Detection Using Gramian Angular Fields and Federated Learning from Wearable Sensors},
  author    = {Soumma, Shovito Barua and Alam, S M Raihanul and Rahman, Rudmila and Mahi, Umme Niraj and Mamun, Abdullah and Mostafavi, Sayyed Mostafa and Ghasemzadeh, Hassan},
  booktitle = {2025 47th Annual International Conference of the IEEE Engineering in Medicine and Biology Society (EMBC)},
  pages     = {1--7},
  year      = {2025},
  doi       = {10.1109/EMBC58623.2025.11254302},
  note      = {PMID: 41336735; arXiv:2411.11764}
}

@article{cheng2026explainable,
  title   = {Explainable deep learning for freezing-of-gait detection from wearable accelerometry: a leakage-controlled cross-dataset external validation study},
  author  = {Cheng, Qiufeng and Zhang, Guifeng and Wang, Fengyun and Zhang, Jingjing},
  journal = {Scientific Reports},
  year    = {2026},
  doi     = {10.1038/s41598-026-81436-7},
  note    = {Early Access Accepted Manuscript Preview, published online 23 Nov 2026; volume/article number pending Version of Record}
}

@inproceedings{geifman2017selective,
  title     = {Selective Classification for Deep Neural Networks},
  author    = {Geifman, Yonatan and El-Yaniv, Ran},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  editor    = {I. Guyon and U. Von Luxburg and S. Bengio and H. Wallach and R. Fergus and S. Vishwanathan and R. Garnett},
  volume    = {30},
  pages     = {4878--4887},
  year      = {2017},
  publisher = {Curran Associates, Inc.},
  url       = {https://proceedings.neurips.cc/paper_files/paper/2017/file/4a8423d5e91fda00bb7e46540e2b0cf1-Paper.pdf}
}

@incollection{platt2000probabilities,
  title     = {Probabilities for {SV} Machines},
  author    = {Platt, John C.},
  booktitle = {Advances in Large-Margin Classifiers},
  editor    = {Smola, Alexander J. and Bartlett, Peter L. and Sch{\"o}lkopf, Bernhard and Schuurmans, Dale},
  pages     = {61--74},
  year      = {2000},
  publisher = {The MIT Press},
  isbn      = {9780262194488},
  doi       = {10.7551/mitpress/1113.003.0008},
  note      = {Precursor 1999 manuscript circulated as "Probabilistic Outputs for Support Vector Machines and Comparisons to Regularized Likelihood Methods"}
}

@inproceedings{guo2017calibration,
  title     = {On Calibration of Modern Neural Networks},
  author    = {Guo, Chuan and Pleiss, Geoff and Sun, Yu and Weinberger, Kilian Q.},
  booktitle = {Proceedings of the 34th International Conference on Machine Learning (ICML)},
  editor    = {Precup, Doina and Teh, Yee Whye},
  series    = {Proceedings of Machine Learning Research},
  volume    = {70},
  pages     = {1321--1330},
  year      = {2017},
  publisher = {PMLR},
  url       = {https://proceedings.mlr.press/v70/guo17a.html}
}
```
