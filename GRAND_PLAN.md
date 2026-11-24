# GRAND PLAN — Computational Metallurgy & Materials Informatics Portfolio

> Version 1.1 · 24 November 2026 · workspace: `D:/Github/Metallurgy Project`
> Goal: a portfolio that **proves** data science, machine learning, numerical modelling, and modern Fortran/CFD capabilities in metallurgy — not just a collection of notebooks.
> **Year 2:** twelve real industrial case studies (`W53`–`W104`) are specified in [`YEAR2_PLAN.md`](YEAR2_PLAN.md); they reuse the same 12 repositories.

> ## ⚠ Revision notice — v2.0 case-driven restructuring (24 November 2026)
>
> The portfolio has been revised so that **every project is a real industrial
> metallurgy case from week 1**, solved with the author's tool stack, using **no
> plant data** — only open datasets and credible peer-reviewed journals — and
> with a mandatory `## Journal references` section in every repository README.
>
> - **[`CASES.md`](CASES.md)** is now authoritative for **project structure**:
>   12 cases, one per repository, with problem, data, tools, journal references,
>   validation, acceptance and claim boundaries.
> - **[`JOURNALS.md`](JOURNALS.md)** is the **detailed manual journal download
>   list** for all `R01`–`R31`, `Y2R01`–`Y2R16` and `D01`–`D08` references.
> - This document remains authoritative for **methods, V&V and engineering
>   standards** (§2–§6, §9–§14). Its §7 ("Design of the 12 epics") and §8
>   (roadmap) describe the *tool-first* sequencing that the case-driven plan
>   supersedes for structure — read them as the **methods reference** behind the
>   cases, not as the list of projects.
> - The evidence policy in [`CASES.md`](CASES.md) §1 (levels A/B/C, no plant
>   data, mandatory B-level disclaimer) overrides any earlier wording that
>   assumed access to plant measurements.
> - [`WEEKLY_PLAN.md`](WEEKLY_PLAN.md) §3 now maps the 52 sprints onto cases
>   C01–C12; [`YEAR2_PLAN.md`](YEAR2_PLAN.md) covers `Y2-C01`–`Y2-C12`.
> - All 12 repository READMEs have been rewritten as case specifications with
>   journal references.

---

## 0. Executive summary

**One-sentence positioning:**
> "I build a reproducible ICME (Integrated Computational Materials Engineering) pipeline: from open metals data → ML models → numerical physics solvers → alloy & process design, with every claim validated against scientific journals and open experimental data."

**Why this differs from a typical DS portfolio:**
The average data science portfolio stops at `read_csv → train_test_split → XGBoost → score`. In metallurgy, numbers without physics are easy for a reviewer to challenge. Your *moat*:

1. You have your **own solver** (Fortran), not just library calls.
2. You have **explicit V&V** (code verification against analytical solutions + validation against experiments).
3. You can **link scales**: CALPHAD (thermodynamics) → CFD (process) → phase field (microstructure) → ML (properties).
4. Everything is **reproducible**: locked environment, seeds, DVC, CI, DOI.
5. Everything is **journal-based**: each project has a reference paper cited in the README and in `CITATION.cff`.

**Plan structure:**
- 4 competency pillars
- **12 epics** (4 tracks × 3 tiers) — large modules with research depth
- **52 weekly sprints** — 1 week = 1 complete deliverable + tag `wNN` (details in `WEEKLY_PLAN.md`)
- 1 monorepo that serves as the "home" of all sprints
- 1 portfolio site + 2–3 technical articles + 1 preprint/technical paper
- 31 verified journal references + 8+ open data sources

---

## 1. Narrative & positioning

### 1.1 Common thread: the P–S–P–P chain

All projects are linked by the same chain, following the Olson (1997) ICME framework:

```
PROCESSING          STRUCTURE              PROPERTIES            PERFORMANCE
(composition,       (phases, grain,        (yield strength,      (fatigue life,
 T-t curve,          segregation,          hardness, toughness,  corrosion,
 laser power,        dendrites, porosity,   conductivity)         service life)
 cooling rate)       dislocations)
      │                   │                     │                    │
   pycalphad         CFD / phase-field      ML / matminer       reliability / UQ
   Fortran CFD        PRISMS-PF/MOOSE       XGBoost/GNN         conformal pred.
```

A single project may touch 1–2 links of the chain, but **every project must state where it sits on this chain**. This is what makes the 12 repos feel like one research effort rather than 12 separate tasks.

### 1.2 Three target personas

| Persona | What they look for | Answering artifacts |
|---|---|---|
| DS/ML hiring manager | Can this person work with messy data, honest metrics, and deployment? | P0, P2, P3, MLflow, CI, dashboard |
| Research engineer / computational lab | Can this person write a solver, understand conservation, and V&V? | P6, P7, P8, P9, Fortran + HDF5 + GCI |
| Materials / metallurgy engineer | Does this person understand the physics of metals, not just code? | P4, P5, P10, pycalphad, journal references, physics limitations |

### 1.3 Design principles (non-negotiable)

1. **1 project = 1 main paper + 1 open dataset + 1 validation number + 1 reproduction command.**
2. **Physics-first.** ML must not violate mass/energy conservation, Hall–Petch monotonicity, or phase bounds. If a model violates them, that is a finding — not something to hide.
3. **Open-source only**, with explicit license notes in `data/SOURCES.md`.
4. **Reproducible by default**: `pixi.toml`/`environment.yml`, seeds, DVC, Docker, GitHub Actions.
5. **Explicit V&V**: verification (is the code correct?) is separated from validation (is the physics correct?).
6. **Paper-format README**: motivation → methods → data → validation → results → limitations → reproduction.
7. **Honest about uncertainty**: metallurgical small-data work must use prediction intervals, not just R².

---

## 2. Competency map (what we want to prove)

| Domain | Competency | Evidence in the portfolio |
|---|---|---|
| Physical metallurgy | Alloy thermodynamics, phase diagrams, phase transformations, solidification, segregation, heat treatment, structure–property | P4, P5, P6, P7, P10 |
| Numerical modelling | FVM/FEM, discretization, stability, Pressure–velocity coupling (SIMPLE), enthalpy-porosity, phase field, AMR, MPI/OpenMP | P6, P7, P8, P9 |
| HPC & Fortran | Modern Fortran 2008/2018, `fpm`, `stdlib`, `pFUnit`, HDF5/NetCDF-Fortran, f2py, coarrays, MPI, profiling | P6, P7, P11 |
| Data engineering | Schema, units (`pint`), validation (`pandera`), duckdb/SQLite, provenance, DVC | P0, P11 |
| ML / DS | Physics-based feature engineering, tree models, GNN, CV/segmentation, SHAP, UQ/conformal, Bayesian optimisation, MLOps | P1, P2, P3, P4, P5, P10 |
| Materials informatics | pymatgen, matminer, MatBench, CALPHAD descriptors, MatBench leaderboard | P1, P2, P10 |
| CFD tooling | OpenFOAM, FEniCSx/dolfinx, FiPy, MOOSE, PRISMS-PF, ParaView | P7, P8, P9 |
| Software engineering | pytest, pFUnit, CI, Docker, mkdocs, semantic versioning, `CITATION.cff`, Zenodo DOI | all |

**What a reviewer sees in the first 30 seconds:** a `fpm.toml` + `pyproject.toml` + `CITATION.cff` + green CI badge + one "hero" figure per project + an honest benchmark table.

---

## 3. Four-pillar architecture

```
                    ┌─────────────────────────────────────────┐
                    │   PILLAR D · REPRODUCIBLE ENGINEERING    │
                    │   DVC · CI · Docker · V&V · DOI · docs   │
                    └──────────────────┬──────────────────────┘
                                       │  binds everything
   ┌───────────────┬──────────────────┼──────────────────┬────────────────┐
   │               │                  │                  │                │
┌──▼─────────┐ ┌───▼──────────┐ ┌─────▼──────────┐ ┌────▼─────────────┐   │
│ PILLAR A   │ │ PILLAR B     │ │ PILLAR C        │ │ (D = foundation  │   │
│ DATA &     │ │ ML & AI      │ │ NUMERICAL / HPC │ │  across pillars) │   │
│ INFORMATICS│ │              │ │                 │ │                  │   │
│ Kaggle, MP,│ │ XGBoost, GNN,│ │ Modern Fortran, │ │                  │   │
│ MatBench,  │ │ U-Net, SHAP, │ │ FVM, CFD, MPI,  │ │                  │   │
│ AM-Bench,  │ │ conformal,   │ │ phase-field,    │ │                  │   │
│ pycalphad  │ │ surrogate,   │ │ OpenFOAM,       │ │                  │   │
│            │ │ inverse design│ │ MOOSE, FEniCSx  │ │                  │   │
└────────────┘ └──────────────┘ └─────────────────┘ └───────────────────┘
```

- **Pillar A** answers "where does the data come from and can it be used?"
- **Pillar B** answers "can it predict and can it be trusted?"
- **Pillar C** answers "can it simulate from equations, not just from data?"
- **Pillar D** answers "can someone else repeat it next week?"

The portfolio's value lies in the **intersections** between pillars — especially A×C (experimental data for solver validation) and B×C (surrogate models trained on CFD results).

---

## 4. Open-source data sources (verified)

| Source | Contents | Access / license | Used in |
|---|---|---|---|
| **Kaggle — Severstal: Steel Defect Detection** | 12.568 train + 5.506 test, 1600×256 images, 4 defect classes, RLE annotations, Dice metric | Kaggle competition rules; PAO Severstal attribution for research | P3 |
| **UCI Steel Plates Faults** | 1.941 samples, 27 tabular features, 7 defect classes | UCI, free for research | P0, P3 |
| **NEU Surface Defect Database** | 6 defect classes × 300 200×200 images (CLS + DET), plus micro-defect & oil-pollution variants | Northeastern University, academic research | P3 |
| **Kaggle — GC10-DET** | 10 metal surface defect classes | Kaggle | P3 |
| **NIMS MatNavi (via literature)** | 360 samples of carbon & low-alloy steel: *fatigue strength, tensile strength, fracture strength, hardness* + composition + tempering temperature | Data follows the paper by Xiong et al.; re-check NIMS terms before redistribution | P2, P5 |
| **MatBench v0.1** | 13 supervised tasks, 312–132.000 samples, 10 DFT + experimental sources (including `matbench_steels` / `log_kvrh` / `mp_is_metal`) | `matbench` / `matminer`, license follows source | P1, P2 |
| **Materials Project** | 500k+ compounds, structures, formation energies, elastic moduli; `mp-api` API | CC BY 4.0 **academic/non-commercial**, Jain 2013 citation required, needs `MP_API_KEY` | P1, P10 |
| **AFLOW / OQMD / JARVIS-DFT / NOMAD** | High-throughput DFT: 3.5 million / 1 million+ / 40k+ / >19 million calculations; CIF, JSON, REST | AFLOW CC BY 4.0; OQMD ODbL (share-alike); JARVIS public domain NIST; NOMAD CC BY 4.0 | P1, P10 |
| **Crystallography Open Database (COD)** | 523k+ experimental CIF structures | Public domain | P1 |
| **NIST AM-Bench 2018 / 2022 / 2025** | Melt pool geometry, in-situ imaging, EBSD, residual strain (neutron/synchrotron/contour), PBF-LB IN625 / IN718 / 15-5 PH *blind challenge* | NIST permanent public archive (Materials Data Curation System) | P9, P10 |
| **TDB / ThermoML** | CALPHAD thermodynamics database (TDB), NIST ThermoML experimental thermophysical data | pycalphad example TDB, OpenCalphad, SGTE; check license per database | P4, P10 |
| **Kaggle — Steel Industry Energy Consumption / plant process** | Operational data & steel process energy | Kaggle | P0 (optional) |

### Data ground rules

- `data/SOURCES.md` must contain: URL, download date, checksum, license, citation, usage limits.
- **Never** commit API keys. `MP_API_KEY`, Kaggle token → env var / a `.env` listed in `.gitignore`.
- MP **must not** be used commercially without a separate license; OQMD requires derivatives to be licensed under ODbL. This is written in the README, not hidden.
- Raw data → DVC, not Git. Git stores only pointers + code + metadata.

---

## 5. Tool stack (all open-source)

| Category | Tool | Notes |
|---|---|---|
| Core Python | `numpy`, `scipy`, `pandas`, `xarray`, `polars`, `duckdb`, `pint`, `pandera` | `pint` is mandatory: units are the biggest source of bugs in metallurgy (wt% vs at%, °C vs K, mm vs m) |
| Classical ML | `scikit-learn`, `xgboost`, `lightgbm`, `shap`, `optuna`, `mapie` (conformal), `pymc` | baseline first, then expensive models |
| Deep learning | `pytorch`, `segmentation-models-pytorch`, `timm` | P3, P4 |
| Materials informatics | `pymatgen`, `matminer`, `matbench`, `matgl` (MEGNet/CGCNN), `ase`, `dscribe` | Magpie / composition / structure featurization |
| Thermodynamics | `pycalphad`, `espei`, `OpenCalphad` | equilibrium, phase fractions, driving force → ML features |
| PDE / CFD / microstructure | `OpenFOAM`, `FEniCSx (dolfinx)`, `FiPy`, `MOOSE`, `PRISMS-PF`, `LAMMPS`, `Cantera`, `gmsh` | PRISMS-PF is based on deal.II, matrix-free FEM + AMR |
| **Modern Fortran** | `gfortran`, LLVM `Flang`, Intel `ifx` (oneAPI), `fpm` v0.12+, `fortran-lang/stdlib`, `pFUnit`, `test-drive`, `FORD`, `fortls`, `f2py` | the `fpm` metapackage already handles OpenMP, MPI, HDF5, NetCDF, BLAS/LAPACK |
| Scientific I/O | HDF5 (`h5py` + Fortran HDF5), NetCDF, VTK/VTP, `pyvista` | shared format between Fortran solver & Python |
| Parallel | OpenMP, MPI (MS-MPI on Windows / OpenMPI on WSL2), coarray Fortran, `mpi4py` | scaling plot becomes a P7 artifact |
| Visualization | `matplotlib`, `plotly`, `pyvista`, `ParaView`, `VisIt` | 1 "hero figure" per project |
| Workflow & MLOps | `snakemake` / `prefect`, `DVC`, `MLflow`, `Docker`, `pixi` or `conda-forge`, GitHub Actions, `mkdocs`, `justfile` | P10 end-to-end orchestration |
| Citation & archive | `CITATION.cff`, Zenodo DOI, `LICENSE` (MIT/BSD-3 for code; follow data license) | citable repository |
| V&V | Method of Manufactured Solutions (MMS), Grid Convergence Index / Richardson extrapolation, ASME V&V 20, Oberkampf & Roy | report template at `docs/vv_template.md` |

### Windows environment notes (important — your workspace is on Windows)

- **Fortran**: `fpm` + `gfortran` via MSYS2/MinGW, or Intel oneAPI `ifx`. `fpm` 0.12.0 (May 2025) already supports MPI/HDF5/NetCDF/BLAS metapackages and improved `ifx` support on Windows.
- **OpenFOAM / MOOSE / PRISMS-PF / FEniCSx**: smoothest via **WSL2 + Ubuntu 22.04/24.04** or Docker. Do not force native Windows.
- **Python + compiled deps**: `pixi` or `conda-forge` (numpy/scipy/pymatgen/FEniCSx), not plain pip.
- CI: GitHub Actions `ubuntu-latest` for Fortran build + pytest + notebook execution (`nbval`), plus one Windows job to prove cross-platform Fortran builds.

---

## 6. Curated scientific journal reference map

All entries below have been verified to exist. Save as `papers/references.bib` (BibTeX) and cite per project.

> **v2.0 note:** the full BibTeX set (these `R01`–`R31` plus `Y2R01`–`Y2R16` and
> `D01`–`D08`) now lives in
> [`e12-release-paper-portfolio/papers/references.bib`](e12-release-paper-portfolio/papers/references.bib),
> and the **manual download list with DOI links, access routes and a checklist**
> is [`JOURNALS.md`](JOURNALS.md). Every case README carries a
> `## Journal references` section; see [`CASES.md`](CASES.md) §8.

### 6.1 ICME & materials informatics foundations

| # | Citation | Role |
|---|---|---|
| R01 | Olson, G.B. (1997). *Computational Design of Hierarchically Structured Materials*. **Science** 277(5330), 1237–1242. DOI `10.1126/science.277.5330.1237` | P–S–P–P framework, the backbone of the entire portfolio |
| R02 | Jain, A., Ong, S.P., Hautier, G., *et al.* (2013). *The Materials Project: A materials genome approach...*. **APL Materials** 1(1), 011002. DOI `10.1063/1.4812323` | DFT data source + mandatory MP citation |
| R03 | Agrawal, A. & Choudhary, A. (2016). *Perspective: Materials informatics and big data: Realization of the "fourth paradigm"...*. **APL Materials** 4, 053208. DOI `10.1063/1.4946894` | Justification for the data-driven paradigm |
| R04 | Ramprasad, R., Batra, R., Pilania, G., Mannodi-Kanakkithodi, A., Kim, C. (2017). *Machine learning in materials informatics: recent applications and prospects*. **npj Computational Materials** 3, 54. DOI `10.1038/s41524-017-0056-5` | Review of descriptors/fingerprints + UQ |
| R05 | Butler, K.T., Davies, D.W., Cartwright, H., Isayev, O., Walsh, A. (2018). *Machine learning for molecular and materials science*. **Nature** 559(7715), 547–555. DOI `10.1038/s41586-018-0337-2` | Review of the ML pipeline: data → selection → representation → model |
| R06 | Ong, S.P., Richards, W.D., Jain, A., *et al.* (2013). *Python Materials Genomics (pymatgen)*. **Computational Materials Science** 68, 314–319 | Structure analysis library |
| R07 | Ward, L., Dunn, A., Faghaninia, A., *et al.* (2018). *Matminer: An open source toolkit for materials data mining*. **Computational Materials Science** 152, 60–69. DOI `10.1016/j.commatsci.2018.05.018` | 47 featurization classes |
| R08 | Dunn, A., Wang, Q., Ganose, A., Dopp, D., Jain, A. (2020). *Benchmarking materials property prediction methods: the Matbench test set and Automatminer reference algorithm*. **npj Computational Materials** 6, 138. DOI `10.1038/s41524-020-00406-3` | 13 benchmark tasks, an honest comparator |

### 6.2 ML for mechanical properties of steel

| # | Citation | Role |
|---|---|---|
| R09 | Xiong, J., Zhang, T.-Y., Shi, S.-Q. (2020). *Machine Learning of Mechanical Properties of Steels*. **Science China Technological Sciences** / arXiv:2003.01943. DOI `10.1007/s11431-020-1599-5` | 360 NIMS samples, 4 properties, RF + symbolic regression; key features: tempering T, C, Cr, Mo |
| R10 | Choi, D.-K. (2019). *Data-Driven Materials Modeling with XGBoost Algorithm and Statistical Inference Analysis for Prediction of Fatigue Strength of Steels*. **Int. J. Precision Engineering and Manufacturing** 20(1). DOI `10.1007/s12541-019-00048-6` | XGBoost + statistical inference, R² ≈ 0.985 on NIMS MatNavi |
| R11 | Xiong, J. (2021). *Materials informatics and its application to metallic materials design and discovery*. PhD Thesis, The Hong Kong Polytechnic University | Consolidated source of steel, metallic glass, and CCA datasets + SHAP |
| R12 | Chen, J., Wang, J., He, Y., *et al.* (2025). *Investigation on the interpretable machine-learning model for predicting mechanical properties of DH auto-steel plates*. **Materials Today Communications**. DOI `10.1016/j.mtcomm.2025.112674` | Recent example: **thermodynamic** features + interpretability |

### 6.3 Computational thermodynamics & CALPHAD

| # | Citation | Role |
|---|---|---|
| R13 | Otis, R. & Liu, Z.-K. (2017). *pycalphad: CALPHAD-based Computational Thermodynamics in Python*. **Journal of Open Research Software** 5(1), 1. DOI `10.5334/jors.140` | Equilibrium solver + TDB reader |
| R14 | Kaufman, L. & Ansara, I. (1973); Sundman, B., Jansson, B., Andersson, J.-O. (1985). **CALPHAD** 9, 153 | Roots of the CALPHAD method & Gibbs models |
| R15 | Saunders, N. & Miodownik, A.P. (1998). *CALPHAD: A Comprehensive Guide*. Pergamon | Book reference for sublattice/CEF models |

### 6.4 Solidification, CFD & macrosegregation (foundation of the Fortran solver)

| # | Citation | Role |
|---|---|---|
| R16 | Voller, V.R. & Prakash, C. (1987). *A fixed grid numerical modelling methodology for convection-diffusion mushy region phase-change problems*. **Int. J. Heat Mass Transfer** 30(8), 1709–1719. DOI `10.1016/0017-9310(87)90317-6` | **Main P6 benchmark**: enthalpy-porosity + Darcy source |
| R17 | Bennon, W.D. & Incropera, F.P. (1987). *A continuum model for momentum, heat and species transport in binary solid-liquid phase change systems — I. Model formulation*. **Int. J. Heat Mass Transfer** 30, 2161–2170. DOI `10.1016/0017-9310(87)90094-9` | Binary continuum model for P7 |
| R18 | Beckermann, C. & Viskanta, R. (1988); Ni, J. & Beckermann, C. (1991). *A volume-averaged two-phase model for transport phenomena during solidification*. **Metall. Mater. Trans. A** | Two-phase model, double-diffusive convection, macrosegregation |
| R19 | Voller, V.R. & Swaminathan, C.R. (1991). *General source-based method for solidification phase change*. **Numerical Heat Transfer B** | Source-term linearization (iteration stability) |
| R20 | Patankar, S.V. (1980). *Numerical Heat Transfer and Fluid Flow*. Hemisphere | SIMPLE, FVM, essential book |
| R21 | Rappaz, M. (1989). *Modelling of microstructure formation in solidification processes*. **International Materials Reviews** 34(1), 93 | Bridge from macro → micro |

### 6.5 Microstructure & phase field

| # | Citation | Role |
|---|---|---|
| R22 | DeWitt, S., Rudraraju, S., Montiel, D., Andrews, W.B., Thornton, K. (2020). *PRISMS-PF: A general framework for phase-field modeling with a matrix-free finite element method*. **npj Computational Materials** 6, 29. DOI `10.1038/s41524-020-0298-5` | Open-source P8 framework (solidification, grain growth, precipitation, corrosion) |
| R23 | Boettinger, W.J., Warren, J.A., Beckermann, C., Karma, A. (2002). *Phase-field simulation of solidification*. **Annual Review of Materials Research** 32 | Review of phase-field models |
| R24 | Burke, J.E. & Turnbull, D. (1952); Hillert, M. (1965) | Grain growth law `dⁿ − d₀ⁿ = Kt` for P8 verification |
| R25 | Hall, E.O. (1951); Petch, N.J. (1953) | `σ_y = σ₀ + k d^(−1/2)` — physics constraint on P2/P10 ML |
| R26 | Avrami, M. (1939); Koistinen, D.P. & Marburger, R.B. (1959) | JMAK & martensite fraction — data generator for P4 |

### 6.6 Additive manufacturing & experimental validation

| # | Citation | Role |
|---|---|---|
| R27 | Khairallah, S.A., Anderson, A.T., Rubenchik, A., King, W.E. (2016). *Laser powder-bed fusion additive manufacturing: Physics of complex melt flow and formation mechanisms of pores, spatter, and denudation zones*. **Acta Materialia** 108, 36–45 | Melt pool physics reference for P9 |
| R28 | King, W.E., *et al.* (2015). *Observation of keyhole-mode laser melting in LPBF*. **J. Materials Processing Technology** | Conduction → keyhole transition |
| R29 | Rosenthal, D. (1946); Eagar, T.W. & Tsai, N.-S. (1983) | Analytical weld-pool solution for **verification** of the P9 solver |
| R30 | NIST **AM-Bench** (2018, 2022, 2025) — measurement & challenge papers, `nist.gov/ambench` | Uncertainty-annotated ground truth + *blind challenge* |
| R31 | Oberkampf, W.L. & Roy, C.J. (2010). *Verification and Validation in Scientific Computing*. Cambridge Univ. Press; **ASME V&V 20** (2009) | V&V reporting standard for all solvers |

> **How to use:** each project README has a `## Journal references` section with at least 3 entries from this table (or `Y2R`/`D` entries) + an explanation of *exactly* which number/law is used for validation. Do not just list citations. Download links: [`JOURNALS.md`](JOURNALS.md).

---

## 7. Design of the 12 epics

The format of each epic is uniform for consistent reviewer reading. Tiers: **F** (foundation) · **C** (core) · **S** (flagship).

> **v1.1 update — weekly cadence.** The 12 epics below are executed as **52 weekly sprints** (1 week = 1 complete deliverable + `wNN` tag). The week-by-week schedule, sprint contract, slip rules, and quarterly gates are in **`WEEKLY_PLAN.md`**. The "Month" column in each epic now indicates the epic's range, not the unit of work.

---

### TRACK A — Data & Materials Informatics

#### P0 · Metallurgy Data Lake & Quality Gate `F` · Months 1–2

- **Goal**: A single entry point for all metals data used by the other 11 projects.
- **Physics**: composition normalization (wt% ↔ at%), `Σ wt% = 100` consistency, unit conversion, phase ranges.
- **Data**: UCI Steel Plates Faults, NIMS 360 (from literature), MatBench `matbench_steels`, 1 Kaggle process dataset, COD/MP metadata.
- **Tools**: `duckdb` + `polars`, `pint`, `pandera`, `pymatgen` (`Composition`), `DVC`, `great_expectations`.
- **Journals**: R02, R07, R08.
- **Artifacts**: `data/SOURCES.md`, `data/catalog.yml`, CLI `metalkit ingest/validate/report`, data quality dashboard, `composition → features` table.
- **Demonstrated skills**: data engineering, schema design, unit safety, provenance.
- **DoD**: `pytest` passes for 20 validation rules; automated data quality report; all datasets have checksums + licenses; 0 unit mismatches.

#### P1 · MatBench Benchmark & Featurization Study `F` · Months 2–3

- **Goal**: Reproduce public benchmarks, then measure the *value* of additional physics features.
- **Physics**: Magpie descriptors (electronegativity, atomic radius, VEC), phase fractions from pycalphad as extra features.
- **Data**: MatBench v0.1 (choose 3 tasks: `matbench_steels`, `matbench_log_kvrh`, `matbench_mp_is_metal`).
- **Tools**: `matbench`, `matminer`, `pymatgen`, `xgboost`, `matgl`, `shap`, `mlflow`.
- **Journals**: R08, R07, R04, R05.
- **Artifacts**: score table vs the MatBench leaderboard (use the official split, not your own!), SHAP analysis, report on "when GNN starts to win vs tree models" (~10⁴ samples per Dunn 2020).
- **Demonstrated skills**: honest benchmarking, featurization, experiment tracking, interpretability.
- **DoD**: at least 1 task matches the Automatminer baseline within tolerance; all scores use the official 5-fold; seeds & library versions recorded.

---

### TRACK B — Applied Machine Learning for Metallurgy

#### P2 · Prediction of Mechanical Properties of Steel with Physics-Informed Features `C` · Month 4

- **Goal**: Predict *yield/tensile strength, hardness* from composition + process parameters, and **prove** that thermodynamic features improve accuracy.
- **Physics**: pycalphad-derived features (phase fractions at tempering T, driving force, solvus), Hall–Petch monotonicity constraint (R25), C & Cr & Mo + tempering temperature (R09).
- **Data**: NIMS 360 (R09/R10), MatBench steels, plus features from P0.
- **Tools**: `pycalphad`, `xgboost`, `lightgbm`, `shap`, `optuna`, `mapie`, `mlflow`.
- **Journals**: R09, R10, R11, R12, R25, R13.
- **Artifacts**: feature ablation (composition only vs +CALPHAD vs +process), 90% prediction intervals (conformal), monotonicity checks, model card.
- **Demonstrated skills**: physics-based feature engineering, small-data ML, UQ, model interpretability.
- **DoD**: complete ablation table; interval coverage ≥ 88%; SHAP consistent with metallurgy (tempering T, C, Cr, Mo appear in the top-4); no monotonicity violations on the test grid.

#### P3 · Detection & Segmentation of Steel Surface Defects `C` · Month 5

- **Goal**: Computer vision for sheet steel quality control.
- **Physics**: defect morphology (inclusion, scratch, rolled-in scale, crack, pitting, patch) → classes & segmentation maps.
- **Data**: Kaggle Severstal (RLE → mask, 4 classes, Dice), NEU-DET (6 classes), UCI Steel Plates Faults as tabular baseline.
- **Tools**: `pytorch`, U-Net / `segmentation-models-pytorch`, albumentations, `timm`, MLflow/W&B, `onnx` for inference.
- **Journals**: R05 + defect detection survey (arXiv:2406.07880, "A Comprehensive Survey on Machine Learning Driven Material Defect Detection").
- **Artifacts**: RLE decoder, augmentation pipeline, per-class Dice, class imbalance analysis, inference latency benchmark, Streamlit image-upload demo.
- **Demonstrated skills**: CV deep learning, segmentation metrics, imbalance handling, MLOps, lightweight deployment.
- **DoD**: mean Dice reported per class (not just the average), confusion matrix, inference <100 ms/image on CPU, public Kaggle notebook as external evidence.

#### P4 · Surrogate Model of Heat Treatment & Inverse Design `C` · Month 7

- **Goal**: Replace the expensive kinetics model with a fast surrogate, then **search** for a T–t curve for a target hardness.
- **Physics**: JMAK (Avrami 1939) for diffusional transformation, Koistinen–Marburger (1959) for martensite, CCT/TTT, mixed-phase hardness (rule of mixtures).
- **Data**: **verified synthetic data** generated yourself from the kinetics model + pycalphad (this is actually a plus: you understand the generator), plus literature CCT curves for calibration.
- **Tools**: `scipy.integrate`, `pycalphad`, Gaussian Process / `botorch`, `pytorch` (simple DeepONet), `optuna`, NSGA-II (`pymoo`).
- **Journals**: R26, R13, R01, R04.
- **Artifacts**: synthetic dataset + `generate.py`, surrogate with error <2 HRC, multi-objective optimization (hardness vs time vs energy), interactive Pareto front.
- **Demonstrated skills**: physics-informed ML, surrogate modelling, Bayesian/multi-objective optimisation, inverse design.
- **DoD**: surrogate validated against the original kinetics solver on 200 hold-out points; optimization solution verified by running the original solver; physics limits (e.g. maximum cooling rate) documented.

#### P5 · Fatigue & Corrosion: Small-Data ML with Uncertainty `C` · Month 6

- **Goal**: Predict *fatigue strength* with statistical honesty — because in metallurgy 300 rows of data is normal.
- **Physics**: S–N curve, Weibull distribution, role of inclusions & hardness, tempering effect.
- **Data**: NIMS 360 fatigue subset (R09/R10), plus open corrosion data if available.
- **Tools**: `scikit-learn`, `xgboost`, `pymc` (Weibull hierarchical), `mapie` (conformal), `shap`, bootstrap.
- **Journals**: R09, R10, R11, R31.
- **Artifacts**: R² vs prediction interval comparison, calibration curve, *extrapolation risk* analysis (R04 warns about this), "model card" with composition domain limits.
- **Demonstrated skills**: small-data ML, uncertainty quantification, reliability, risk communication.
- **DoD**: calibrated prediction intervals; an explicit statement "model is not valid outside composition range X"; benchmark against R10.

---

### TRACK C — Numerical Modelling & CFD (Fortran) — *main differentiator*

#### P6 · Modern Fortran: 2D Enthalpy-Porosity Solidification Solver `F` · Months 1–3

- **Goal**: Your own finite-volume solver for phase change with convection in the mushy zone — the foundation of all subsequent CFD.
- **Physics**: enthalpy-based energy equation, linear `f_l(T)`, Darcy/Carman–Kozeny source in the mushy zone, SIMPLE for pressure–velocity, Dirichlet/Neumann/convective boundary conditions.
- **Data**: numerical benchmark R16 (freezing in thermal cavity under natural convection) + Stefan/Neumann analytical solution.
- **Tools**: Fortran 2008/2018, `fpm`, `stdlib`, `pFUnit`, OpenMP, HDF5-Fortran, VTK output, `f2py` bindings to Python, `pyvista`.
- **Journals**: R16, R19, R20, R31, R21.
- **Artifacts**: `fpm.toml`, MMS test (order of accuracy ≈ 2), grid convergence study (GCI), comparison plot against the Voller & Prakash benchmark figure, `libthermo` callable from Python.
- **Demonstrated skills**: modern Fortran, FVM, V&V, basic HPC, Python–Fortran interoperability.
- **DoD**: `fpm test` green on Linux **and** Windows; energy conservation <0.5%; GCI reported; paper reproduction figures generated automatically by `make figures`.

#### P7 · CFD of Binary Ingot Macrosegregation (MPI) `C` · Months 5–7

- **Goal**: Extend P6 into full multiphysics: momentum + energy + species + thermal & solutal convection.
- **Physics**: Bennon–Incropera continuum model (R17), double-diffusive convection (R18), positive/negative segregation, segregation channels ("A-segregates"), optional shrinkage.
- **Data**: literature macrosegregation benchmarks (binary Sn–Pb / Al–Cu ingots), plus cross-comparison with the OpenFOAM solver.
- **Tools**: Fortran + MPI + OpenMP, parallel HDF5, `OpenFOAM` as comparator, ParaView, `mpi4py`, `snakemake`.
- **Journals**: R17, R18, R20, R21, R31.
- **Artifacts**: segregation map `C(x,y) − C₀`, centerline profile vs literature, strong/weak scaling plots (1–32 cores), Fortran vs OpenFOAM comparison, `cases/ingot_2d/` with YAML metadata.
- **Demonstrated skills**: multiphysics CFD, parallel scaling, cross-code verification, advanced V&V.
- **DoD**: segregation pattern matches benchmark qualitatively & quantitatively; parallel efficiency ≥0.6 on 8 cores; all cases have `case.yml` (mesh, dt, properties, seed, solver version).

#### P8 · Phase-Field: Grain Growth & Dendritic Solidification `S` · Months 8–9

- **Goal**: Move to the microstructure scale and **couple** with the temperature field from the P7 Fortran solver.
- **Physics**: Allen–Cahn / Cahn–Hilliard, functional free energy, anisotropy, verification of the `dⁿ − d₀ⁿ = Kt` law (R24), Ivantsov solution for dendrites.
- **Data**: own simulation results + PRISMS-PF benchmarks (examples `grainGrowth`, `solidification`, `cahnHilliard`).
- **Tools**: `PRISMS-PF` (deal.II, matrix-free FEM + AMR) **and/or** `FEniCSx`/`FiPy` for a smaller custom implementation; `MOOSE` phase-field module as comparator; coupling via HDF5.
- **Journals**: R22, R23, R24, R21, R16.
- **Artifacts**: microstructure evolution animation, `d(t)` plot vs theory, one-way T-field → phase-field coupling, AMR performance benchmark.
- **Demonstrated skills**: nonlinear PDEs, FEM, multiscale coupling, AMR, HPC.
- **DoD**: grain growth exponent matches theory within 5%; at least 1 P7→P8 coupling case runs end-to-end; PRISMS-PF example reproduction documented.

#### P9 · Melt-Pool CFD for LPBF Additive Manufacturing `S` · Months 9–10

- **Goal**: Simulate the laser weld pool and **validate against NIST experiments**, then serve as a data generator for surrogates.
- **Physics**: Gaussian laser source, conduction + Marangoni convection, recoil pressure, conduction→keyhole transition, latent heat, absorptivity; initial verification against Rosenthal / Eagar–Tsai (R29).
- **Data**: **NIST AM-Bench** 2018/2022 (IN625, IN718, 15-5 PH; melt pool geometry, in-situ imaging, EBSD) — this is the uncertainty-annotated *gold standard*.
- **Tools**: modified P6/P7 Fortran solver + `OpenFOAM` (VOF/free-surface) + `FEniCSx`; `pyvista`, ParaView; `pymoo` for parameter calibration.
- **Journals**: R27, R28, R29, R30, R31, R16.
- **Artifacts**: melt pool width/depth comparison vs AM-Bench **with error bars**, absorptivity parameter calibration (similar to the TASMANIAN surrogate approach in the literature), process → geometry map (P–V → width/depth), and an AM-Bench-style *blind-prediction* report.
- **Demonstrated skills**: free-surface CFD, experimental validation, calibration/UQ, HPC.
- **DoD**: melt pool geometry error reported against AM-Bench data along with measurement uncertainty; Rosenthal analytical verification passes; a "model vs measurement" table rather than just a contour screenshot.

---

### TRACK D — Integration, Tooling & Flagship

#### P10 · End-to-End ICME Pipeline & Alloy Design `S` · Months 10–12

- **Goal**: **Flagship.** One command runs the entire chain: composition → CALPHAD → CFD → microstructure → ML → process recommendation.
- **Physics**: phase constraints (avoid topologically close-packed phases), Hall–Petch, solidification process window, hardness + corrosion resistance targets.
- **Data**: combination of P0 + P7/P9 outputs + P2/P4 models + P1 features.
- **Tools**: `snakemake`/`prefect`, `pycalphad`, Fortran solvers (via f2py/CLI), `xgboost`/GP surrogate, `pymoo` NSGA-II, `MLflow`, `streamlit`, Docker.
- **Journals**: R01 (main), R03, R13, R08, R25, R30.
- **Artifacts**: visualized workflow DAG, multi-fidelity report (which parts come from physics, which from ML, which from data), design Pareto front, interactive dashboard, `one_command.sh`.
- **Demonstrated skills**: ICME, workflow orchestration, multi-fidelity modelling, optimisation, system design.
- **DoD**: `make all` from a clean repo (with Docker) produces all report figures in <30 minutes for a small case; every number in the report has provenance (file + hash + solver version); the final recommendation is re-verified with the full physics model.

#### P11 · Open-Source Toolkit Release: `metalkit` + `libthermo` `S` · Months 11–12

- **Goal**: Package all the code into something **others can use** — this is the strongest proof of software engineering ability.
- **Contents**: Python package `metalkit` (ingest, featurize, CALPHAD wrappers, V&V helpers, plotting) + Fortran library `libthermo` (P6/P7) + CLI + docs + examples.
- **Tools**: `pyproject.toml`, `fpm.toml`, `FORD`, `mkdocs`, `pytest`, `pFUnit`, GitHub Actions matrix (ubuntu/windows × gfortran/ifx), `CITATION.cff`, Zenodo DOI, `LICENSE` (MIT/BSD-3 for code), `CONTRIBUTING.md`.
- **Journals**: R06, R07, R13 as model software papers.
- **Artifacts**: PyPI/conda-forge release (or at least installable), docs site, CI badge, `v1.0.0` version with DOI, 1 contribution PR to an upstream project (e.g. `matminer`, `fpm`, or `pycalphad`) as evidence of open-source collaboration.
- **Demonstrated skills**: library design, docs, CI/CD, packaging, open-source collaboration.
- **DoD**: an outsider can run `pip install metalkit && metalkit --help` without reading the repo; CI green on 2 OSes; DOI active; README has a 10-line example that actually runs.

#### P12 · Technical Paper, Portfolio Site & Reproducible Figures `S` · Month 12

- **Goal**: Package the 12 projects into one story that can be sent to recruiters / lecturers / conferences.
- **Contents**: journal-style preprint (arXiv / Zenodo) titled e.g. *"A Reproducible Open-Source ICME Workflow Coupling Modern Fortran CFD with Machine Learning for Steel Design"*, GitHub Pages portfolio, 3 technical articles (Fortran V&V / physics-informed features / AM-Bench validation), 1 five-minute demo video, `figures/` all regenerated from code.
- **Tools**: Quarto / Jupyter Book / mkdocs, `matplotlib` style guide, GitHub Pages, Binder/Colab badge, `nbval`.
- **Journals**: the entire §6 list as references; R31 for the V&V section.
- **Artifacts**: portfolio `index.html` (1 page per project: hero figure, 1 motivation paragraph, key metrics, "reproduce" button), 1-page CV with a skill→project matrix, publication/DOI list.
- **Demonstrated skills**: technical communication, scientific writing, visual storytelling.
- **DoD**: every figure has a generating script; every number on the site can be traced to an artifact; a `REPRODUCE.md` successfully followed by someone else (tested with a friend).

---

### Condensed epic matrix

| Code | Epic | Track | Tier | Sprint | Pillar | Main validation |
|---|---|---|---|---|---|---|
| P0 / E02 | Data Lake & Quality Gate | A | F | W05–W08 | A, D | 20 quality rules + checksums |
| P1 / E04 | MatBench Benchmark | A | F | W14–W17 | A, B | Official leaderboard |
| P2 / E05 | Mechanical properties + CALPHAD features | B | C | W18–W22 | A, B | SHAP vs metallurgy + conformal |
| P3 / E06 | Steel defect segmentation | B | C | W23–W25 | B, D | per-class Dice |
| P4 / E10 | Surrogate heat treatment | B | C | W45–W46 | B, C | original kinetics solver |
| P5 / E06 | Fatigue & UQ | B | C | W22 | B, D | interval calibration |
| P6 / E03+E07 | Fortran enthalpy-porosity | C | F | W09–W13, W27–W31 | C, D | R16 + Stefan + MMS/GCI |
| P7 / E07 | MPI macrosegregation CFD | C | C | W32–W35 | C, D | R17 + OpenFOAM + scaling |
| P8 / E08 | Microstructure phase field | C | S | W36–W38 | C | R24 + PRISMS-PF |
| P9 / E09 | Melt-pool LPBF | C | S | W40–W44 | A, C | NIST AM-Bench + Rosenthal |
| P10 / E11 | ICME end-to-end | D | S | W47–W48 | all | full-physics re-check |
| P11 / E12 | Open-source toolkit | D | S | W49–W50 | D | CI 2 OS + DOI |
| P12 / E12 | Paper & portfolio site | D | S | W51–W52 | D | third-party reproduction |
| — / E01 | Infra & toolchain | — | F | W01–W04 | D | 2-OS build + green CI |

---

## 8. Roadmap: 4 quarters, 52 sprints

The planning unit is now the **week**, not the month. Details of the 52 sprints are in `WEEKLY_PLAN.md`; this is the summary.

| Quarter | Sprints | Focus | Epics | Gate |
|---|---|---|---|---|
| **Q1 · Foundations** | W01–W13 | Repo, environment, data lake, verified 1D solver | E01–E03 | **G1**: 2-OS build, 20 validation rules, MMS + Stefan pass |
| **Q2 · ML core** | W14–W26 | MatBench, CALPHAD features, mechanical properties, defect CV | E04–E06 | **G2**: 2 benchmark tables, 3 model cards + intervals, Kaggle notebook |
| **Q3 · CFD & microstructure** | W27–W39 | 2D FVM, SIMPLE, macrosegregation, MPI, phase field | E07–E08 | **G3**: 5 V&V reports, V&P benchmark reproduced, scaling ≥0.6 |
| **Q4 · AM & release** | W40–W52 | Melt pool, AM-Bench, surrogate, ICME, `v1.0.0` | E09–E12 | **G4**: DOI, 1 reproduction command, preprint |

### Dependencies (weekly)

```
W01─04 infra ──► W05─08 data ──► W18─22 CALPHAD/ML ──► W47─48 ICME
                     │                  ▲                  ▲
                     └──► W14─17 MatBench┘                  │
W03─────► W09─13 solver 1D ──► W27─35 CFD 2D ──────────────┤
                                     └──► W36─38 phase-field
                                     └──► W40─44 AM-Bench ─┘
W49─52 release ◄── all epics
```

### Weekly cadence (10–12 hours/week)

- **Monday** (1.5 hours): choose sprint scope + read 1 paper + write a "definition of done" issue.
- **Tuesday–Thursday** (2 hours/day): implementation + tests.
- **Friday** (2 hours): automated figures, README, benchmark, `wNN` tag.
- **Sunday** (1 hour): sprint note `docs/sprints/wNN.md` + next week's plan.
- **Review week** (W13/W26/W39/W52): quarterly gate + retro + slip buffer.

> Weekly DoD: 1 PR merged · green tests · 1 new artifact · 1 README paragraph · 1 sprint note · `wNN` tag. If any one is missing, the sprint is not complete.

> If time is tight, **trim epic E06 (CV) or E08 (phase field)**; do not trim E03/E07 (those are your *differentiators*) and do not trim E12 (that is what makes the portfolio readable).

---

## 9. Repository architecture & engineering standards

```
Metallurgy Project/
├── README.md                 # entry point: narrative + map of 12 projects + badges
├── GRAND_PLAN.md             # this document
├── CITATION.cff
├── LICENSE
├── pyproject.toml            # metalkit
├── fpm.toml                  # libthermo
├── pixi.toml / environment.yml
├── Dockerfile
├── justfile                  # make all / make figures / make test
├── .github/workflows/ci.yml  # gfortran+ifx, pytest, pFUnit, nbval
├── data/
│   ├── SOURCES.md            # URL, license, checksum, citation
│   ├── catalog.yml
│   └── raw/                  # DVC tracked, not Git
├── src/
│   ├── metalkit/             # Python package
│   └── fortran/libthermo/    # modules: mesh, fvm, enthalpy, solvers, io_hdf5
├── tests/                    # pytest + pFUnit
├── cases/                    # one folder per simulation + case.yml
│   └── ingot_2d/case.yml
├── notebooks/                # EDA & exploration (not production)
├── workflows/                # snakemake / prefect DAG (P10)
├── papers/
│   ├── references.bib
│   └── notes/
├── benchmarks/               # V&V tables, GCI, scaling, MatBench scores
├── figures/                  # ALL generated by script, never edited manually
├── dashboards/               # streamlit
└── docs/                     # mkdocs + vv_template.md + model_card.md
```

### Mandatory conventions

- **Units**: SI internally in solvers; `pint` in Python; `case.yml` stores original units + conversions.
- **Simulation metadata** (`case.yml`): `mesh`, `dt`, `t_end`, `solver_version`, `compiler`, `flags`, `seed`, `properties`, `bc`, `reference_paper`, `checksum_output`. Without this, simulation results are meaningless.
- **Random numbers**: global seed in config, recorded in every artifact.
- **Versions**: Fortran solvers and ML models are versioned; old results are not overwritten, they are archived per tag.
- **Figures**: `figures/*.py` → `figures/*.png`. No manually drag-and-dropped PNGs.
- **Per-project README** (template in Appendix A) always has a **Limitations** section.

---

## 10. V&V & uncertainty standards (often overlooked)

| Level | Question | Method | Artifact |
|---|---|---|---|
| **Code verification** | Does the code solve the equations correctly? | Method of Manufactured Solutions, order-of-accuracy test, mass/energy conservation | `benchmarks/mms.md` |
| **Solution verification** | Is discretization error quantified? | 3 grids + Richardson extrapolation / GCI | `benchmarks/gci.md`, grid table |
| **Validation** | Do the equations represent real physics? | Compare against R16 (numerical), R29 (analytical), NIST AM-Bench (uncertainty-annotated experiment) | `benchmarks/validation.md` + error bars |
| **Model/ML UQ** | How much do we trust predictions outside the data? | conformal prediction, bootstrap, ensemble, domain-of-validity statement | `docs/model_card.md` |
| **Cross-code** | Are our own solvers consistent? | Fortran vs OpenFOAM / FEniCSx / PRISMS-PF on identical cases | difference plot + tolerance |

Golden rule: **write error bars on every number compared with experiments.** AM-Bench has annotated uncertainty — use it, do not ignore it. Refer to Oberkampf & Roy (R31) and ASME V&V 20 for terminology (do not confuse "verification" and "validation").

---

## 11. Portfolio presentation strategy

### 11.1 Format of each project page (GitHub Pages)

```
[Hero figure: 1 image, generated automatically]
Title · 1-sentence problem · badges (CI | DOI | data license)
3 key metrics (number + error bar + source)
"Why this is hard" — 2 sentences
"Validation" — comparison table against paper/experiment
"Reproduction" — 1 code block (docker run / make ...)
"References" — 2–4 citations + explanation of their use
"Limitations" — honest
```

### 11.2 Skill → evidence matrix for the CV

| CV claim | Evidence |
|---|---|
| Machine learning ( supervised, CV, UQ ) | P2, P3, P5 + MLflow runs + model cards |
| Numerical modelling / PDE / FVM | P6, P7 + MMS & GCI reports |
| Modern Fortran + HPC | P6, P7, P11 + `fpm.toml` + scaling plot |
| CFD & multiphase | P7, P9 + OpenFOAM cross-check |
| Materials informatics / CALPHAD | P1, P2, P4, P10 + pymatgen/matminer/pycalphad |
| Data engineering & MLOps | P0, P10, P11 + DVC + CI |
| Scientific writing | P12 + `papers/notes/` |

### 11.3 External channels

- **GitHub**: 1 main repo + strong README + releases + DOI.
- **Kaggle**: P3 and P1 notebooks (datasets & competition), proof of being able to work in a public ecosystem.
- **Zenodo**: DOI for the `v1.0.0` toolkit and preprint.
- **LinkedIn / personal site**: 3 technical articles; avoid excess jargon, show figures & numbers.
- **Upstream contributions**: at least 1 accepted PR (docs, bug, test) to `matminer` / `fpm` / `pycalphad` — the cheapest yet most trusted collaboration signal.

---

## 12. Risks & mitigation

| Risk | Impact | Mitigation |
|---|---|---|
| Data licenses (MP non-commercial, OQMD ODbL, Kaggle competition rules) | Portfolio cannot be used by industry | `data/SOURCES.md` + choose AFLOW/JARVIS/NIST for parts you want to use freely |
| Fortran/CFD toolchain on Windows | Time spent on setup | WSL2 + Docker from day 1; CI on Linux; separate Windows job |
| ML overclaiming (high R² but violating physics) | Loss of credibility in front of metallurgy engineers | Monotonic constraints, SHAP cross-check, domain-of-validity, conformal interval |
| Scope creep (12 projects is too many) | Nothing gets finished | Tiers F→C→S; Definition of Done per project; P8/P3 may be cut |
| Heavy computation (3D CFD, phase field) | Slow / needs GPU | Start in 2D, small grids, AMR, surrogates (P4/P9), keep small cases for CI |
| NIMS 360 data is small & cannot be freely redistributed | Hard for others to reproduce | Keep *provenance + regeneration script*, use truly public MatBench/AM-Bench as primary datasets |
| Own solver "correct but doesn't match the paper" | Frustration | Verify analytically first (Stefan/Rosenthal), then benchmark against the paper; document assumptions (2D, Boussinesq, no shrinkage) |
| Forgetting citations | Academic ethics | `CITATION.cff` + `papers/references.bib` + citation checklist in the README template |

---

## 13. Definition of Done & portfolio KPIs

**A project is complete when:**
- [ ] Complete paper-format README (including **Limitations**)
- [ ] `data/SOURCES.md` updated for the datasets used
- [ ] At least 1 journal reference cited *and its use explained*
- [ ] At least 1 validation number with error bar / benchmark
- [ ] `tests/` green + CI green
- [ ] All figures regenerated by script
- [ ] 1 reproduction command actually tried from a clean state
- [ ] Version tag + entry in `CHANGELOG.md`

**Final KPIs (12 months):**
- 12 projects, 1 repo, ≥1 DOI, ≥1 preprint, ≥1 upstream PR accepted
- ≥3 technical articles, 1 live dashboard, 1 demo video
- ≥5 documented V&V reports (MMS, GCI, analytical validation, experimental validation, cross-code)
- 100% of numbers on the site have provenance

---

## 14. First sprint (W01) — starting today

W01 target: **repo skeleton** with narrative README, license, `CITATION.cff`, and folder structure. Complete = `w01` tag.

| Day | Concrete action |
|---|---|
| 1 | `git init`, folder structure §9, 1-paragraph narrative `README.md`, `LICENSE`, `.gitignore`, `justfile` |
| 2 | `CITATION.cff`, empty `data/SOURCES.md`, `docs/sprints/w01.md` from template, "W01 DoD" issue |
| 3 | Read R01 (Olson 1997) + R16 (Voller & Prakash); fill in `papers/references.bib` + 2 notes |
| 4 | `docs/index.md` map of 12 epics + 52 sprints (link to `WEEKLY_PLAN.md`) |
| 5 | Review: README understandable by an outsider within 60 seconds; `w01` tag; write sprint note |

**W02 follows immediately:** WSL2 + `gfortran`/`fpm` 0.12, `pixi` environment, `Dockerfile`, CI hello-world.

---

## Appendix A — Project README template (v2.0 case-driven)

> The six mandatory sections below are enforced by the case gate in
> [`CASES.md`](CASES.md) §7. Every repository README follows them. Journal DOIs
> and manual download links are in [`JOURNALS.md`](JOURNALS.md).

```markdown
# CNN · Case title

> One sentence: the real industrial problem + evidence level (A or B).

## Industrial problem
Name the industrial situation (plant, process, component) and why it costs money.

## Data (no plant data)
State the evidence level. List ONLY open datasets and credible journals,
with `data/SOURCES.md` entry, checksum and licence.
For B-level cases include the exact disclaimer from CASES.md section 1:
"The plant numbers quoted here are from [citation] and were NOT independently
reproduced. Our model was exercised on [open surrogate]; our result is [number],
comparable in method only, not in plant validation."

## Tool chain
The tools used to solve the case (from CASES.md section 2).

## Journal references
Minimum 3 entries. Each MUST state which number or law it validates.
- [R16] Voller & Prakash (1987), DOI 10.1016/0017-9310(87)90317-6 —
  enthalpy-porosity benchmark for the shell-growth check, Figure X.
- [R31] Oberkampf & Roy (2010) — MMS/GCI terminology and procedures.
- [D01] UCI Steel Plates Faults — open dataset, checksum in SOURCES.md.
Download links: JOURNALS.md. Never commit publisher PDFs.

## Methods
Key equations, assumptions (2D? Boussinesq? no shrinkage?), discretisation,
hyperparameters, seed, solver/library versions.

## Validation & claims
| Quantity | This model | Reference | Difference | Uncertainty |
Error bars required. Separate digitisation error from model error.
State explicitly which numbers are ours and which are external literature.

## Results
Hero figure + 3 key metrics. Link to figures/CNN_*.py.

## Reproduction
    docker compose run --rm cnn
    # or
    make cnn

## Limitations
Honest: composition range, 2D, no shrinkage, 360-sample dataset,
no plant validation, no certified-life claim, etc.
```

## Appendix B — `case.yml` template

```yaml
case_id: ingot_2d_benchmark_01
reference_paper: "R17 Bennon & Incropera (1987)"
solver: libthermo@v0.3.0
compiler: {name: gfortran, version: "13.2", flags: "-O2 -fopenmp"}
grid: {nx: 120, ny: 200, type: uniform}
time: {dt: 0.05, t_end: 600.0, unit: s}
physics:
  model: continuum_binary
  buoyancy: boussinesq
  mushy: carman_kozeny
  shrinkage: false
properties:
  alloy: "Al-4.5wt%Cu"
  rho: {value: 2700, unit: kg/m^3}
  cp: {value: 900, unit: J/(kg K)}
  k: {value: 200, unit: W/(m K)}
  latent_heat: {value: 3.9e5, unit: J/kg}
boundary_conditions: {left: cool_convective, right: adiabatic, top: adiabatic, bottom: adiabatic}
seed: 20261123
output: {format: hdf5, path: cases/ingot_2d/out.h5, checksum: sha256:...}
```

---

### Closing note

This plan is deliberately **heavy on the physics side**, because that is the rarest thing in data science candidates. If you want, the most useful next step is for me to build a **P0 + P6 starter repo** (folder structure, `fpm.toml`, `pyproject.toml`, CI, and a 1D solver skeleton that already passes MMS) so that days 1–7 above can simply be executed.

All references in §6 were verified to exist as of 23 November 2026; before adding them to `CITATION.cff`, still confirm the final DOI on the publisher's page (especially R06, R14, R15, R23, R24, R25, R26, R28, R29, which are book/classic references).
