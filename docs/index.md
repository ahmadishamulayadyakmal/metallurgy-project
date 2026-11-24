# Documentation index

This site documents the weekly sprints of the computational metallurgy
portfolio. The authoritative schedules are [`GRAND_PLAN.md`](../GRAND_PLAN.md)
(design and standards) and [`WEEKLY_PLAN.md`](../WEEKLY_PLAN.md) (52 sprints).

## 12 epics → 52 sprints

| Epic | Name | Sprints | Epic output |
|---|---|---|---|
| E01 | Infra & toolchain | W01–W04 | Repo builds on 2 OSes, CI green |
| E02 | Data lake & quality gate | W05–W08 | `metalkit ingest/validate` + quality report |
| E03 | Core Fortran solver (1D/2D) | W09–W13 | Solver verified with MMS + Stefan |
| E04 | MatBench benchmark | W14–W17 | Official score table + featurization report |
| E05 | CALPHAD features & mechanical properties | W18–W22 | Steel property model + model card + UQ |
| E06 | Computer vision for steel defects | W23–W26 | Per-class Dice segmentation + demo |
| E07 | 2D CFD & macrosegregation | W27–W35 | Full solver + cross-code comparison |
| E08 | Phase-field microstructure | W36–W39 | Grain growth + dendrites + coupling |
| E09 | LPBF melt pool & AM-Bench | W40–W44 | Validation with error bars + surrogate |
| E10 | Heat treatment & inverse design | W45–W46 | Surrogate + Pareto front |
| E11 | ICME end-to-end | W47–W48 | One command → report |
| E12 | Release, paper, portfolio | W49–W52 | `v1.0.0` + DOI + preprint + site |

Review weeks: **W13, W26, W39, W52**. They are buffers for slipped work, not
extra feature time.

## Weekly notes

- [W01 · Repository skeleton](sprints/w01.md)
- [W02 · Reproducible environment](sprints/w02.md)
- [W03 · `libthermo` skeleton](sprints/w03.md)
- [W04 · `metalkit` skeleton](sprints/w04.md)

## Templates

- [Sprint note template](sprints/wNN.md)
- [V&V report template](vv_template.md)
- [Model card template](model_card.md)
