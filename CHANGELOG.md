# Changelog

All notable milestones for **FoG-Trust** are documented below. Core scientific modules (`src/fogtrust/`), `configs/default.yaml`, and experimental outputs (`results/`) remain anchored at the verified scientific baseline (`540e5a4`), and this public repository release originates from verified baseline commit `d097d3a2e9c88f850cc885f384dd8ee85de231e9`.

## [1.0.0] — 2026-12-10

### Experimental Baseline (`540e5a4`)
- **FoG-STAR Empirical Audit (`data_audit.json`):** Verified `329,027 × 31` `sensor_data.csv` (`seconds` @ `60.0 Hz`, SHA-256 `888875133fef386affddd0a5864f122d527d8d7bc588a69905cc0871bef53477`), `177` contiguous multi-second `NaN` macro-outages (`10.52–77.62 s`), and `ankleL–back` failure coupling ($\phi = 0.480$ vs. independent `wrist` $\phi = -0.041$).
- **22-Subject LOSO Matrix (`19` runs, `54` strategy rows):** Executed leakage-controlled evaluation across `Dummy`, `LogisticRegression`, `RandomForest`, `HistGB`, 7-tier hierarchical sensor-subset fallback (`C` / `C+D`), single-position ablations, single-ankle gyroscope reference, `EXP-R3` sensitivity sweeps, correlated Markov bursts (`100–1000 ms`), and fold-isolated empirical dropout replay.
- **Verification & Consistency Sign-Off:** Verified scientific baseline (`44` baseline automated tests; expanded to `50` tests in `v1.0.0`) with frozen narrative consistency checks in `scripts/generate_research_summary.py`, claim traceability (`docs/supporting/evidence_traceability.md`), and methodological threats (`docs/limitations.md`).

### Workbench Parity & Verification Plan
- Aligned `app/pages/3_Model_Lab.py` (`hist_gb`, `minimum_usable_channels=6`, full `ModelConfig`/`EventEvalConfig` config pass-through).
- Fixed `app/pages/5_Reliability_Results.py` Track 2 Episode Replay to render `tier_quality_score` for hierarchical runs and display each subject's fold-tuned `quality_threshold`.
- Added Streamlit `AppTest` parity checks (`tests/test_ui_imports.py`) and documented UI acceptance checks (`docs/supporting/workbench_and_artifact_guide.md`).

### GitHub Packaging & Reproducibility
- Configured `.gitignore` to track all `139` lightweight results/metrics/audit/HTML files (`~3.1 MB`) directly in Git while shipping the `169.25 MB` `window_predictions.csv` bundle via GitHub Releases.
- Added graceful missing-`window_predictions.csv` handling to `app/pages/5_Reliability_Results.py`, updated `README.md`, and created `scripts/package_release_artifacts.py` + `results/v1_release_manifest.json` + `tests/test_packaging.py`.

### Visual Assets, PDFs & Literature Refinement
- Generated 4 high-DPI Plotly figures (`docs/figures/fig1..4.png`), live Streamlit UI screenshots (`docs/screenshots/`), standalone PDFs (`docs/pdf/research_summary.pdf` [1 page], `docs/pdf/research_report.pdf`), and `docs/demo_guide.md`.
- Verified primary literature sources (`docs/related_work.md`, Refs `[1]–[9]`), structured claim traceability (`docs/supporting/evidence_traceability.md`), and validity threats (`docs/limitations.md`).

### Release Freeze & Documentation Organization (`v1.0.0`)
- Aligned package/citation metadata (`pyproject.toml`, `CITATION.cff`) to `1.0.0`, added `CHANGELOG.md` and `docs/supporting/release_notes_v1.0.0.md`, preserved provenance to original release baseline commit `d097d3a2e9c88f850cc885f384dd8ee85de231e9`, and consolidated public documentation into `docs/` (`8` core documents, `docs/supporting/`, and rebuilt `docs/pdf/` deliverables).
