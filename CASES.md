# Industrial Case Portfolio — Master Plan

> Version 2.0 · 24 November 2026 · **case-driven revision** · supersedes the
> tool-first framing of `GRAND_PLAN.md` §7 for *project structure*.
> Authoritative for: what each repository delivers, which industrial problem it
> solves, which data and journals it uses, and how claims are worded.
> `GRAND_PLAN.md` remains authoritative for **methods, V&V and engineering
> standards**; `WEEKLY_PLAN.md` for the **weekly cadence**; `YEAR2_PLAN.md` for
> the **Year 2 case cards**; `JOURNALS.md` for the **manual journal download list**.
> All artefacts are in **English**.

---

## 0. What changed in this revision

| Before (v1.x) | Now (v2.0) |
|---|---|
| Year 1 = build tools (repos, schemas, solvers); Year 2 = apply them to industrial cases | **Every project is an industrial case from week 1.** Tools are built *in order to solve the case*, not as standalone demos |
| 12 repositories named after tools / epics | 12 repositories kept (no destructive rename), each now owning **one flagship industrial case** |
| Some cases assumed plant measurements | **No plant data at all.** Only open datasets and credible peer-reviewed journals; explicit evidence levels and claim language |
| References listed mainly in the grand plan | **Every project README has a `## Journal references` section** with IDs, DOIs and what each reference validates |
| One scattered BibTeX with 4 entries | Full `JOURNALS.md` download list + complete `papers/references.bib` |

### Why this is stronger for a portfolio

A reviewer should be able to open any repository and read, in the first screen:

> "Here is a real problem a steel plant / foundry / AM shop has. Here is the
> published evidence for it. Here is the open data I used because I cannot get
> plant data. Here is the tool chain I applied. Here is my measured result, with
> error bars, and here is exactly what I am **not** claiming."

That is the whole point of the revision. A solver repository that only says
"I implemented enthalpy–porosity" is a homework exercise; a repository that says
"I reproduced the Voller–Prakash solidification benchmark to predict shrinkage in
a cast strand, with MMS and GCI, and here is where my model stops being valid" is
an engineering case study.

---

## 1. Data policy — no plant data (non-negotiable)

The author **cannot supply factory/plant data**. Therefore every case must run on
one of two evidence levels. Level C is forbidden in this portfolio.

| Level | Meaning | What may be claimed |
|---|---|---|
| **A** | A public dataset, public benchmark, or public code+data is used | We report **our own numbers** with our own error bars and checksums |
| **B** | A credible journal documents plant measurements, but the raw data are not public | We reproduce the **method** on an open surrogate or on digitised published figures; journal numbers are quoted as **external literature only**. We must **never** claim our model was validated on plant data |
| **C** | No accessible data or measurement | Not used. No performance claim. |

Rules derived from this:

1. Every case has a `data/SOURCES.md` entry and an evidence level **before** any
   figure is generated.
2. Every B case must contain this sentence, filled in, in its case report and
   README:

   > "The plant numbers quoted here are from [citation] and were **not**
   > independently reproduced. Our model was exercised on [open surrogate /
   > digitised figure]; our result is [number], comparable in **method only**, not
   > in plant validation."

3. Digitised figures: record digitisation uncertainty separately from model
   error. Never fold one into the other.
4. Synthetic / surrogate data must be labelled synthetic in `data/SOURCES.md`
   **and** in every figure caption.
5. No API keys, no raw Kaggle images, no licensed database dumps are committed.

### Why open data + journals is enough

Peer-reviewed journals supply three things a portfolio needs: a **real problem
statement**, a **benchmark or ground truth** (even if only as a published figure),
and **citable numbers** for external comparison. Open datasets supply the
reproducible half. Together they let the work be honest and fully reproducible by
a third party — which is more valuable to a hiring reviewer than an unverifiable
"industry collaboration" claim.

---

## 2. Tool-interest stack (what solves the cases)

These are the skills the portfolio exists to demonstrate. Each case uses a
subset; §6 shows the coverage matrix.

| Group | Tools |
|---|---|
| Data engineering | Python 3.11, pandas, `pandera` schemas, `pint` units, YAML `case.yml`, SHA-256 checksums, `metalkit` |
| Machine learning | scikit-learn, XGBoost, Random Forest, PyTorch, LSTM, CNN-LSTM, PINN surrogates, official train/test splits, MLflow |
| Interpretability & uncertainty | SHAP, conformal prediction, calibration plots, out-of-distribution flags, error-distribution analysis |
| Materials informatics | `pymatgen`, `matminer`, MatBench, Materials Project, `pycalphad` / CALPHAD thermodynamic features |
| Numerical modelling / CFD | **Modern Fortran** (`fpm`, gfortran ≥11), FVM, SIMPLE, enthalpy–porosity, Darcy mushy zone, solute transport, MPI, OpenMP |
| Verification & validation | MMS order-of-accuracy, GCI, analytical Stefan / Rosenthal solutions, cross-code comparison (OpenFOAM / PRISMS-PF), ASME V&V 20 / Oberkampf–Roy |
| Microstructure | phase-field, JMAK and Koistinen–Marburger kinetics, Hall–Petch constraint, Oyane damage |
| Reproducible engineering | `pixi` / conda-forge, Docker, GitHub Actions (Ubuntu + Windows), `justfile`, pre-commit, `CITATION.cff`, Zenodo DOI |

---

## 3. Case map — 12 cases, 12 repositories, 2 years

Year 1 delivers one case per repository. Year 2 delivers **12 further industrial
cases** (`Y2-C01` … `Y2-C12` in `YEAR2_PLAN.md`) that reuse the same repositories
at higher fidelity. Case IDs `C01`–`C12` below are **Year 1** IDs.

| Case | Repository (folder) | Suggested GitHub repo | Industrial problem | Y1 weeks | Y2 weeks | Evidence | Tool focus |
|---|---|---|---|---|---|---|---|
| C01 | `e01-infra-toolchain` | `metallurgy-infra-toolchain` | Published steel-property ML results that do not reproduce across environments | W01–W04 | W53–W56 | A | reproducibility, CI, provenance, `metalkit` |
| C02 | `e02-data-lake-quality-gate` | `metallurgy-data-lake` | Faulty / inconsistent quality-inspection records in a steel plate mill | W05–W08 | W57–W60 | A | data quality, schemas, units, anomaly detection |
| C03 | `e03-fortran-solver-core` | `metallurgy-fortran-solver` | Shrinkage and hot tearing in a continuously cast steel strand | W09–W12 | W61–W64 | A | modern Fortran, enthalpy–porosity, MMS, Stefan |
| C04 | `e04-matbench-benchmark` | `metallurgy-matbench` | Screening alloy compositions before expensive lab trials | W14–W17 | W66–W69 | A | materials informatics, RF/XGBoost, official splits |
| C05 | `e05-calphad-mechanical-properties` | `metallurgy-calphad-ml` | BOF endpoint control, blast-furnace silicon, EAF slag foaming, steel fatigue | W18–W21 | W70–W73 | A + B | hybrid physics+ML, LSTM, SHAP, conformal UQ, CALPHAD |
| C06 | `e06-steel-defect-cv` | `metallurgy-defect-cv` | Surface-defect detection on a hot-rolling production line | W22–W25 | W74–W77 | A | U-Net/FPN, per-class Dice, inference timing |
| C07 | `e07-cfd-macrosegregation` | `metallurgy-cfd-macrosegregation` | Centre segregation and inclusion bands in slab casting and a 231 t ingot | W27–W30 | W79–W82 | A + B | 2D FVM/SIMPLE, MPI, GCI, cross-code |
| C08 | `e08-phase-field-microstructure` | `metallurgy-phase-field` | Grain morphology / dendrite control in weld and AM microstructures | W31–W34 | W83–W86 | A | phase-field, PRISMS-PF comparison, coupling |
| C09 | `e09-lpbf-melt-pool-am-bench` | `metallurgy-lpbf-am-bench` | Keyhole porosity and in-situ defect detection in LPBF IN718 | W35–W38 | W87–W90 | A | Fortran FVM, Rosenthal check, PINN, CNN-LSTM, AM-Bench |
| C10 | `e10-heat-treatment-inverse-design` | `metallurgy-heat-treatment` | Quench distortion and cracking of large forgings and tool steel | W40–W43 | W92–W95 | A + B | FEM thermal–metallurgical, Oyane damage, surrogate |
| C11 | `e11-icme-end-to-end` | `metallurgy-icme-pipeline` | Hydrogen-assisted fatigue of API 5L pipelines reused for H₂ | W44–W47 | W96–W99 | A | ANN vs RF, interpolation test, ICME DAG, provenance |
| C12 | `e12-release-paper-portfolio` | `metallurgy-portfolio-site` | Cross-case evidence audit, DOI release and public case compendium | W48–W51 | W100–W103 | A | Zenodo DOI, BibTeX, V&V audit, portfolio site |

**Review / slip weeks:** W13, W26, W39, W52 (Year 1) and W65, W78, W91, W104
(Year 2). Twelve four-week cases + four review weeks = 52 weeks per year.

### Why the repository names stayed

Folder names are tool-oriented homes, not case titles. This is deliberate: a
repository named `metallurgy-fortran-solver` can contain the solver **and** the
industrial case it solves, and it keeps the dependency graph readable (`E07`
depends on `E03`). Renaming 12 prepared folders would break `REPOSITORIES.md`,
the push checklist and the existing `w01`–`w04` history without adding value —
the case is expressed in each README, not in the folder name. If case-oriented
GitHub names are preferred later, `REPOSITORIES.md` lists the exact rename point.

---

## 4. Case cards (Year 1)

Each card is the specification for one repository's README and its case report.

---

### C01 · Reproducibility of published steel-property models — W01–W04

**Repository:** `e01-infra-toolchain` · **Evidence: A** ·
**References:** R07, R08, R31, Y2R12, D01.

**Industrial problem.** Steel producers and research groups publish ML models for
mechanical properties with strong R² values, but downstream teams cannot
reproduce them: different splits, undocumented preprocessing, unpinned library
versions, and no seed control. A quality lab that adopts such a model risks
making release decisions on an unreproducible number.

**Why it happens.** No locked environment, no provenance manifest, no official
split, and no environment-independent regression test.

**Data (open, no plant data).** UCI Steel Plates Faults (D01) and MatBench
`matbench_steels` (R08). Both public, with fixed versions and checksums.

**Tool chain.** `pixi` / conda-forge + Docker → `metalkit` ingestion → pinned
scikit-learn / XGBoost baseline → MLflow run tracking → GitHub Actions on Ubuntu
and Windows → SHA-256 provenance manifest → `CITATION.cff`.

**What each reference validates.**
- R07 (Ward 2018, matminer) — featurization API and version pinning.
- R08 (Dunn 2020, MatBench) — official splits and the honest baseline comparator.
- Y2R12 (Agrawal 2014) — the fatigue dataset whose published R² is used as the
  external, non-reproduced literature number.
- R31 (Oberkampf & Roy 2010) — the V&V language used in the audit report.
- D01 — UCI Steel Plates Faults, the open regression/QC dataset.

**Deliverables.** `metalkit` CLI + pytest suite; `libthermo` Fortran kernel with
its first unit test; locked `pixi.toml`, `environment.yml`, `Dockerfile`; CI
matrix; `docs/vv_template.md`; `docs/model_card.md`; sprint notes `w01`–`w04`;
a one-page reproducibility audit showing which published numbers reproduce.

**Validation.** Same commit, two operating systems, identical metrics to 4
decimal places; `git archive w04` clean-state reproduction; explicit list of
published numbers that could **not** be reproduced.

**Acceptance.** `pixi run test` green; provenance manifest lists dataset checksums;
audit report distinguishes reproduced vs external numbers.

---

### C02 · Data-quality failures in a steel plate mill — W05–W08

**Repository:** `e02-data-lake-quality-gate` · **Evidence: A** ·
**References:** R07, R09, Y2R12, D01, D02.

**Industrial problem.** A plate mill's inspection database mixes seven fault
classes with inconsistent units, missing values, duplicate plates and mislabelled
records. A classifier trained on it learns label noise and passes QA while
misclassifying in production.

**Why it happens.** No schema contract at ingestion, no unit normalisation, no
lineage, no drift check.

**Data (open, no plant data).** UCI Steel Plates Faults (D01: 1,941 plates, 27
features, 7 fault types) and NEU-DET surface-defect images (D02) as an open
stand-in for mill camera data. No plant database is used.

**Tool chain.** `pandera` schemas → `pint` unit conversion → duplicate/leakage
detection → checksum manifest → HTML quality report → `data/SOURCES.md` →
`metalkit` typed loaders.

**What each reference validates.**
- R09 (Xiong 2020) — steel feature families and the danger of leakage from
  processing parameters.
- R07 — matminer composition featurization for the extension.
- Y2R12 — error-modality warning that motivates the quality gate.
- D01, D02 — provenance and licensing of the open datasets.

**Deliverables.** 20+ schema rules; unit round-trip tests; anomaly report;
before/after model score showing the effect of cleaning; `data/catalog.yml`.

**Validation.** 100% of rows pass schema; unit conversions round-trip; no train/
test leakage; all dataset licences recorded.

**Acceptance.** A deliberately corrupted copy of D01 is rejected by the gate with
a readable error report.

---

### C03 · Shrinkage and hot tearing in a continuously cast strand — W09–W12

**Repository:** `e03-fortran-solver-core` · **Evidence: A** ·
**References:** R16, R17, R19, R20, R31.

**Industrial problem.** As a steel strand solidifies, the mushy zone resists
feeding; shrinkage porosity and hot tearing appear near the shell. Operators need
a fast, verified model of shell growth and front position, not a black box.

**Why it happens.** Latent-heat release, Darcy drag in the mushy zone, and
convection interact; a fixed-grid method must handle a moving phase boundary.

**Data (open, no plant data).** The Voller & Prakash (1987) fixed-grid
benchmark (R16) — a published numerical benchmark, fully reproducible from the
paper — plus the analytical Stefan solution for a 1D phase-change front. No plant
measurements are needed.

**Tool chain.** Modern Fortran (`fpm`, gfortran) → `libthermo` → enthalpy–porosity
with Darcy source → source-term linearisation (R19) → FVM/SIMPLE discretisation
(R20) → HDF5 output → MMS order-of-accuracy → GCI → Stefan front check.

**What each reference validates.**
- R16 — **main benchmark**: enthalpy–porosity formulation and benchmark fields.
- R17 — continuum model for coupled momentum/heat/species transport.
- R19 — source-based linearisation for iteration stability.
- R20 — FVM and SIMPLE discretisation.
- R31 — MMS/GCI reporting standard.

**Deliverables.** 1D/2D solver, `case.yml`, MMS report, Stefan verification
report, GCI table, `fpm test` suite, module README.

**Validation.** MMS observed order ≥ 2; Stefan front-position error < 1%; energy
conservation < 0.5%; GCI reported with apparent order.

**Acceptance.** All three verification tests pass from one command; solver
limitations (binary alloy, no turbulence, no stress) stated in the README.

---

### C04 · Composition screening before lab trials — W14–W17

**Repository:** `e04-matbench-benchmark` · **Evidence: A** ·
**References:** R02, R04, R05, R06, R07, R08, D04.

**Industrial problem.** Every trial heat costs time and material. A plant needs to
rank candidate compositions by predicted property **before** melting, and needs
to know how much to trust that ranking.

**Why it happens.** Small, heterogeneous materials datasets make it easy to
overfit with a random split; without an official benchmark, scores are not
comparable.

**Data (open, no plant data).** MatBench v0.1 (R08, 13 tasks, official folds) and
Materials Project (R02, CC BY 4.0, academic use only). No proprietary alloy
database.

**Tool chain.** `pymatgen` / `matminer` featurization → RF and XGBoost baselines →
Automatminer reference (R08) → official 5-fold CV → MLflow → SHAP → model card.

**What each reference validates.**
- R08 — official splits, Automatminer comparator, leaderboard framing.
- R02 — Materials Project data provenance and mandatory citation.
- R04, R05 — descriptor and ML-pipeline methodology.
- R06, R07 — `pymatgen` and `matminer` libraries.
- D04 — MatBench download and version pinning.

**Deliverables.** Benchmark harness; score table vs leaderboard; featurization
report; model card; a ranked shortlist of candidate compositions with intervals.

**Validation.** Official folds only; seed recorded; error bars reported; explicit
domain-shift warning (DFT/derived targets ≠ plant heats).

**Acceptance.** At least 3 MatBench tasks reproduce the published baseline within
the stated tolerance; discrepancies documented, not hidden.

---

### C05 · Steelmaking soft sensors and steel fatigue — W18–W21

**Repository:** `e05-calphad-mechanical-properties` · **Evidence: A + B** ·
**References:** R09, R10, R12, R13, Y2R01, Y2R02, Y2R03, Y2R12, D05.

**Industrial problem.** Three real control problems: (i) BOF endpoint
carbon/phosphorus/temperature (Tata Steel, 28,000 heats, Y2R01); (ii) blast-
furnace hot-metal silicon with delayed sampling (Gary Works, Y2R02); (iii) EAF
slag-foaming height, unmeasurable online (Y2R03). Plus fatigue strength of
NIMS steels (Y2R12), where destructive testing is slow and expensive.

**Why it happens.** Delayed or missing online measurements; strong process
nonlinearity; plant data are confidential.

**Data (open + journal).** NIMS MatNavi / Agrawal supplementary data (A, D05),
MatBench steels (A), and **journal-documented** plant results (B) used only as
external literature. Open or documented synthetic surrogates reproduce the
*methods* for the three B control problems.

**Tool chain.** `metalkit` schema → `pycalphad` thermodynamic features (R13) →
hybrid heat/mass-balance + ANN (Y2R01) → leakage-safe time split + XGBoost
(Y2R02) → LSTM + sensitivity pruning (Y2R03) → SHAP (R12) → conformal intervals
→ model card.

**What each reference validates.**
- R09, R10, Y2R12 — fatigue datasets, RF/XGBoost comparators, error-modality
  warning.
- R12 — thermodynamic features + interpretability.
- R13 — `pycalphad` equilibrium features.
- Y2R01 / Y2R02 / Y2R03 — the three industrial control problems and their
  **external, non-reproduced** plant numbers.
- D05 — NIMS / Agrawal dataset provenance.

**Deliverables.** `cases/bof_endpoint/`, `cases/bf_silicon/`,
`cases/eaf_foaming/`, `cases/nims_fatigue/`; calibration plots; SHAP-vs-
metallurgy check; conformal coverage table; four model cards.

**Validation.** Conformal empirical coverage reported; no random split across
time; B-level statement in every B case; 3.7% / 9.77% / 91% / 0.905 / R² > 0.97
appear **only** as cited external literature.

**Acceptance.** Every B case contains the exact §1 disclaimer sentence; A-level
fatigue case reports error modality, not only R².

---

### C06 · Surface-defect detection on a hot-rolling line — W22–W25

**Repository:** `e06-steel-defect-cv` · **Evidence: A** ·
**References:** Y2R11, Y2R14, D02, D03.

**Industrial problem.** Severstal deployed high-frequency cameras on a production
line and needed pixel-level localisation and classification of four surface
defect classes; manual inspection misses faint and small defects (Y2R14).

**Why it happens.** Severe class imbalance, low contrast, thin/small defects, and
real-time throughput constraints.

**Data (open, no plant data).** Kaggle Severstal Steel Defect Detection (D03,
public under competition terms) and NEU-DET (D02). Raw images are **not**
redistributed in the repository.

**Tool chain.** RLE mask decoder → U-Net / FPN baseline (Y2R11) → per-class Dice
→ inference timing on one declared device → error gallery of small/faint defects.

**What each reference validates.**
- Y2R11 — real-time semantic-segmentation methodology and reported Dice as
  external literature.
- Y2R14 — competition data, rules and evaluation metric.
- D02, D03 — provenance and licensing.

**Deliverables.** `cases/severstal_segmentation/`; per-class Dice table;
inference benchmark; error gallery; limitations on class imbalance.

**Validation.** Per-class metrics, not only mean Dice; timing measured on one
declared device; no claim of production-line latency without hardware.

**Acceptance.** At least one failure mode analysed qualitatively; competition
terms recorded in `data/SOURCES.md`.

---

### C07 · Centre segregation and inclusion bands in casting — W27–W30

**Repository:** `e07-cfd-macrosegregation` · **Evidence: A + B** ·
**References:** R16, R17, R18, R21, R31, Y2R04, Y2R05, Y2R06, Y2R16.

**Industrial problem.** Continuously cast slabs show centre inclusion bands found
by ultrasonic testing of rolled plate (Y2R05, Y2R16); a 231 t steel ingot shows
positive segregation in the hot top and negative at the bottom (Y2R06). Both
cause rejected plate and forgings.

**Why it happens.** Solute rejected at the solidification front, buoyancy-driven
flow, and argon-bubble/inclusion capture in the mushy zone.

**Data (open + journal).** Voller–Prakash (R16) and Bennon–Incropera (R17)
benchmarks (A, fully reproducible); published centreline C/S profiles and UT
maps (B, digitised with stated uncertainty).

**Tool chain.** `libthermo` enthalpy–porosity → 2D FVM + SIMPLE (R20) → solute
transport (R17, R18) → Lagrangian particle tracking with capture criterion
(Y2R04, Y2R16) → MPI scaling → GCI → OpenFOAM cross-code comparison →
digitised-profile comparison.

**What each reference validates.**
- R16, R17, R18 — phase-change and two-phase transport formulation.
- R21 — macro-to-microstructure bridge.
- R31 — V&V and GCI reporting.
- Y2R05, Y2R16 — LES inclusion-entrapment models (external plant comparison).
- Y2R06 — 231 t ingot measured profiles (external, digitised).

**Deliverables.** `cases/ingot_231t/`, `cases/cc_inclusions/`; `case.yml`; GCI
table; digitisation note; shell-thickness check; particle-capture map; MPI
scaling plot; cross-code report.

**Validation.** Energy and solute conservation with errors; GCI reported;
digitisation error stated **separately** from model error; UT comparison labelled
external.

**Acceptance.** Positive/negative segregation zones reproduced; B-level
disclaimer present; cross-code difference quantified.

---

### C08 · Grain morphology and dendrite control — W31–W34

**Repository:** `e08-phase-field-microstructure` · **Evidence: A** ·
**References:** R21, R22, R23, R24.

**Industrial problem.** As-cast grain size and dendrite arm spacing set downstream
strength and toughness; weld and AM thermal histories produce microstructures
that a plant cannot afford to trial-and-error.

**Why it happens.** Grain growth and dendrite selection depend nonlinearly on the
thermal gradient and cooling rate supplied by the process-scale model.

**Data (open, no plant data).** PRISMS-PF benchmark cases (R22, open source) and
the analytical grain-growth law `dⁿ − d₀ⁿ = Kt` (R24). Thermal fields are taken
from C07, not from a plant.

**Tool chain.** phase-field (in-house + PRISMS-PF comparison) → coupling from C07
thermal history → grain-growth-law verification → mesh convergence → V&V note.

**What each reference validates.**
- R22 — PRISMS-PF framework and cross-code comparator.
- R23 — phase-field model review.
- R24 — analytical grain-growth law for verification.
- R21 — solidification microstructure bridge.

**Deliverables.** grain-growth and dendrite cases; PRISMS-PF comparison;
coupling report; V&V note; figure set generated by script.

**Validation.** Recovered growth exponent matches the analytical law within
tolerance; mesh convergence shown; 2D/idealised-binary limitation stated.

**Acceptance.** Coupling from a C07 field runs end-to-end from one command.

---

### C09 · Keyhole porosity and in-situ defect detection in LPBF — W35–W38

**Repository:** `e09-lpbf-melt-pool-am-bench` · **Evidence: A** ·
**References:** R27, R28, R29, R30, Y2R09, Y2R10, Y2R15, D06.

**Industrial problem.** In laser powder bed fusion of IN718, excessive energy
density creates a vapour depression (keyhole) and pores; post-build CT finds
defects only after the part is scrapped (R27, R28, Y2R09, Y2R10).

**Why it happens.** Keyhole instability, spatter, denudation and absorption
variation; the physics is multi-scale and expensive to simulate inline.

**Data (open, no plant data).** NIST AM-Bench 2022 Challenge 3 single-track IN718
measurements (R30 / Y2R15 / D06), seven power/speed/spot conditions, public with
uncertainty annotations. AM-Bench IN625 / Ti-6Al-4V data for the classifier
(Y2R10).

**Tool chain.** Fortran FVM heat flow → simplified laser absorption →
Rosenthal analytical verification (R29) → calibration on single tracks →
held-out condition validation → GCI and error bars → PINN surrogate → CNN-LSTM
defect classifier → conformal calibration → per-class error analysis.

**What each reference validates.**
- R27, R28 — melt-flow / keyhole physics and conduction→keyhole transition.
- R29 — analytical weld-pool solution used for **verification**.
- R30, Y2R15, D06 — AM-Bench ground truth and measurement IDs.
- Y2R09 — high-fidelity model deviations, quoted as external literature.
- Y2R10 — digital-twin classifier results, quoted as external literature.

**Deliverables.** `cases/ambench_keyhole/`, `cases/am_defect_twin/`;
seven-condition comparison table; calibrated heat-source parameters; per-class
F1 table; confusion matrix; ablation against a physics-free baseline.

**Validation.** ≥ 1 condition held out from calibration; per-condition errors
(not only the mean); GCI; class imbalance handled; latency measured on our own
hardware or not claimed.

**Acceptance.** At least one physics feature shown to change classifier
performance; all AM-Bench measurement IDs and checksums recorded.

---

### C10 · Quench distortion and cracking of large forgings — W40–W43

**Repository:** `e10-heat-treatment-inverse-design` · **Evidence: A + B** ·
**References:** R26, Y2R07, Y2R08.

**Industrial problem.** Water quenching of large forged blocks and high-alloy
tool steel creates thermal gradients, residual stress, distortion and cracks; a
wrong quench schedule scraps an expensive part (Y2R07, Y2R08).

**Why it happens.** Coupled thermal–phase transformation–stress behaviour, plus
damage accumulation where triaxiality and strain concentrate.

**Data (open + journal).** JMAK / Koistinen–Marburger kinetics (R26, analytical,
A); published FEM distortion and crack-location benchmarks (B, digitised);
literature property ranges with uncertainty; open surrogate geometry.

**Tool chain.** property table with uncertainty → simplified FEM thermal–phase–
stress coupling → Oyane damage criterion (Y2R08) → mesh convergence → surrogate
for quench-medium choice → Pareto study (distortion vs hardness) → surrogate
error vs full model.

**What each reference validates.**
- R26 — JMAK and martensite-fraction kinetics for the phase model.
- Y2R07 — quench-distortion FEM and the 0.5 mm **external** plant result.
- Y2R08 — Oyane damage criterion and V-notch crack-location benchmark.

**Deliverables.** `cases/forge_quench/`, `cases/quench_crack/`; sensitivity study;
distortion-vs-hardness front; damage map; threshold sensitivity; B-level
disclaimer.

**Validation.** Mesh convergence shown; surrogate error measured; digitisation
uncertainty separated; "predicted risk, not certified life" limitation stated.

**Acceptance.** No claim of matching the 0.5 mm plant result; crack-location
prediction shown sensitive to the damage threshold.

---

### C11 · Hydrogen-assisted fatigue of API 5L pipelines — W44–W47

**Repository:** `e11-icme-end-to-end` · **Evidence: A** ·
**References:** R01, R03, R31, Y2R13, D07.

**Industrial problem.** Reusing natural-gas pipelines for hydrogen accelerates
fatigue crack growth; operators need an auditable, reproducible assessment chain
before repurposing a line (Y2R13).

**Why it happens.** Hydrogen pressure and stress-intensity factor interact; models
that fit the tested pressures can fail badly at untested ones.

**Data (open, no plant data).** The public dataset and code accompanying Y2R13
(D07: `github.com/tRosJan/machine-learning-hydrogen-assisted-fatigue`) for API
5L X52, X70, X100. Record the commit hash and keep the original split.

**Tool chain.** ANN and RF reproduction → interpolation stress test at unseen
pressures → conformal error bands → Paris-law phenomenological comparator →
Snakemake/Prefect DAG chaining data → model → report → provenance manifest →
full-physics re-check of the final recommendation.

**What each reference validates.**
- Y2R13 — the industrial problem, public data/code, and external ANN/RF results.
- R01 — ICME P–S–P–P framework for the end-to-end chain.
- R03 — data-driven fourth-paradigm framing.
- R31 — V&V reporting and limitation language.
- D07 — repository URL, licence and commit pin.

**Deliverables.** `cases/h2_fatigue/`; per-grade parity plots; interpolation
table; one-page integrity-management caveat; `make all` DAG; provenance manifest.

**Validation.** Interpolation test executed exactly as described; low-pressure
degradation of accuracy reported; clean-state reproduction from a fresh clone.

**Acceptance.** No safety claim beyond the data range; the report says explicitly
this is **not** a fitness-for-service certificate.

---

### C12 · Cross-case evidence audit and public release — W48–W51

**Repository:** `e12-release-paper-portfolio` · **Evidence: A** ·
**References:** R01, R05, R31, Y2R12.

**Industrial problem.** Across eleven cases, an engineering organisation must be
able to answer: which published numbers did we actually reproduce, which are
external literature, and which claims are unsafe to put in a decision memo?

**Why it happens.** Aggregated portfolios tend to blur "we measured" and "the
paper reports". That is exactly the reproducibility failure of C01.

**Data (open, no plant data).** The outputs, checksums and provenance manifests of
C01–C11, all generated locally from open data.

**Tool chain.** BibTeX / `CITATION.cff` → `JOURNALS.md` download list → V&V audit
against R31 → evidence-level table → figure regeneration scripts → cross-case
article → Zenodo `v1.0.0` DOI → portfolio site / dashboard.

**What each reference validates.**
- R31 — the audit standard for verification, validation and uncertainty claims.
- R01 — the ICME narrative tying the cases together.
- R05 — ML pipeline reporting checklist.
- Y2R12 — error-modality warning used as the worked audit example.

**Deliverables.** `v1.0.0` release; Zenodo DOI; preprint / technical article;
12 paper-format case READMEs; dashboard regenerated by script; completed
`JOURNALS.md` checklist; a table of reproduced vs external numbers for all cases.

**Validation.** Third-party clean-state reproduction; every A-level number
traceable to a dataset checksum; every B-level number traceable to a DOI.

**Acceptance.** The audit table is complete for all 12 cases and no case claims
plant validation.

---

## 5. Year 2 — second wave

`YEAR2_PLAN.md` documents **12 additional industrial cases** (BOF endpoint,
blast-furnace silicon, EAF slag foaming, continuous-casting inclusions, 231 t
ingot, quench distortion, quench cracking, LPBF keyhole, real-time LPBF defect
classification, Severstal surface defects, NIMS fatigue, hydrogen-assisted
pipeline fatigue) with their own evidence levels, gates and 16 verified
references `Y2R01`–`Y2R16`.

In this master plan those are referred to as `Y2-C01` … `Y2-C12` to avoid
collision with the Year 1 IDs `C01`–`C12`. `YEAR2_PLAN.md` writes them simply as
`C01`–`C12` inside that document. They reuse the **same 12 repositories**; no new
repository set is created. Weekly tags continue `w53`–`w104`.

They are **not duplicates** of Year 1. Year 1 establishes a working, verified
solution for each case (evidence A or B, one case per repository, four weeks).
Year 2 takes the same industrial themes to higher fidelity — cross-code
validation, full uncertainty budgets, scale-up, inverse design, and the
cross-case ICME integration — using the additional `Y2R01`–`Y2R16` references.
For example, C05 in Year 1 establishes the four soft-sensor/fatigue baselines;
`Y2-C01`…`Y2-C03` and `Y2-C11` then deepen the individual BOF, blast-furnace,
EAF and NIMS problems with dedicated case reports. This is deliberate
progression, not repetition.

---

## 6. Tool-interest coverage matrix

| Tool / method | Cases that exercise it |
|---|---|
| `metalkit`, schemas, provenance, checksums | C01, C02, C05, C12 |
| pandas / scikit-learn / XGBoost / RF | C01, C02, C04, C05, C11 |
| PyTorch / LSTM / CNN-LSTM / PINN | C05, C09 |
| SHAP / interpretability | C04, C05 |
| Conformal / calibrated UQ | C04, C05, C09, C11 |
| `pymatgen` / `matminer` / MatBench | C01, C02, C04 |
| `pycalphad` / CALPHAD features | C05 |
| Modern Fortran CFD (`libthermo`) | C03, C07, C09 |
| FVM / SIMPLE / MPI / GCI / MMS | C03, C07, C09 |
| Analytical verification (Stefan, Rosenthal, grain growth) | C03, C08, C09 |
| Cross-code comparison (OpenFOAM, PRISMS-PF) | C07, C08 |
| FEM thermal–metallurgical, Oyane damage | C10 |
| Phase-field, JMAK / Koistinen–Marburger | C08, C10 |
| Computer vision / per-class Dice | C06 |
| NIST AM-Bench / open benchmark data | C09 |
| ICME DAG, `make all`, provenance manifest | C11, C12 |
| CI two OS, Docker, DOI, BibTeX, portfolio site | C01, C12 |

---

## 7. Weekly cadence, gates and Definition of Done

Unchanged from `WEEKLY_PLAN.md` and `GRAND_PLAN.md` §13 — the revision changes
*what* each sprint delivers, not the discipline.

- **Weekly DoD:** 1 merged PR · green tests · 1 new artefact · 1 README
  paragraph · 1 sprint note · tag `wNN`. One missing = sprint not complete.
- **Slip rule:** cut 30% scope by Wednesday; carry-over max 1 week; review weeks
  W13/W26/W39/W52 and W65/W78/W91/W104 double as buffers.
- **Budget:** 10–12 h/week. More time → deepen the case (extra test case, extra
  error bar), never add a sprint.
- **Gates:** G1 build 2 OS + MMS/Stefan · G2 benchmark tables + model cards ·
  G3 V&V reports + scaling · G4 DOI + clean-state reproduction.

### Case-level gate (new in v2.0)

Before a case tag `cNN` is created, its README must contain:

1. An `## Industrial problem` paragraph naming a real industrial situation.
2. A `## Data (no plant data)` section with evidence level A or B and
   `data/SOURCES.md` entry.
3. A `## Tool chain` section naming the tools from §2.
4. A `## Journal references` section with ≥ 3 IDs and, for each, **which number
   or law it validates**.
5. A `## Validation & claims` section with measured results, error bars, and the
   B-level disclaimer if applicable.
6. A `## Limitations` section.

---

## 8. Reference policy

- Three ID families: `R01`–`R31` (methods/foundations, `GRAND_PLAN.md` §6),
  `Y2R01`–`Y2R16` (industrial case papers, `YEAR2_PLAN.md` §8), `D01`–`D08`
  (open datasets/software, `JOURNALS.md` §5).
- Every case README cites 3–8 IDs. Every cited ID appears in `JOURNALS.md` with a
  DOI or stable URL, open-access status, and manual download instructions.
- `papers/references.bib` holds the full BibTeX set; `JOURNALS.md` is the human
  download checklist.
- Do not cite a paper you have not been able to obtain. If a paper is paywalled
  and inaccessible, say so in `JOURNALS.md` and use it only for its bibliographic
  role, never for a number.

---

## 9. Where to start

1. Read `JOURNALS.md` and download the **Priority 1** papers for C01–C03.
2. In `e01-infra-toolchain`, confirm `w01`–`w04` still pass `pixi run test`.
3. Each subsequent sprint: read the case card above → download that case's
   references → implement → write the case README with all six §7 sections →
   tag `wNN`.
4. Do not begin Year 2 until the Year 1 gate G4 has passed.
