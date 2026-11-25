# Computational Metallurgy Portfolio — Workspace

A two-year, weekly-sprint portfolio in which **every project is a real industrial
metallurgy case**, solved with applied data science, machine learning, modern
Fortran CFD, numerical modelling and reproducible scientific computing.

> **Language:** all portfolio artefacts are written in **English**.
> **Version:** 2.0 · case-driven revision · 24 November 2026.
> **This repository:** the workspace root is published on GitHub as a single
> **planning repository** — planning documents plus root Git history only. The
> 12 case repositories are separate; see [`REPOSITORIES.md`](REPOSITORIES.md).

## What this portfolio is

Not a collection of tool demos and not a set of Kaggle notebooks. Each of the
12 repositories answers one industrial question — a BOF endpoint, a solidifying
strand, a 231 t ingot, a quenched forging, a keyhole pore, a hydrogen pipeline —
using the tool chain the author wants to be hired for.

```
real industrial problem  →  open dataset + credible journal  →  tool chain
        →  measured result with error bars  →  explicit claim boundary
```

**No plant data is used.** The author cannot supply factory measurements, so
every case runs on open datasets (UCI, MatBench, Kaggle Severstal, NIST AM-Bench,
NIMS, Materials Project, public code repositories) or on peer-reviewed journal
benchmarks. Evidence levels make the boundary explicit:

- **A** — public data: we report **our own numbers** and error bars.
- **B** — journal-documented plant measurements, data not public: we reproduce
  the **method** on an open surrogate and quote plant numbers only as **external
  literature**. We never claim plant validation.
- **C** — no accessible data: not used.

## Start here

| Document | What it contains |
|---|---|
| [`CASES.md`](CASES.md) | **Master plan.** 12 industrial cases, one per repository, with problem, data, tools, journal references, validation, acceptance and claim boundaries |
| [`JOURNALS.md`](JOURNALS.md) | **Detailed journal download list** — all 55 references with DOIs, direct links, access routes and a manual-download checklist |
| [`REPOSITORIES.md`](REPOSITORIES.md) | 12 future GitHub repositories: folder, suggested name, case, weeks, dependencies, push checklist |
| [`GRAND_PLAN.md`](GRAND_PLAN.md) | Methods, standards, tool stack, V&V rules, 31 foundation references |
| [`WEEKLY_PLAN.md`](WEEKLY_PLAN.md) | 52 weekly sprints, sprint contract, slip rules, gates |
| [`YEAR2_PLAN.md`](YEAR2_PLAN.md) | Year 2: 12 further industrial cases (`Y2-C01`–`Y2-C12`, `W53`–`W104`) |
| [`portfolio-grand-plan.html`](portfolio-grand-plan.html) | One-page visual dashboard (light theme, print to PDF) |
| [`e01-infra-toolchain/README.md`](e01-infra-toolchain/README.md) | The only implemented repository so far — case C01, quick start included |

## The 12 cases

| Case | Repository | Industrial problem | Y1 weeks | Evidence |
|---|---|---|---|---|
| C01 | `e01-infra-toolchain` | Published steel-property models that do not reproduce | W01–W04 | A |
| C02 | `e02-data-lake-quality-gate` | Faulty quality-inspection records in a plate mill | W05–W08 | A |
| C03 | `e03-fortran-solver-core` | Shrinkage / hot tearing in a continuously cast strand | W09–W12 | A |
| C04 | `e04-matbench-benchmark` | Composition screening before lab trials | W14–W17 | A |
| C05 | `e05-calphad-mechanical-properties` | BOF endpoint, BF silicon, EAF foaming, steel fatigue | W18–W21 | A + B |
| C06 | `e06-steel-defect-cv` | Surface defects on a hot-rolling line | W22–W25 | A |
| C07 | `e07-cfd-macrosegregation` | Centre segregation & inclusion bands in casting | W27–W30 | A + B |
| C08 | `e08-phase-field-microstructure` | Grain morphology / dendrite control | W31–W34 | A |
| C09 | `e09-lpbf-melt-pool-am-bench` | Keyhole porosity & in-situ defect detection in LPBF | W35–W38 | A |
| C10 | `e10-heat-treatment-inverse-design` | Quench distortion & cracking of large forgings | W40–W43 | A + B |
| C11 | `e11-icme-end-to-end` | Hydrogen-assisted fatigue of API 5L pipelines | W44–W47 | A |
| C12 | `e12-release-paper-portfolio` | Cross-case evidence audit, DOI and public release | W48–W51 | A |

Review / slip weeks: W13, W26, W39, W52 (and W65, W78, W91, W104 in Year 2).

## How this folder is organised

This directory is the **workspace root** and is itself published on GitHub as a
single **planning repository**. It holds only the planning documents and the
root Git history. Each numbered folder is now its **own GitHub repository**,
initialised and pushed:

```
D:/Github/Metallurgy Project/
├── CASES.md                   master case-driven plan
├── JOURNALS.md                manual journal download list
├── GRAND_PLAN.md              methods, standards, V&V, references
├── WEEKLY_PLAN.md             52 sprints, DoD, gates
├── YEAR2_PLAN.md              Year 2 case cards
├── REPOSITORIES.md            repository map and push checklist
├── portfolio-grand-plan.html  visual dashboard
├── README.md                  this file
└── e01-infra-toolchain/ … e12-release-paper-portfolio/
```

Each repository folder now carries the same GitHub starter skeleton:
`README.md` (six mandatory sections), `LICENSE`, `CITATION.cff`, `CHANGELOG.md`,
`.gitignore`, `CONTRIBUTING.md`, `.github/` (sprint issue, PR template, starter
CI) and `docs/` (index, sprint note, V&V and model card templates). Each one
also contains a real `case/` dossier — the full industrial case card, evidence
boundary, source manifest and four-week plan — so the repository stands alone
after it is pushed. Domain folders such as `src/`, `tests/`, `data/`, `cases/`
and `benchmarks/` differ by case. The full tree and the per-repository push
checklist are in [`REPOSITORIES.md`](REPOSITORIES.md).

Root Git history, including tags `w01`–`w04`, is preserved and pushed to
`main`; the 12 case folders are ignored by root Git and are published
separately as their own repositories. Each has an SSH `origin` on GitHub, so
GitHub Desktop can add the existing local folder directly — no clone into the
same path is needed.

## Tool stack actually exercised

`metalkit`, pandas, `pandera`, `pint`, scikit-learn, XGBoost, PyTorch, LSTM /
CNN-LSTM / PINN, SHAP, conformal UQ, `pymatgen`, `matminer`, `pycalphad`,
**modern Fortran** (`fpm`, gfortran), FVM / SIMPLE / MPI / enthalpy–porosity,
MMS / GCI / analytical verification, phase-field, FEM + Oyane damage,
`pixi`, Docker, GitHub Actions (Ubuntu + Windows), Zenodo DOI.

Full case-to-tool coverage is in [`CASES.md`](CASES.md) §6.

## Standards that did not change

- **Weekly DoD:** 1 merged PR · green tests · 1 new artefact · 1 README
  paragraph · 1 sprint note · tag `wNN`.
- **Case gate:** before `cNN`, the README must contain Industrial problem, Data
  (no plant data), Tool chain, Journal references, Validation & claims,
  Limitations.
- **Slip rule:** cut 30% scope by Wednesday; carry-over max 1 week; review weeks
  double as buffers. Budget 10–12 h/week.
- **Gates:** G1 build 2 OS + MMS/Stefan · G2 benchmark tables + model cards ·
  G3 V&V reports + scaling · G4 DOI + clean-state reproduction.
- Every reported number needs provenance: dataset checksum, journal DOI, or an
  analytical benchmark with an error estimate.

## Current status

Only **C01 / E01 (infra & toolchain)** has code: the `metalkit` Python package,
the `libthermo` Fortran package, CI configuration and sprint notes W01–W04.
Everything else is a prepared case specification awaiting its first sprint.
`fpm test`, the Docker build and CI have not run locally — no `gfortran`, `fpm`
or Docker on this Windows host.

## Environment and data

Python 3.11 with conda-forge, `gfortran` ≥11 and `fpm` 0.12, defined once in
`e01-infra-toolchain/environment.yml` and reused by pixi, Docker and CI.
OpenFOAM / MOOSE / PRISMS-PF / FEniCSx are planned through WSL2 + Docker.
Every dataset must be recorded in the owning repository's `data/SOURCES.md`;
API keys, raw datasets and publisher PDFs are never committed.
