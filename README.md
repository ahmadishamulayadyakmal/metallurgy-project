# Computational Metallurgy Case Studies

An open-source, verification-driven engineering project applying **machine learning, modern Fortran numerical solvers, CALPHAD thermodynamics, phase-field modeling, and multiphase CFD** to practical industrial metallurgy challenges.

---

## What This Project Is For

Modern steelmaking and alloy design rely on predictive models across multiple length scales—from alloy composition and solidification physics to surface defect inspection and heat-treatment optimization. In practice, however, industrial and academic models often suffer from **unreproducible pipelines, unverified physics solvers, data leakage, and unquantified uncertainty**.

This project addresses that gap through **12 self-contained, open-data engineering case studies** organized along the Integrated Computational Materials Engineering (ICME) workflow:

1. **Reproducibility & Data Governance (C01–C02):** Deterministic ML pipelines, SHA-256 data provenance, leakage-safe nested cross-validation, and schema/unit quality gates.
2. **Numerical Physics Solvers (C03, C07–C09):** Verified Fortran solidification solvers, macrosegregation CFD, phase-field grain growth, and LPBF melt-pool modeling.
3. **Materials Informatics & Computer Vision (C04–C06):** Alloy composition screening, steelmaking soft sensors with uncertainty quantification, and automated surface defect segmentation.
4. **Inverse Design, ICME & Evidence Audit (C10–C12):** Quench-distortion optimization, hydrogen-assisted fatigue ICME chains, and full cross-repository evidence auditing.

> **Open-Data & Scientific Integrity Policy:** No proprietary or plant data are stored or used in this project. Every reported number is either **independently computed from pinned open datasets** with full provenance and uncertainty estimates, or **explicitly labelled as external literature** with DOI citations.

---

## Case Studies Overview

| Case | Repository | Status | Engineering Question | Core Methods |
|---|---|---|---|---|
| **C01** | [**reproducible-steel-models**](https://github.com/ahmadishamulayadyakmal/reproducible-steel-models) | **Completed** | Can published steel-property ML scores be reproduced and trusted? | Nested-CV ExtraTrees, cross-conformal 90% intervals, SHA-256 provenance, cross-OS CI |
| **C02** | [**steel-data-quality-gate**](https://github.com/ahmadishamulayadyakmal/steel-data-quality-gate) | **Completed** | How do inconsistent units, duplicates, and label noise degrade mill QA classifiers? | 64-rule `pandera` data lake (`37,293` rows), `pint` normalization, Confident Learning |
| **C03** | [verified-cast-solidification](https://github.com/ahmadishamulayadyakmal/verified-cast-solidification) | **Implemented** | Is a solidification solver verified against analytical and benchmark solutions? | Modern Fortran FVM, enthalpy–porosity method, Grid Convergence Index (GCI) |
| **C04** | [alloy-screening-benchmark](https://github.com/ahmadishamulayadyakmal/alloy-screening-benchmark) | **Implemented** | How should candidate alloy compositions be ranked before a trial heat? | Official MatBench folds, composition descriptors, uncertainty quantification |
| **C05** | [steelmaking-soft-sensors](https://github.com/ahmadishamulayadyakmal/steelmaking-soft-sensors) | **Implemented** | Can endpoint and fatigue properties be predicted without online sensors? | Time-aware ML, thermodynamic features, conformal prediction |
| **C06** | [steel-defect-segmentation](https://github.com/ahmadishamulayadyakmal/steel-defect-segmentation) | **Implemented** | How reliably can surface defects be segmented from open mill imagery? | Computer vision segmentation on open NEU-DET / Severstal datasets |
| **C07** | [casting-segregation-cfd](https://github.com/ahmadishamulayadyakmal/casting-segregation-cfd) | **Implemented** | Where does macrosegregation form in a cast strand or ingot? | Multiphase CFD, solute transport, solidification benchmarks |
| **C08** | [phase-field-grain-growth](https://github.com/ahmadishamulayadyakmal/phase-field-grain-growth) | **Implemented** | How does grain microstructure evolve under a specified thermal history? | Phase-field modeling, grain-growth kinetics verification |
| **C09** | [lpbf-keyhole-digital-twin](https://github.com/ahmadishamulayadyakmal/lpbf-keyhole-digital-twin) | **Implemented** | Which VED process window rejects porous LPBF builds, and does a complex model beat a one-parameter rule? | Measured AlNiCo 8 porosity, grouped holdouts, Rosenthal PDE check |
| **C10** | [quench-distortion-optimizer](https://github.com/ahmadishamulayadyakmal/quench-distortion-optimizer) | **Implemented** | Which quench schedule minimizes distortion without cracking? | Inverse design, JMAK / martensite kinetics, multi-objective optimization |
| **C11** | [hydrogen-fatigue-icme](https://github.com/ahmadishamulayadyakmal/hydrogen-fatigue-icme) | **Implemented** | How do alloy composition and processing govern hydrogen-assisted fatigue? | Multiscale ICME chain, public fatigue datasets, ML surrogate |
| **C12** | [metallurgy-evidence-audit](https://github.com/ahmadishamulayadyakmal/metallurgy-evidence-audit) | **Implemented** | Which case-study metrics are independently reproduced vs. external literature? | Cross-repo evidence audit, BibTeX verification, clean-checkout reproduction |

---

## Featured Completed Case: C01 (`reproducible-steel-models`)

Case 01 is a complete, end-to-end reference implementation demonstrating the verification standard used across the case studies:

- **UCI Steel Plates Faults (5 stratified seeds, 7-class mutually exclusive):** Soft-voting `ExtraTrees + GradientBoosting` ensemble reaches **0.8185 ± 0.0066** accuracy and **0.8319 ± 0.0119** macro F1 (+6.99 pp over multi-label Nested ExtraTrees).
- **MatBench `matbench_steels` (5 official folds):** Inner-CV Hybrid Composition + Metallurgical-Descriptor ExtraTrees reaches **77.47 ± 7.46 MPa MAE** and **$R^2 = 0.8588 \pm 0.0404$**, clearing the adoption gate ($\ge 50\%$ MAE reduction vs. train-mean on every fold and mean $R^2 \ge 0.70$).
- **Adaptive Uncertainty Quantification:** Locally-weighted 90% cross-conformal prediction intervals calibrated strictly on training folds achieve **90.42% ± 5.65%** empirical coverage with a **298.4 MPa** median full width (23.3% tighter than constant-width conformal bands).
- **Publication-Style Outputs:** Three deterministic Springer-journal-style SVG figures (`Table 1` scorecard, `Fig. 1` 4-panel comparison, and `Fig. 2` parity + residual calibration + 7×7 confusion matrix) generated directly from committed `results/metrics.json`.

### Quick Start (Reproduce Case 01)

```bash
git clone https://github.com/ahmadishamulayadyakmal/reproducible-steel-models.git
cd reproducible-steel-models
micromamba create -f environment.yml && micromamba activate metallurgy-portfolio
python -m pip install --no-deps -e .
python -m metalkit.cli report --metrics results/metrics.json
python -m pytest
```

---

## Featured Completed Case: C02 (`steel-data-quality-gate`)

Case 02 implements `steelgate` (`v0.7.0`), a multi-database, schema-enforced data quality gate governing **37,293 real records** across three open metallurgy databases (`D01`, `D04`, `D09`) with **64 Pandera & physics rules**:

- **Real Raw-Data Audits (`D01`, `D04`, `D09`):** `D01` (`1,941` plates, 38 rules) detects 2 real luminosity anomalies (`rows 518 & 591`); `D04` (`312` MatBench alloys, 12 rules) detects 6 raw formula-sum deviations (`M12`); `D09` (`35,040` 15-min plant energy rows, 14 rules) verifies 100% AC power-factor conservation (`<= 0.005%`) and flags out-of-order `00:00` timestamps.
- **`pint` Multi-Unit & $\Sigma = 100\%$ Alloy Verification:** 13 round-trips (length, stress, temperature, energy) and 4 steel `wt% <-> at%` stoichiometry checks pass within `1.71e-13` absolute error.
- **Multi-Database Before/After Recovery & Leakage Audits:** On `D01`, the 5-stage gate (`Pint` + repair/38 rules + dedup + Confident Learning + `ET+HGB` ensemble) improves accuracy from `0.7474` (uncleaned ET) to **`0.7856 ± 0.0110`** (**+3.82 pp**) with `0/5` seeds leakage and exposes a **+5.32 pp** R09 mill-campaign CV inflation gap. On `D04` (5 official MatBench folds), MAE drops from `452.20` to **`82.14 ± 10.16 MPa`** (**-81.8%**); on `D09` (chronological 80/20), MAE drops from `2,875.59` to **`5.10 kWh`** (**-99.8%**).

---

## How Every Case Repository Is Structured

Each case repository follows a consistent scientific software layout:
- `README.md` — Engineering problem, open data policy, headline results, and claim boundaries.
- `data/SOURCES.md` — Pinned open-dataset URLs, licences, and SHA-256 checksums.
- `docs/results.md`, `docs/model_card.md`, `docs/vv_template.md` — Verification, validation, and model documentation.
- `.github/workflows/ci.yml` — Automated test suite on `ubuntu-latest` (Python 3.11); Windows is not currently covered.

## License

MIT License — see [`LICENSE`](LICENSE).
