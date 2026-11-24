# Computational Metallurgy Portfolio

A one-year, weekly-sprint portfolio demonstrating applied data science, machine learning, modern Fortran CFD, and reproducible scientific computing in metallurgy.

> **Language:** all portfolio artifacts are written in **English**.

## Positioning

This is not a collection of isolated Kaggle notebooks. It is a **reproducible ICME pipeline**:

```
open metallurgy data  →  ML / informatics  →  Fortran physics solvers  →  alloy design
                              ↑                       ↑
                        journal benchmarks      explicit V&V (MMS, GCI, error bars)
```

Every reported number is tied to a public dataset, a cited journal reference, or an analytical/experimental benchmark. The differentiator is the **self-written physics solver stack** plus explicit verification & validation — not library-call depth alone.

## Start here

| Document | What it contains |
|---|---|
| [`GRAND_PLAN.md`](GRAND_PLAN.md) | Full design: positioning, 4 competency pillars, 12 epics, data sources and licenses, repository architecture, V&V standards, skill→evidence matrix, risks, first-week plan |
| [`WEEKLY_PLAN.md`](WEEKLY_PLAN.md) | The 52 weekly sprints: concrete deliverable per week, reference per week, sprint contract, Definition of Done, slip rules, stage gates, sprint-note template |
| [`portfolio-grand-plan.html`](portfolio-grand-plan.html) | Single-page visual dashboard (light theme, print to PDF): pillars, 4-quarter × 13-week grid, epic matrix, tech stack, references |

## Current state

The repository currently contains the **W01–W04 starter skeleton** (E01, infra
& toolchain): folder structure, environment files, CI matrix, the `metalkit`
Python package with a working CLI, the `libthermo` Fortran package with its
first unit test, and sprint notes `w01`–`w04`. No dataset, model, or physics
result exists yet — those start in W05 and W09 respectively.

## Quick start

```bash
# Recommended: one conda-forge environment for Python + Fortran
pixi install
pixi run test          # pytest + fpm test

# Or with conda/micromamba
micromamba create -f environment.yml
micromamba activate metallurgy-portfolio
python -m pip install --no-deps -e .
python -m pytest
fpm test

# CLI smoke check
metalkit --help
metalkit info

# Container (builds the environment and runs both test suites)
docker build -t metallurgy-portfolio .
```

## Repository layout

```
src/metalkit/              Python package (metalkit CLI and helpers)
src/fortran/libthermo/     Fortran kernels, tests, and module README
tests/                     pytest suite
cases/                     simulation cases with case.yml metadata
data/                      SOURCES.md, catalog.yml, DVC-managed raw/
papers/                    references.bib and reading notes
docs/                      docs index, sprint notes, V&V and model-card templates
benchmarks/                V&V tables and benchmark reports (generated)
figures/                   scripts and generated figures
.github/workflows/ci.yml   Ubuntu + Windows Python/Fortran CI
```

## Structure at a glance

- **52 weekly sprints** (`w01`…`w52` tags) grouped into **12 epics** across **4 tracks**
- **4 stage gates**: G1 build + MMS/Stefan · G2 benchmarks + model cards · G3 V&V reports + MPI scaling · G4 DOI + clean-state reproduction
- **Weekly Definition of Done**: one merged PR · green tests · one new artifact · one README paragraph · one sprint note · tag `wNN`
- **Time budget**: 10–12 h/week; review weeks W13, W26, W39, W52 double as slip buffers

| Quarter | Weeks | Focus |
|---|---|---|
| Q1 | W01–W13 | Repository, environment, data lake, 1D Fortran solver (MMS + Stefan) |
| Q2 | W14–W26 | MatBench, pycalphad features, steel properties + UQ, fatigue, defect CV |
| Q3 | W27–W39 | 2D FVM, SIMPLE, macrosegregation, MPI, phase-field |
| Q4 | W40–W52 | Melt pool, NIST AM-Bench, surrogates, ICME, `v1.0.0` + DOI |

## Environment

Windows host. OpenFOAM / MOOSE / PRISMS-PF / FEniCSx run through WSL2 + Docker; Fortran through `fpm` with gfortran (MSYS2) or Intel oneAPI `ifx`. CI covers Linux and Windows.

## Data and licensing

Open sources used include Kaggle Severstal Steel Defect Detection, UCI Steel Plates Faults, NEU-DET, MatBench, Materials Project (CC BY 4.0, academic use), OQMD (ODbL share-alike), JARVIS/NIST, and NIST AM-Bench. Every dataset must be recorded in `data/SOURCES.md`; API keys are never committed.
