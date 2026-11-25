# Repository map — 12 industrial case repositories

> Version 2.0 · case-driven revision · 24 November 2026.
> Authoritative case specifications: [`CASES.md`](CASES.md).
> Journal download list: [`JOURNALS.md`](JOURNALS.md).
> All artefacts are in **English**. Codes (`W01`–`W104`, `C01`–`C12`,
> `E01`–`E12`, `R01`–`R31`, `Y2R01`–`Y2R16`, `D01`–`D08`) stay verbatim.

## Principle

The 52 weekly sprints of Year 1 are grouped into **12 repositories, one per
industrial case**. Each weekly deliverable is a tag `wNN` inside its repository,
not a separate repository. Year 2 (`W53`–`W104`) reuses the **same 12
repositories** for 12 further cases (`Y2-C01`–`Y2-C12`); no new repository set is
created.

Every repository README now contains six mandatory sections: **Industrial
problem**, **Data (no plant data)**, **Tool chain**, **Journal references**,
**Validation & claims**, **Limitations**. See `CASES.md` §7.

## Mapping

| Folder | GitHub repository (solution-oriented) | Case | Industrial problem | Y1 weeks | Y2 weeks | Evidence | Depends on | Status |
|---|---|---|---|---|---|---|---|---|
| `e01-infra-toolchain` | `reproducible-steel-models` | C01 | Reproducibility of published steel-property models | W01–W04 | W53–W56 | A | — | Pushed; code + sprints W01–W04 |
| `e02-data-lake-quality-gate` | `steel-data-quality-gate` | C02 | Faulty quality-inspection records in a plate mill | W05–W08 | W57–W60 | A | E01, D01, D02 | Pushed to GitHub |
| `e03-fortran-solver-core` | `verified-cast-solidification` | C03 | Shrinkage / hot tearing in a cast strand | W09–W12 | W61–W64 | A | E01, R16, R17 | Pushed to GitHub |
| `e04-matbench-benchmark` | `alloy-screening-benchmark` | C04 | Composition screening before lab trials | W14–W17 | W66–W69 | A | E01, E02, R08, D04 | Pushed to GitHub |
| `e05-calphad-mechanical-properties` | `steelmaking-soft-sensors` | C05 | BOF endpoint, BF silicon, EAF foaming, steel fatigue | W18–W21 | W70–W73 | A + B | E02, E04, D05 | Pushed to GitHub |
| `e06-steel-defect-cv` | `steel-defect-segmentation` | C06 | Surface defects on a hot-rolling line | W22–W25 | W74–W77 | A | E01, D02, D03 | Pushed to GitHub |
| `e07-cfd-macrosegregation` | `casting-segregation-cfd` | C07 | Centre segregation & inclusion bands in casting | W27–W30 | W79–W82 | A + B | E03, R16, R17 | Pushed to GitHub |
| `e08-phase-field-microstructure` | `phase-field-grain-growth` | C08 | Grain morphology / dendrite control | W31–W34 | W83–W86 | A | E07, R22 | Pushed to GitHub |
| `e09-lpbf-melt-pool-am-bench` | `lpbf-keyhole-digital-twin` | C09 | Keyhole porosity & in-situ LPBF defect detection | W35–W38 | W87–W90 | A | E03, R30, D06 | Pushed to GitHub |
| `e10-heat-treatment-inverse-design` | `quench-distortion-optimizer` | C10 | Quench distortion & cracking of large forgings | W40–W43 | W92–W95 | A + B | E05, E07 | Pushed to GitHub |
| `e11-icme-end-to-end` | `hydrogen-fatigue-icme` | C11 | Hydrogen-assisted fatigue of API 5L pipelines | W44–W47 | W96–W99 | A | E02–E10, D07 | Pushed to GitHub |
| `e12-release-paper-portfolio` | `metallurgy-evidence-audit` | C12 | Cross-case evidence audit, DOI and public release | W48–W51 | W100–W103 | A | All | Pushed to GitHub |

The GitHub names were changed on 25 November 2026 from tool-oriented labels to
**solution-oriented** labels: each name states the deliverable a reviewer is
looking at (reproducibility, quality gate, verified solver, screening, soft
sensors, segmentation, CFD, microstructure, digital twin, optimizer, ICME
chain, evidence audit). All 13 names were checked against the GitHub account
and are available.

**Review / slip weeks:** W13, W26, W39, W52 and W65, W78, W91, W104.

### Why the folder names stayed

Local folder names are still tool-oriented homes, not case titles. A folder
such as `e03-fortran-solver-core` holds the solver **and** the case it solves,
and the dependency graph stays readable (`E07` depends on `E03`). Renaming 12
prepared folders would break this file, the push checklist and the `w01`–`w04`
history without adding value. The GitHub name is the public-facing solution
label; this table is the single place where the two are mapped. All 12 folders
are now initialised as independent Git repositories and pushed to GitHub.

## Dependency flow

```
E01 ──► E02 ──► E04 ──► E05 ──► E10 ──► E11 ──► E12
 │        └────────────► E06 ───────────► E11
 └──► E03 ──► E07 ──► E08 ──────────────► E11
                 └──► E09 ──► E10
```

E01 is the only repository with code today. Cross-repository dependencies use
pinned package versions or git dependencies — never copied source.

## Standard repository layout (all 12 folders)

Every folder is prepared with the same GitHub starter skeleton. Domain folders
are kept as-is; only the shared files were added or normalised on 25 November
2026.

```
eNN-case-folder/
├── .github/
│   ├── ISSUE_TEMPLATE/sprint.md      sprint contract issue
│   ├── PULL_REQUEST_TEMPLATE.md      evidence + DoD checklist
│   └── workflows/ci.yml              starter CI (hygiene + tests when present)
├── .gitignore                        builds, environments, raw data, secrets
├── CHANGELOG.md                      release / sprint history
├── CITATION.cff                      software citation metadata
├── CONTRIBUTING.md                   branch, PR, tag and evidence rules
├── LICENSE                           MIT
├── README.md                         six mandatory case sections
├── case/                             the REAL industrial case dossier
│   ├── README.md                     full case card copied from CASES.md §4
│   ├── evidence.md                   A/B level, claim boundary, disclaimer
│   ├── sources.md                    open data + journal IDs with access links
│   └── week_plan.md                  the four sprints Wxx–Wxx from WEEKLY_PLAN.md
├── docs/
│   ├── index.md                      local documentation guide
│   ├── model_card.md                 model card template
│   ├── sprints/wNN.md                sprint note template
│   └── vv_template.md                V&V report template
└── src/ · tests/ · data/ · cases/ · benchmarks/ · notebooks/ · figures/ · ...
    (domain folders differ by case and are never created just to fill the tree)
```

- `README.md` — case-driven specification with a mandatory `## Journal references`
  section (3–11 citations, each stating what it validates).
- E01 keeps its full Python + Fortran CI matrix and its real code. E02–E12 use
  the starter workflow, which checks the six README sections, `CITATION.cff`
  and runs `pytest` only when `tests/test_*.py` exists.
- Each `case/` folder makes the repository self-contained: the full real
  industrial case (problem, why it happens, open data, tool chain, what each
  reference validates, deliverables, validation, acceptance), the exact A/B
  claim boundary, the source manifest and the four-week plan. These are derived
  from `CASES.md` §4, `JOURNALS.md` §4 and `WEEKLY_PLAN.md` §3 — those planning
  documents remain authoritative if a case card changes.
- All 12 READMEs link to `CASES.md`, `JOURNALS.md` and `REPOSITORIES.md` through
  absolute URLs of the planning repository. The old `../` links would break as
  soon as a folder became its own GitHub repository.
- Only E01 has sprint notes W01–W04. The other repositories contain the `wNN`
  template, copied to the real week number when the sprint starts.

## Journal references per repository

| Case | Reference IDs | Where to get them |
|---|---|---|
| C01 | R07, R08, R31, Y2R12, D01, D04 | `JOURNALS.md` §4.1 |
| C02 | R07, R09, Y2R12, D01, D02 | `JOURNALS.md` §4.1 / §4.2 |
| C03 | R16, R17, R19, R20, R31 | `JOURNALS.md` §4.1 |
| C04 | R02, R04, R05, R06, R07, R08, D04, D08 | `JOURNALS.md` §4.1 |
| C05 | R09–R15, Y2R01, Y2R02, Y2R03, Y2R12, D05 | `JOURNALS.md` §4.2 / §4.3 |
| C06 | Y2R11, Y2R14, D02, D03 | `JOURNALS.md` §4.2 |
| C07 | R16, R17, R18, R20, R21, R31, Y2R04, Y2R05, Y2R06, Y2R16 | `JOURNALS.md` §4.1 / §4.2 |
| C08 | R21, R22, R23, R24, R26 | `JOURNALS.md` §4.2 / §4.3 |
| C09 | R27, R28, R29, R30, Y2R09, Y2R10, Y2R15, D06 | `JOURNALS.md` §4.2 |
| C10 | R26, Y2R07, Y2R08 | `JOURNALS.md` §4.3 |
| C11 | R01, R03, R31, Y2R13, D07 | `JOURNALS.md` §4.1 / §4.3 |
| C12 | R01, R05, R07, R31, Y2R12 | `JOURNALS.md` §4.1 / §4.3 |

`papers/references.bib` in E12 holds the complete BibTeX set. **Publisher PDFs
are never committed** — see `JOURNALS.md` §1 and §7.

## Push checklist — repeat per repository

```bash
cd "D:/Github/Metallurgy Project/eNN-repository-folder"

git init
git branch -M main
git remote add origin git@github.com:ahmadishamulayadyakmal/<suggested-repo-name>.git
git add .
git commit -m "Initial import: Cxx · Wxx–Wyy"
git push -u origin main
```

The starter skeleton (`.github/`, `CONTRIBUTING.md`, `docs/` templates) is
already in every folder — do not recreate it. This checklist documents the
initial import that was completed on 25 November 2026: all 12 folders are now
Git repositories on `main` with an SSH `origin`, pushed to GitHub. Use SSH, not
HTTPS, on this Windows host — the local proxy returns 502 for `github.com:443`.

The workspace root followed the same pattern, on branch `main`, with
`git push -u origin main && git push --tags`; it carries tags `w01`–`w04` and no
case code.

Then, for each completed sprint inside that repository:

1. Merge one PR titled with the sprint title.
2. Keep tests green locally and in that repository's CI.
3. Add one new artefact and one README paragraph.
4. Write `docs/sprints/wNN.md`.
5. Tag the sprint: `git tag wNN && git push --tags`.
6. At case completion, tag `cNN` only after all six README sections are present.

## Year 2

[`YEAR2_PLAN.md`](YEAR2_PLAN.md) documents 12 further industrial cases
(`Y2-C01`–`Y2-C12`, `W53`–`W104`) with evidence levels, gates and 16 verified
references `Y2R01`–`Y2R16`. Week tags continue `w53`–`w104`; no additional
repositories are created.

## Rules

- **12 repositories, not 52.** A week is a tag inside a case repository.
- **No plant data.** Only open datasets and credible journals; A/B evidence
  levels and the B-level disclaimer are mandatory (`CASES.md` §1).
- **Every repository cites journals.** Minimum 3 entries, each with an explicit
  statement of which number or law it validates.
- The workspace root is published on GitHub as a **single planning repository**.
  It keeps `CASES.md`, `JOURNALS.md`, `GRAND_PLAN.md`, `WEEKLY_PLAN.md`,
  `YEAR2_PLAN.md`, `portfolio-grand-plan.html`, `README.md` and this file —
  planning artefacts only, no case code. The recommended solution-oriented
  name is `metallurgy-case-portfolio`; the existing remote is still
  `metallurgy-project` and is only renamed if the user decides to rename it
  on GitHub.
- Root Git history is preserved and pushed to `main`, including tags
  `w01`–`w04`. The 12 repository folders are ignored by root Git; each is now
  an independent Git repository published separately using the push checklist
  above.
- Do not commit API keys, raw downloaded datasets, publisher PDFs, or manually
  edited figures.
- Every number in a report needs provenance: dataset/checksum, journal DOI, or
  analytical benchmark with an error estimate.
