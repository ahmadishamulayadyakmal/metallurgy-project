# Repository map — 12 epic repositories

The 52 weekly sprints are grouped into **12 repositories**, one per epic. Each
weekly deliverable is a tag `wNN` inside its epic repository, not a separate
repository. This keeps the GitHub count manageable while preserving the weekly
cadence.

> All artefacts are in **English**. Codes (`W01`–`W52`, `E01`–`E12`, `R16`, ...),
> paths, package names and citations stay verbatim.

## Mapping

| Folder | Suggested GitHub repository | Sprints | Focus | Depends on | Status |
|---|---|---|---|---|---|
| `e01-infra-toolchain` | `metallurgy-infra-toolchain` | W01–W04 | `metalkit`, `libthermo`, environment, CI | — | Implemented locally |
| `e02-data-lake-quality-gate` | `metallurgy-data-lake` | W05–W08 | Loaders, schemas, units, data quality report | E01 | Folder seeded |
| `e03-fortran-solver-core` | `metallurgy-fortran-solver` | W09–W13 | 1D solver, MMS, Stefan, enthalpy–porosity | E01, R16 | Folder seeded |
| `e04-matbench-benchmark` | `metallurgy-matbench` | W14–W17 | Official MatBench splits and baselines | E01, E02, R08 | Folder seeded |
| `e05-calphad-mechanical-properties` | `metallurgy-calphad-ml` | W18–W22 | CALPHAD features, steel properties, UQ | E02, E04 | Folder seeded |
| `e06-steel-defect-cv` | `metallurgy-defect-cv` | W23–W26 | Defect segmentation, per-class Dice | E01 | Folder seeded |
| `e07-cfd-macrosegregation` | `metallurgy-cfd-macrosegregation` | W27–W35 | 2D FVM, SIMPLE, MPI, cross-code | E03, R16, R17 | Folder seeded |
| `e08-phase-field-microstructure` | `metallurgy-phase-field` | W36–W39 | Grain growth, dendrites, coupling | E07 | Folder seeded |
| `e09-lpbf-melt-pool-am-bench` | `metallurgy-lpbf-am-bench` | W40–W44 | Melt pool, NIST AM-Bench validation | E07 | Folder seeded |
| `e10-heat-treatment-inverse-design` | `metallurgy-heat-treatment` | W45–W46 | Surrogate, Pareto front | E05, E07/E09 | Folder seeded |
| `e11-icme-end-to-end` | `metallurgy-icme-pipeline` | W47–W48 | One-command DAG, provenance manifest | E02–E10, R01 | Folder seeded |
| `e12-release-paper-portfolio` | `metallurgy-portfolio-site` | W49–W52 | `v1.0.0`, DOI, preprint, site | All | Folder seeded |

## Dependency flow

```
E01 ──► E02 ──► E04 ──► E05 ──► E10 ──► E11 ──► E12
 │        └────────────► E06 ───────────► E11
 └──► E03 ──► E07 ──► E08 ──────────────► E11
                 └──► E09 ──► E10
```

E01 is the only repository with code today. Cross-repository dependencies will
be handled with pinned package versions or git dependencies — never by copying
source between repositories.

## What each repository contains

Every folder already has:

- `README.md` — purpose, sprint range, deliverables, status, dependencies
- `LICENSE` — MIT
- `CITATION.cff` — software citation metadata
- `CHANGELOG.md` — release history
- `.gitignore` — Python/Fortran builds, local environments, generated outputs
- Domain folders (`src/`, `tests/`, `data/`, `cases/`, `docs/`, `benchmarks/`, ...)
  appropriate to that epic

E01 additionally contains the workspace templates: sprint note (`docs/sprints/wNN.md`),
V&V report (`docs/vv_template.md`) and model card (`docs/model_card.md`). Copy
them into another repository when that epic starts.

## Push checklist — repeat per repository

```bash
cd "D:/Github/Metallurgy Project/eNN-repository-folder"

git init
git branch -M main
git remote add origin https://github.com/<your-user>/<suggested-repo-name>.git
git add .
git commit -m "Initial import: Wxx–Wyy"
git push -u origin main
```

Then, for each completed sprint inside that repository:

1. Merge one PR titled with the sprint title.
2. Keep tests green locally and in that repository's CI.
3. Add one new artefact and one README paragraph.
4. Write `docs/sprints/wNN.md`.
5. Tag the sprint: `git tag wNN && git push --tags`.

## Year 2

The twelve real industrial cases in [`YEAR2_PLAN.md`](YEAR2_PLAN.md) reuse these
same 12 repositories. Week tags continue as `w53`–`w104`; each completed case
also receives a case tag `c01`–`c12` in its primary repository. No additional
repositories are created for Year 2.

## Rules

- **12 repositories, not 52.** A week is a tag inside an epic repository.
- The workspace root keeps `GRAND_PLAN.md`, `WEEKLY_PLAN.md`,
  `portfolio-grand-plan.html` and this file. Those are planning artefacts, not
  a GitHub repository.
- Root Git history is preserved, including tags `w01`–`w04` from W01–W04.
  The 12 repository folders are ignored by root Git; they are intentionally not
  initialised yet.
- Do not commit API keys, raw downloaded datasets, or manually edited figures.
- Every number in a report needs provenance: dataset/checksum, journal DOI, or
  analytical benchmark with an error estimate.
