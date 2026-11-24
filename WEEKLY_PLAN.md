# WEEKLY PLAN — 52 Sprints, 1 Year, 1 Deliverable per Week

> Companion to `GRAND_PLAN.md`. Version 1.1 · 24 November 2026
> Ground rule: **one week = one sprint = one deliverable that is finished, passes tests, and is tagged.**

---

## 0. Why not "52 separate projects"

If 52 weeks are filled with 52 independent projects, the result is 52 half-finished folders — and that is actually a bad signal to reviewers. What industry (and labs) use is **weekly sprints on top of larger epics**.

So the structure has three layers:

```
52 SPRINTS (weekly, shippable)
        ↓ compose into
12 EPICS (large modules, 3–9 weeks)
        ↓ compose into
1 PORTFOLIO (one ICME narrative, one repo, one DOI)
```

What you show people is not "52 projects", but:
- **52 release tags** `w01`…`w52` → proof of a year of consistency
- **52 one-page sprint notes** in `docs/sprints/` → proof of how you think
- **12 epics** with paper-format READMEs → proof of depth
- **1 repo + 1 DOI + 1 preprint** → proof you can finish things

---

## 1. Sprint contract (weekly DoD, non-negotiable)

Every Sunday evening, a sprint is considered complete only if **all six** of these are present:

- [ ] **1 PR merged** (not 1 giant commit) — PR title = sprint title
- [ ] **Green tests** — `pytest` and/or `fpm test`; CI is not red
- [ ] **1 new artifact** — module, benchmark table, figure, V&V report, or model card
- [ ] **1 paragraph in the README** of the relevant epic (what changed, what numbers were obtained)
- [ ] **1 sprint note** in `docs/sprints/wNN.md` (template in §4)
- [ ] **Tag `wNN`** + `CHANGELOG.md` entry

If any one is missing → the sprint is **not** complete, even if the code runs.

### Time budget (assumption: 10–12 hours/week)

| Day | Duration | Activity |
|---|---|---|
| Monday | 1.5 hours | Choose scope + read 1 paper + write the sprint's "definition of done" issue |
| Tuesday–Thursday | 2 hours/day | Implementation + tests (TDD where possible) |
| Friday | 2 hours | Automatic figures, README, benchmark, `wNN` tag |
| Sunday | 1 hour | Sprint note + plan for next week |

> If you have 20 hours/week, don't add sprints — **deepen the existing sprints** (add test cases, add error bars, add benchmarks). It's the quality per sprint that makes this portfolio win.

---

## 2. 12 Epics → 52 Sprints

| Epic | Name | Sprints | Epic output |
|---|---|---|---|
| **E01** | Infra & toolchain | W01–W04 | Repo builds on 2 OSes, CI green |
| **E02** | Data lake & quality gate | W05–W08 | `metalkit ingest/validate` + quality report |
| **E03** | Core Fortran solver (1D/2D) | W09–W13 | Solver verified with MMS + Stefan |
| **E04** | MatBench benchmark | W14–W17 | Official score table + featurization report |
| **E05** | CALPHAD features & mechanical properties | W18–W22 | P2 model + model card + UQ |
| **E06** | Computer vision for steel defects | W23–W26 | Per-class Dice segmentation + demo |
| **E07** | 2D CFD & macrosegregation | W27–W35 | P6 complete + P7 + cross-code |
| **E08** | Phase-field microstructure | W36–W39 | Grain growth + dendrites + coupling |
| **E09** | LPBF melt pool & AM-Bench | W40–W44 | Validation with error bars + surrogate |
| **E10** | Heat treatment & inverse design | W45–W46 | Surrogate + Pareto front |
| **E11** | ICME end-to-end | W47–W48 | One command → report |
| **E12** | Release, paper, portfolio | W49–W52 | `v1.0.0` + DOI + preprint + site |

**Review weeks** (W13, W26, W39, W52) double as a **buffer**: if a sprint slips, move it here. That's 4 safe weeks — don't use them to add features.

---

## 3. Table of 52 sprints

The **Ref** column = the sprint's main journal reference (see `GRAND_PLAN.md` §6).

### Q1 · Foundations — "can build, can measure" (W01–W13)

| W | Sprint | Concrete deliverable | Ref |
|---|---|---|---|
| **W01** | Repo skeleton | Folder structure §9, narrative `README.md`, `LICENSE`, `CITATION.cff`, `.gitignore`, `justfile` | R01 |
| **W02** | Reproducible environment | `pixi.toml`/`environment.yml`, `Dockerfile`, CI hello-world (Python + Fortran build) | R31 |
| **W03** | `libthermo` skeleton | `fpm new`, `fpm.toml`, `stdlib`, 1 unit test with `test-drive`/`pFUnit`, CI matrix ubuntu+windows | R16 |
| **W04** | `metalkit` skeleton | `pyproject.toml`, CLI `metalkit --help`, pytest, pre-commit, docs stub | R06 |
| **W05** | Ingest tabular dataset #1 | UCI Steel Plates Faults loader + `pandera` schema + 5 validation tests | R07 |
| **W06** | Ingest tabular dataset #2 | MatBench `matbench_steels` + transcription of 360 NIMS samples + `data/SOURCES.md` + checksums | R09 |
| **W07** | Unit & composition safety | `pint` layer, wt%↔at% normalization, `Σ=100` check, 15 edge-case tests | R06 |
| **W08** | Quality report + dashboard | CLI `metalkit report` → HTML quality report; **E02 complete**, tag `v0.1-data` | R07 |
| **W09** | Mesh module (Fortran) | Structured 2D grid, ghost cells, indexing test, VTK export | R16 |
| **W10** | Diffusion operator + MMS | Steady 1D FVM diffusion, accuracy order test (target ≈2), MMS report | R20 |
| **W11** | Transient + Stefan | Implicit time stepping, verification against Stefan/Neumann solution (error <2%) | R16 |
| **W12** | 1D enthalpy-porosity | Latent heat source + `f_l(T)`, verification of front position vs analytical | R16, R19 |
| **W13** | **Q1 Review** | Tag `v0.2-solver`, first GCI report, 1-page retrospective, re-plan Q2 | R31 |

### Q2 · ML core — "honest predictions" (W14–W26)

| W | Sprint | Concrete deliverable | Ref |
|---|---|---|---|
| **W14** | MatBench harness | Loader for 3 tasks + **official split** 5-fold + MLflow logging + dummy baseline score | R08 |
| **W15** | Composition baseline | Magpie composition features → RF & XGBoost, score table vs leaderboard | R07, R08 |
| **W16** | Structure features & GNN | `matminer` structure featurizer + `matgl` (MEGNet/CGCNN), comparison of data scales | R08, R04 |
| **W17** | MatBench report | "When GNN wins" + SHAP + **E04 complete**, public notebook | R08, R05 |
| **W18** | pycalphad basics | Read TDB, compute phase fractions vs T, plot binary phase diagram, numerical tests | R13 |
| **W19** | CALPHAD feature generator | Features: phase fractions, driving force, solvus, T-solidus/liquidus → feature table | R13, R12 |
| **W20** | P2 dataset + ablation | Merge NIMS + CALPHAD features; 3-level ablation experiment (composition / +CALPHAD / +process) | R09, R10 |
| **W21** | P2 model + UQ | XGBoost + conformal 90% + Hall–Petch monotonicity check + model card; tag `v0.2-ml` | R09, R25 |
| **W22** | Fatigue & Weibull | NIMS fatigue subset: Weibull + interval calibration, benchmark vs Choi (2019) | R10, R31 |
| **W23** | Severstal EDA + baseline | RLE decoder + mask builder + U-Net baseline + initial Dice | R05 |
| **W24** | Training + per-class Dice | Augmentation, imbalance handling, per-class evaluation, confusion matrix | R05 |
| **W25** | Deploy + publication | ONNX inference + Streamlit demo + public Kaggle notebook; **E06 complete** | R05 |
| **W26** | **Q2 Review** | 3 final model cards, 2 benchmark tables, retrospective, re-plan Q3 | R31 |

### Q3 · CFD & microstructure — "verified physics" (W27–W39)

| W | Sprint | Concrete deliverable | Ref |
|---|---|---|---|
| **W27** | 2D convection–diffusion | Upwind + QUICK schemes, accuracy & stability tests (Peclet sweep) | R20 |
| **W28** | SIMPLE + lid-driven cavity | Pressure–velocity coupling, verification against Ghia et al. benchmark | R20 |
| **W29** | Natural convection | Natural convection cavity, verification against de Vahl Davis benchmark | R16 |
| **W30** | 2D enthalpy-porosity | Reproduction of Voller & Prakash (1987) benchmark figure — **P6 headline number** | R16 |
| **W31** | I/O & automatic figures | HDF5 output, `pyvista`/ParaView pipeline, `make figures`; **E03 complete**, tag `v0.3-solver` | R16 |
| **W32** | MPI + scaling | Domain decomposition + halo exchange, strong/weak scaling on 1–32 cores | R20 |
| **W33** | Species transport | Bennon–Incropera: species equations + coupling with binary phase diagram | R17, R18 |
| **W34** | 2D macrosegregation | Binary ingot case, centerline profile vs literature, segregation map | R17, R18 |
| **W35** | Cross-code verification | Identical case in OpenFOAM, report of differences + tolerance; tag `v0.4-cfd` | R31 |
| **W36** | Grain growth (Allen–Cahn) | FiPy/FEniCSx implementation, verification of `dⁿ − d₀ⁿ = Kt` | R22, R24 |
| **W37** | Dendrites + anisotropy | Growth anisotropy, Ivantsov check, tip radius analysis | R23 |
| **W38** | Coupling P7 → P8 | Temperature field handoff via HDF5, 1 end-to-end case | R22, R21 |
| **W39** | **Q3 Review** | Bundle of 5 V&V reports, scaling plot, retrospective, re-plan Q4 | R31 |

### Q4 · AM, flagship, release — "become a product" (W40–W52)

| W | Sprint | Concrete deliverable | Ref |
|---|---|---|---|
| **W40** | Rosenthal verification | Analytical melt pool solution + solver limit check | R29 |
| **W41** | Marangoni + recoil | Surface tension gradient + recoil pressure, stability test | R27, R28 |
| **W42** | AM-Bench setup + calibration | IN625/IN718 case per NIST geometry, absorptivity calibration | R30 |
| **W43** | AM-Bench validation | Width/depth table vs measurements **with error bars**; `v0.5-am` | R30, R27 |
| **W44** | Melt pool surrogate | GP/NN from CFD data: process → geometry, error <5%; **E09 complete** | R30, R04 |
| **W45** | Heat treatment generator | JMAK + Koistinen–Marburger + pycalphad → validated synthetic dataset | R26 |
| **W46** | Surrogate + inverse design | Surrogate <2 HRC, NSGA-II optimization, interactive Pareto front; **E10 complete** | R26, R01 |
| **W47** | ICME orchestration | `snakemake` DAG for a small case: CALPHAD → CFD → ML → report | R01 |
| **W48** | ICME end-to-end | `make all` + provenance manifest (hash, solver versions); **E11 complete** | R01, R31 |
| **W49** | Packaging | `metalkit` ready for PyPI/conda, `libthermo` ready for fpm registry, mkdocs+FORD docs | R06, R13 |
| **W50** | v1.0.0 release | Tag `v1.0.0`, Zenodo DOI, CI green on 2 OSes, 1 upstream PR accepted | R07 |
| **W51** | Preprint + site | Preprint draft, 12-page project, 12 automatic hero figures | R01 |
| **W52** | **Final** | Successful reproduction from clean state, publish, CV matrix, year-long retrospective | R31 |

---

## 4. Sprint note template (`docs/sprints/wNN.md`)

```markdown
# WNN · <sprint title>

**Epic:** E0X · **Tag:** wNN · **Date:** YYYY-MM-DD
**Reference:** Rx (what was taken: equation / number / benchmark)

## Promised scope
- [ ] ...

## What was actually completed
- ...

## Numbers
| Quantity | Value | Reference | Difference |
|---|---|---|---|
(for V&V sprints, error / error bars are mandatory)

## What failed / was not completed
- ... (be honest; this is the most useful part in an interview)

## Technical decisions
- ...

## Next week
- ...
```

---

## 5. Slip rules (so it doesn't fall apart in month 4)

1. **Wednesday**: if new scope is 30% underway, cut scope by 30% **now** — don't wait until Friday.
2. **Maximum 1 week carry-over.** Two consecutive sprints slip → use the review week as a buffer, don't let them pile up.
3. **Never** catch up by lowering the DoD standard (tests, figures, error bars). Better a small but clean sprint.
4. If slippage > 3 sprints in one quarter: cut one whole epic. Candidates for cutting: E06 (CV) or E08 (phase-field) — **not** E03/E07 (the differentiators) or E12 (what makes the portfolio readable).
5. At the end of each quarter, write 5 lines: what was slowest, why, and what was removed.

---

## 6. Quarterly gates (must pass before moving on)

| Gate | Week | Passing criteria |
|---|---|---|
| **G1** | W13 | Repo builds on 2 OSes; data lake has 20 validation rules; 1D solver passes MMS + Stefan |
| **G2** | W26 | 2 official MatBench tables; 3 model cards with intervals; 1 public Kaggle notebook |
| **G3** | W39 | 5 V&V reports; Voller & Prakash benchmark reproduced; MPI scaling ≥0.6 on 8 cores |
| **G4** | W52 | `v1.0.0` + DOI; 1 reproduction command succeeds from clean state; preprint submitted |

If a gate is not passed, **do not** move on to the next quarter assuming "we'll catch up later". Fix it first — the gates are what keep the portfolio's quality consistent.

---

## 7. What people see after 52 weeks

- **GitHub**: 52 tags, ~52 PRs, 12 epic folders, green CI, 1 release + DOI
- **Documentation**: 52 sprint notes + 12 paper-format READMEs + 5 V&V reports
- **External proof**: 1–2 public Kaggle notebooks, 1 upstream PR, 1 preprint, 1 live dashboard
- **Interview narrative**: "I built an ICME pipeline over a year, one sprint per week, and here are its validation numbers" — far stronger than "I have 52 repos".

---

## 8. What comes after W52

Year 2 is specified in [`YEAR2_PLAN.md`](YEAR2_PLAN.md): twelve real industrial
case studies in `W53`–`W104`, using the same 12 repositories. Weekly tags
continue (`w53`–`w104`), and each completed case gets a `c01`–`c12` tag in its
primary repository. Do not start Year 2 before gate G4 has passed.

