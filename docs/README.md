# FoG-Trust Documentation

This directory contains the research reports, dataset documentation, methodological specifications, reproducibility registries, and visual assets for **FoG-Trust** (`v1.0.0`).

---

## Core Documents

| Document | Purpose |
|---|---|
| [research_summary.md](research_summary.md) · [PDF](pdf/research_summary.pdf) | Concise one-page technical summary of problem, protocol, empirical results, and limitations |
| [research_report.md](research_report.md) · [PDF](pdf/research_report.pdf) | Complete experimental report (15 pages in PDF): audit, 22-subject LOSO benchmarks, stress tests, attribution, and statistical comparisons |
| [dataset_card.md](dataset_card.md) | `FoG-STAR` dataset attribution (Zenodo `17838806`, CC BY 4.0), integrity checksums, schema, and known limitations |
| [data_audit_report.md](data_audit_report.md) | Empirical timestamp, missingness, macro-outage, and cross-node $\phi$ correlation audit across all 22 participants |
| [methodology.md](methodology.md) | Research questions (`RQ1–RQ4`), leakage-controlled LOSO protocol, quality scoring, 2D Trust Gate, 7-tier routing, and 3-state event engine |
| [related_work.md](related_work.md) | Structured literature review (`Refs [1]–[9]`), nine-theme synthesis, focused contributions, and BibTeX register |
| [limitations.md](limitations.md) | Methodological threats to validity (Internal, External, Construct, Statistical Conclusion) and non-clinical scope boundaries |
| [demo_guide.md](demo_guide.md) | Step-by-step walkthrough for launching and demonstrating the 7-page local Streamlit workbench |

---

## Supporting Technical Documentation (`supporting/`)

| Document | Purpose |
|---|---|
| [supporting/experiment_registry.md](supporting/experiment_registry.md) | Complete provenance, hyperparameters, model sizes, single-window CPU latency, and memory table for all `19` LOSO runs |
| [supporting/evidence_traceability.md](supporting/evidence_traceability.md) | Traceability table (`CE-01`–`CE-35`) mapping supported, partially supported, unsupported, and untested claims to source files |
| [supporting/architecture.md](supporting/architecture.md) | Modular software architecture (`src/fogtrust/`) and reliability engineering design choices |
| [supporting/workbench_and_artifact_guide.md](supporting/workbench_and_artifact_guide.md) | 7-page Streamlit workbench specification, Git/Release/Zenodo artifact layout, and verification status |
| [supporting/release_notes_v1.0.0.md](supporting/release_notes_v1.0.0.md) | `v1.0.0` release highlights, binary archive SHA-256 checksums, reproducibility steps, and provenance notes |

---

## Visual Assets & Standalone PDFs

- **Standalone PDFs:** [pdf/research_summary.pdf](pdf/research_summary.pdf) (`1` page) · [pdf/research_report.pdf](pdf/research_report.pdf)
- **Publication Figures (`figures/`):** [fig1_episode_replay_case_study.png](figures/fig1_episode_replay_case_study.png) · [fig2_risk_coverage_aurc.png](figures/fig2_risk_coverage_aurc.png) · [fig3_ble_failure_anatomy.png](figures/fig3_ble_failure_anatomy.png) · [fig4_outage_rescue_and_efficiency.png](figures/fig4_outage_rescue_and_efficiency.png)
- **Workbench Screenshots (`screenshots/`):** [ui_overview.png](screenshots/ui_overview.png) · [ui_episode_replay.png](screenshots/ui_episode_replay.png) · [ui_report_export.png](screenshots/ui_report_export.png)
