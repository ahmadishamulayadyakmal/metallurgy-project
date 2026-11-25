# Computational Metallurgy Portfolio

Twelve independent case studies that apply machine learning, modern Fortran
solvers, CALPHAD, phase-field and CFD methods to real industrial metallurgy
problems. Each repository is self-contained: it states the engineering
question, the open data, the method, the evidence behind every number and the
limits of the claim.

**No plant or proprietary data are used.** Reported plant numbers are quoted
from published literature and are clearly labelled as external context, never
as independently reproduced results. All artefacts are written in English.

## Cases

| Case | Repository | Engineering question | Main method |
|---|---|---|---|
| C01 | [reproducible-steel-models](https://github.com/ahmadishamulayadyakmal/reproducible-steel-models) | Can published steel-property model scores be reproduced and trusted? | Deterministic ML baselines, nested cross-validation, provenance, V&V |
| C02 | [steel-data-quality-gate](https://github.com/ahmadishamulayadyakmal/steel-data-quality-gate) | What happens when inspection data has inconsistent units, duplicates and label noise? | Schema contracts, unit normalisation, leakage detection |
| C03 | [verified-cast-solidification](https://github.com/ahmadishamulayadyakmal/verified-cast-solidification) | Is a solidification solver verified against analytical and benchmark cases? | Modern Fortran FVM, enthalpy–porosity method, GCI |
| C04 | [alloy-screening-benchmark](https://github.com/ahmadishamulayadyakmal/alloy-screening-benchmark) | How should candidate compositions be ranked before a trial heat? | MatBench folds, matminer features, uncertainty estimates |
| C05 | [steelmaking-soft-sensors](https://github.com/ahmadishamulayadyakmal/steelmaking-soft-sensors) | Can endpoint and fatigue properties be predicted without online measurements? | Time-aware ML, thermodynamic features, conformal prediction |
| C06 | [steel-defect-segmentation](https://github.com/ahmadishamulayadyakmal/steel-defect-segmentation) | How reliably can surface defects be segmented from open image data? | Computer vision, open NEU-DET / Severstal data |
| C07 | [casting-segregation-cfd](https://github.com/ahmadishamulayadyakmal/casting-segregation-cfd) | Where does macrosegregation form in a cast strand or ingot? | Multiphase CFD, solute transport, particle tracking |
| C08 | [phase-field-grain-growth](https://github.com/ahmadishamulayadyakmal/phase-field-grain-growth) | How does grain microstructure evolve under a given thermal history? | Phase-field modelling, PRISMS-PF-style formulation |
| C09 | [lpbf-keyhole-digital-twin](https://github.com/ahmadishamulayadyakmal/lpbf-keyhole-digital-twin) | When does laser powder-bed fusion transition to keyhole mode? | Melt-pool modelling, AM-Bench comparisons |
| C10 | [quench-distortion-optimizer](https://github.com/ahmadishamulayadyakmal/quench-distortion-optimizer) | Which quench schedule minimises distortion without cracking? | Inverse design, JMAK / martensite kinetics, optimisation |
| C11 | [hydrogen-fatigue-icme](https://github.com/ahmadishamulayadyakmal/hydrogen-fatigue-icme) | How do composition and processing affect hydrogen-assisted fatigue? | ICME chain, public fatigue data, ML surrogate |
| C12 | [metallurgy-evidence-audit](https://github.com/ahmadishamulayadyakmal/metallurgy-evidence-audit) | Which numbers in a metallurgy portfolio are reproduced, external or unsafe to claim? | Evidence audit, BibTeX, clean-checkout reproduction |

C01 is the worked end-to-end example, with reproduced scores, figures,
provenance manifests and a documented claim boundary. The other repositories
are published case specifications with their evidence policy and technical
scaffold; results are added there as each study is completed.

## How to read a case

Every case README follows the same structure: industrial problem, data policy,
tool chain, journal references with DOI links, validation and claims, and
limitations. A number is either reproduced from open data with provenance and
an error estimate, or labelled as external literature.

## Reproduction

Start with `README.md` and `docs/index.md` inside a case repository. Where a
case has an executable implementation, its environment, test and figure
regeneration commands are documented in that repository's README and
`CONTRIBUTING.md`.

## License

See [`LICENSE`](LICENSE).
