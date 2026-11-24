# Computational Metallurgy Portfolio — Workspace

A one-year, weekly-sprint portfolio demonstrating applied data science, machine
learning, modern Fortran CFD, and reproducible scientific computing in
metallurgy.

> **Language:** all portfolio artefacts are written in **English**.

## How this folder is organised

This directory is the **workspace**, not a single GitHub repository. Each
numbered folder is one **future GitHub repository** for an epic:

```
D:/Github/Metallurgy Project/
├── GRAND_PLAN.md              portfolio design, standards, references
├── WEEKLY_PLAN.md             52 sprints, Definition of Done, gates
├── portfolio-grand-plan.html  visual dashboard
├── REPOSITORIES.md            the 12-repository map and push checklist
├── e01-infra-toolchain/       W01–W04  → github.com/<you>/metallurgy-infra-toolchain
├── e02-data-lake-quality-gate/ W05–W08
├── ...
└── e12-release-paper-portfolio/ W49–W52
```

The 12 folders are **prepared but not initialised as Git repositories**. Each
contains its own `README.md`, `LICENSE`, `CITATION.cff`, `CHANGELOG.md` and
`.gitignore`, so you can `git init` and push it to GitHub whenever you are
ready. The root Git history — including tags `w01`–`w04` — is kept; the 12 future
repository folders are ignored by root Git.

See **[`REPOSITORIES.md`](REPOSITORIES.md)** for the complete mapping, suggested
GitHub repository names, dependencies, and push commands.

## Positioning

This is not a collection of isolated Kaggle notebooks. It is a **reproducible
ICME pipeline**:

```
open metallurgy data  →  ML / informatics  →  Fortran physics solvers  →  alloy design
                              ↑                       ↑
                        journal benchmarks      explicit V&V (MMS, GCI, error bars)
```

Every reported number is tied to a public dataset, a cited journal reference,
or an analytical/experimental benchmark. The differentiator is the
**self-written physics solver stack** plus explicit verification & validation —
not library-call depth alone.

## Start here

| Document | What it contains |
|---|---|
| [`REPOSITORIES.md`](REPOSITORIES.md) | 12 future GitHub repositories: folder, repo name, sprints, dependencies, push checklist |
| [`GRAND_PLAN.md`](GRAND_PLAN.md) | Design: 4 pillars, 12 epics, data sources, repo standards, V&V, risks |
| [`WEEKLY_PLAN.md`](WEEKLY_PLAN.md) | 52 sprints, sprint contract, slip rules, gates |
| [`YEAR2_PLAN.md`](YEAR2_PLAN.md) | Year 2: 12 real industrial cases (`W53`–`W104`), evidence levels, references |
| [`portfolio-grand-plan.html`](portfolio-grand-plan.html) | One-page visual dashboard (light theme, print to PDF) |
| [`e01-infra-toolchain/README.md`](e01-infra-toolchain/README.md) | The only implemented repository so far — quick start included |

## Structure at a glance

- **12 epic repositories**, each containing its own weekly sprint tags `wNN`
- **52 weekly sprints** across four quarters
- **4 stage gates**: G1 build + MMS/Stefan · G2 benchmarks + model cards · G3 V&V reports + MPI scaling · G4 DOI + clean-state reproduction
- **Weekly Definition of Done**: one merged PR · green tests · one new artifact · one README paragraph · one sprint note · tag `wNN`
- **Time budget**: 10–12 h/week; review weeks W13, W26, W39, W52 double as slip buffers

| Quarter | Weeks | Focus | Repository |
|---|---|---|---|
| Q1 | W01–W13 | Repo, environment, data lake, 1D Fortran solver (MMS + Stefan) | E01, E02, E03 |
| Q2 | W14–W26 | MatBench, pycalphad features, steel properties + UQ, fatigue, defect CV | E04, E05, E06 |
| Q3 | W27–W39 | 2D FVM, SIMPLE, macrosegregation, MPI, phase-field | E07, E08 |
| Q4 | W40–W52 | Melt pool, AM-Bench, surrogate, ICME, `v1.0.0` + DOI | E09, E10, E11, E12 |

## Current status

Only **E01 (infra & toolchain)** has code: the `metalkit` Python package, the
`libthermo` Fortran package, CI configuration, and sprint notes W01–W04.
Everything else is a prepared folder awaiting its first sprint.

## Year 2 outlook

[`YEAR2_PLAN.md`](YEAR2_PLAN.md) defines the twelve months after W52: real
industrial cases (BOF endpoint control, blast-furnace silicon, EAF slag foaming,
continuous-casting inclusions, a 231 t ingot, quench distortion and cracking,
LPBF keyhole and defect detection, steel surface defects, fatigue of NIMS steels,
and hydrogen-assisted pipeline fatigue). Each case is evidence-labelled:
**A** = public data with our own numbers, **B** = plant numbers from literature
that we do not claim to have reproduced. Year 2 uses the **same 12 repositories**;
no new repository set is created.

## Environment and data

The shared stack is Python 3.11 with conda-forge, `gfortran` ≥11 and `fpm`
0.12, defined once in `e01-infra-toolchain/environment.yml` and reused by pixi,
Docker and CI. OpenFOAM / MOOSE / PRISMS-PF / FEniCSx are planned through WSL2 +
Docker. Every dataset must be recorded in that repository's `data/SOURCES.md`;
API keys are never committed.
