# WEEKLY PLAN — 52 Sprints, 1 Year, 1 Deliverable per Week

> Companion to `GRAND_PLAN.md`. Version 1.1 · 24 November 2026
> Ground rule: **one week = one sprint = one deliverable that is finished, passes tests, and is tagged.**

> ## ⚠ Revision notice — v2.0 case-driven restructuring (24 November 2026)
>
> The sprint **discipline** in this document is unchanged, but the **content** of
> each sprint is now driven by an industrial case, not by a tool-building epic.
> **[`CASES.md`](CASES.md)** is authoritative: 12 cases `C01`–`C12`, one per
> repository, four weeks each, with review weeks W13, W26, W39, W52.
> **[`JOURNALS.md`](JOURNALS.md)** lists the papers to download before each case.
>
> | Case | Weeks | Repository | Case | Weeks | Repository |
> |---|---|---|---|---|---|
> | C01 | W01–W04 | E01 | C07 | W27–W30 | E07 |
> | C02 | W05–W08 | E02 | C08 | W31–W34 | E08 |
> | C03 | W09–W12 | E03 | C09 | W35–W38 | E09 |
> | C04 | W14–W17 | E04 | C10 | W40–W43 | E10 |
> | C05 | W18–W21 | E05 | C11 | W44–W47 | E11 |
> | C06 | W22–W25 | E06 | C12 | W48–W51 | E12 |
>
> Review / slip weeks: W13, W26, W39, W52. §3 below keeps the original
> tool-oriented sprint table; where it conflicts with the case map above, the
> case map wins. Two extra rules now apply to every sprint and every case:
>
> 1. **No plant data.** Only open datasets and credible journals; evidence level
>    A or B must be declared in `data/SOURCES.md` before any figure is generated
>    (`CASES.md` §1). B cases must carry the exact disclaimer sentence.
> 2. **Journal references per case.** Before a case tag `cNN` is created, the
>    case README must contain Industrial problem, Data (no plant data), Tool
>    chain, Journal references (>= 3 IDs, each stating what it validates),
>    Validation & claims, and Limitations (`CASES.md` §7).
>
> Year 2 (`W53`–`W104`) continues with `Y2-C01`–`Y2-C12` in
> [`YEAR2_PLAN.md`](YEAR2_PLAN.md), using the same 12 repositories.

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

## 3. Table of 52 sprints (case-driven, v2.0)

Each week advances **one industrial case** from [`CASES.md`](CASES.md). The
`Ref` column gives the journal reference(s) to have downloaded **before** the
sprint starts — see [`JOURNALS.md`](JOURNALS.md) §6 for the per-case list.
Evidence levels: **A** = open data with our own numbers; **B** = journal plant
numbers quoted as external literature only (no plant data available).

### Q1 · Cases C01–C03 — "can reproduce, can measure" (W01–W13)

| W | Case | Sprint | Concrete deliverable | Ref | Evidence |
|---|---|---|---|---|---|
| **W01** | C01 | Reproducibility audit setup | Folder structure, case-driven `README.md` with `## Journal references`, `LICENSE`, `CITATION.cff`, `justfile`, `data/SOURCES.md` | R07, R08 | A |
| **W02** | C01 | Locked environment | `pixi.toml` / `environment.yml`, `Dockerfile`, CI (Python + Fortran build) on Ubuntu + Windows | R31 | A |
| **W03** | C01 | Baseline reproduction attempt | Reproduce one published steel-property score from D01/D04; document what fails and why | R07, Y2R12 | A |
| **W04** | C01 | Case report + `metalkit` | `metalkit` CLI + pytest, provenance manifest, `c01` tag, 1-page reproducibility audit with reproduced vs external numbers | R08, R31, D01 | A |
| **W05** | C02 | Ingest mill inspection data | UCI Steel Plates Faults loader + `pandera` schema + 5 validation tests | D01, R09 | A |
| **W06** | C02 | Units & leakage | `pint` layer, wt% conversion, `Sigma=100` check, duplicate/leakage detection | R07, R09 | A |
| **W07** | C02 | Quality gate | 20+ schema rules, checksum manifest, `data/catalog.yml`, HTML quality report | R07, Y2R12 | A |
| **W08** | C02 | Before/after case report | Show the effect of cleaning on a classifier; corrupt-copy rejection test; `c02` tag | D01, D02 | A |
| **W09** | C03 | Mesh + diffusion (Fortran) | Structured 1D/2D grid, ghost cells, FVM diffusion, indexing tests | R16, R20 | A |
| **W10** | C03 | MMS order-of-accuracy | Manufactured solution test, observed order report (target approx. 2) | R31, R20 | A |
| **W11** | C03 | Stefan verification | Transient implicit stepping; front position vs analytical Stefan solution, error < 1% | R16, R19 | A |
| **W12** | C03 | 1D enthalpy–porosity | Latent-heat source + Darcy mushy source, energy conservation < 0.5%, GCI table, `c03` tag | R16, R17, R31 | A |
| **W13** | — | **Q1 Review** | Gate G1: build on 2 OS, MMS + Stefan reports; 1-page retrospective; re-plan Q2 | R31 | — |

### Q2 · Cases C04–C06 — "honest predictions from open data" (W14–W26)

| W | Case | Sprint | Concrete deliverable | Ref | Evidence |
|---|---|---|---|---|---|
| **W14** | C04 | MatBench harness | Loader for 3 tasks, official 5-fold split, MLflow logging, dummy baseline | R08, D04 | A |
| **W15** | C04 | Composition baseline | `matminer` features -> RF & XGBoost, score table vs leaderboard | R02, R06, R07 | A |
| **W16** | C04 | Featurization study | Structure vs composition features, data-scale comparison, SHAP | R04, R05, R08 | A |
| **W17** | C04 | Screening case report | Ranked shortlist with intervals, model card, domain-shift warning, `c04` tag | R08, D08 | A |
| **W18** | C05 | BOF endpoint (B case) | Hybrid heat/mass-balance + ANN on open surrogate; B-level disclaimer; external 3.7% / 9.77% cited only | Y2R01, R13 | B |
| **W19** | C05 | Blast-furnace silicon | Leakage-safe time split + XGBoost + conformal intervals; external 91% cited only | Y2R02, R12 | B |
| **W20** | C05 | EAF slag foaming | LSTM vs tabular baseline, sensitivity pruning, SHAP; external RMSE/R2 cited only | Y2R03, R12 | B |
| **W21** | C05 | NIMS fatigue (A case) | `pycalphad` features, XGBoost, conformal coverage, error-modality plot, 4 model cards, `c05` tag | R09, R10, Y2R12, D05 | A |
| **W22** | C06 | Severstal EDA + baseline | RLE decoder, mask builder, U-Net baseline, initial per-class Dice | Y2R14, D03 | A |
| **W23** | C06 | Training + imbalance | Augmentation, class-imbalance handling, per-class Dice, confusion matrix | Y2R11 | A |
| **W24** | C06 | Failure analysis | Error gallery of small/faint defects, inference timing on one declared device | D02, Y2R11 | A |
| **W25** | C06 | Case report | Limitations section, competition terms in `data/SOURCES.md`, `c06` tag | Y2R14 | A |
| **W26** | — | **Q2 Review** | Gate G2: 2 benchmark tables + 3 model cards; retrospective; re-plan Q3 | R31 | — |

### Q3 · Cases C07–C09 — "verified physics" (W27–W39)

| W | Case | Sprint | Concrete deliverable | Ref | Evidence |
|---|---|---|---|---|---|
| **W27** | C07 | 2D convection–diffusion | Upwind + QUICK schemes, Peclet sweep, accuracy and stability tests | R20, R16 | A |
| **W28** | C07 | SIMPLE + verification | Pressure–velocity coupling, lid-driven cavity check, energy/solute conservation | R20, R17 | A |
| **W29** | C07 | Solute + particles | Bennon–Incropera species transport, Lagrangian inclusion tracking, capture criterion | R17, R18, Y2R04 | A |
| **W30** | C07 | Segregation case reports | Digitised 231 t profiles with stated uncertainty, GCI, cross-code comparison, B-level disclaimers, `c07` tag | Y2R05, Y2R06, Y2R16, R31 | A + B |
| **W31** | C08 | Grain growth verification | Phase-field / PRISMS-PF case, `d^n - d0^n = Kt` exponent check | R22, R24 | A |
| **W32** | C08 | Dendrites + anisotropy | Growth anisotropy, Ivantsov check, tip-radius analysis | R23, R21 | A |
| **W33** | C08 | Coupling from C07 | Thermal-history handoff from C07 field via HDF5, one end-to-end run | R21, R22 | A |
| **W34** | C08 | Case report | Mesh convergence, PRISMS-PF comparison, V&V note, `c08` tag | R22, R31 | A |
| **W35** | C09 | Melt-pool solver + Rosenthal | Fortran FVM heat flow, analytical weld-pool verification | R29, R27 | A |
| **W36** | C09 | AM-Bench calibration | Seven-condition IN718 case, absorptivity calibration on training conditions | R30, Y2R15, D06 | A |
| **W37** | C09 | Held-out validation | >= 1 held-out condition, per-condition errors, GCI and error bars | R30, Y2R09 | A |
| **W38** | C09 | Defect classifier + report | PINN surrogate + CNN-LSTM, per-class F1, ablation, `c09` tag | Y2R10, R28 | A |
| **W39** | — | **Q3 Review** | Gate G3: 5 V&V reports + scaling plot; retrospective; re-plan Q4 | R31 | — |

### Q4 · Cases C10–C12 — "become an auditable product" (W40–W52)

| W | Case | Sprint | Concrete deliverable | Ref | Evidence |
|---|---|---|---|---|---|
| **W40** | C10 | Phase kinetics | JMAK + Koistinen–Marburger property table with uncertainty | R26 | A |
| **W41** | C10 | FEM + Oyane damage | Thermal–phase–stress coupling, V-notch damage map, threshold sensitivity | Y2R08 | A + B |
| **W42** | C10 | Mesh + digitisation | Mesh convergence, digitised distortion benchmark with separate uncertainty | Y2R07 | B |
| **W43** | C10 | Inverse design case report | Surrogate vs full model error, distortion-vs-hardness Pareto front, "not certified life" caveat, `c10` tag | Y2R07, R26 | A + B |
| **W44** | C11 | H2 fatigue reproduction | ANN + RF on public D07 data, commit hash pinned, original split kept | Y2R13, D07 | A |
| **W45** | C11 | Interpolation stress test | Unseen-pressure degradation reported, conformal bands, Paris-law comparator | Y2R13, R03 | A |
| **W46** | C11 | ICME DAG | Snakemake/Prefect chain, provenance manifest, `make all`, full-physics re-check | R01, R31 | A |
| **W47** | C11 | Case report | Per-grade parity plots, integrity caveat, not a fitness-for-service certificate, `c11` tag | Y2R13, R01 | A |
| **W48** | C12 | Evidence audit | Table of reproduced vs external numbers for C01–C11, V&V audit against R31 | R31, R05, Y2R12 | A |
| **W49** | C12 | Bibliography + figures | Complete `JOURNALS.md` checklist, `references.bib`, script-regenerated figures | R07, R01 | A |
| **W50** | C12 | `v1.0.0` release | Tag, Zenodo DOI, CI green on 2 OSes, 12 paper-format case READMEs | R07, R31 | A |
| **W51** | C12 | Preprint + site | Cross-case article draft, portfolio site regenerated by script | R01, R05 | A |
| **W52** | — | **G4 / Final** | Clean-state third-party reproduction, publish, CV skill-evidence matrix, year-long retrospective, `c12` tag | R31 | — |

**Case tags** `c01`–`c12` are created only after the six mandatory README sections
in [`CASES.md`](CASES.md) §7 are complete. Review weeks (W13, W26, W39, W52)
double as slip buffers — do not use them to add features.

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

