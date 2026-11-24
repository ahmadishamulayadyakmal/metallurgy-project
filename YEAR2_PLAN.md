# YEAR 2 PLAN — Real Industrial Cases

> Version 1.0 · 24 November 2026 · covers `W53`–`W104` (the 52 weeks after Year 1)
> Companion to `GRAND_PLAN.md` and `WEEKLY_PLAN.md`. All artefacts are in **English**.

> ## ⚠ Revision notice — v2.0 case-driven restructuring (24 November 2026)
>
> The **whole** portfolio is now case-driven, not just Year 2.
> **[`CASES.md`](CASES.md)** is authoritative and maps Year 1 (`W01`–`W52`) onto
> 12 industrial cases `C01`–`C12`, one per repository.
> **[`JOURNALS.md`](JOURNALS.md)** is the detailed manual download list for every
> cited journal and dataset.
>
> To avoid ID collisions, the twelve cases in **this** document are referred to
> as **`Y2-C01` … `Y2-C12`** elsewhere in the portfolio, while this document
> writes them as `C01`–`C12`. They are the **second wave** of the same case-driven
> portfolio and reuse the same 12 repositories — no new repository set.
>
> Two changes apply throughout this document:
>
> 1. **No plant data, including here.** The evidence policy in `CASES.md` §1 is
>    global. Every B-level case below reproduces the **method** on open data or
>    digitised published figures and must carry the exact B-level disclaimer.
>    No case claims plant validation.
> 2. **Journal references per case.** Each case card below already names its
>    `Y2Rxx` references; the owning repository README must additionally carry a
>    `## Journal references` section with >= 3 IDs, each stating which number or
>    law it validates. Full citations, DOIs and download links are in
>    `JOURNALS.md` §4.2–§4.3.
>
> The §9 starting rule ("do not begin C01 until Year 1 gate G2 has passed") is
> still valid, with the clarification that Year 1 now ends with gate G4 after
> case C12.

## 0. Intent

Year 1 builds the pipeline; Year 2 **uses it on real metallurgical problems**.
Instead of twelve more generic methods projects, Year 2 delivers **twelve case
studies from published industrial practice** — casting, ironmaking, steelmaking,
heat treatment, rolling, additive manufacturing, fatigue and hydrogen service.

Each case follows the same chain the portfolio is meant to prove:

```
published plant problem → open or documented data → tools in the interest stack
        → measured result → explicit validation statement → case report
```

The point is not to "beat" a plant. The point is to show that the same
toolchain can be pointed at problems that actually cost industry money, and to
be precise about what was and was not independently reproduced.

## 1. Evidence levels — non-negotiable

Industrial data are usually confidential. Every case is therefore labelled:

| Level | Meaning | What we may claim |
|---|---|---|
| **A** | Public dataset, benchmark, or public code is available | We may report **our own numbers** and our own error bars |
| **B** | A paper documents plant measurements, but the data are not public | We may reproduce the **method** on an open surrogate and cite the paper's numbers as **external literature**; we must **not** claim our model was validated on plant data |
| **C** | No accessible data or measurement | Conceptual study only; no performance claim |

Year 2 deliberately contains **only A and B cases**. A `data/SOURCES.md` entry
and an evidence level are required in the case README before any figure is
generated.

For a B case, the case report must contain this exact sentence, filled in:

> "The plant numbers quoted here are from [citation] and were **not**
> independently reproduced. Our model was exercised on [surrogate/open data];
> our result is [number], which is comparable only in method, not in plant
> validation."

## 2. Cadence and tags

Twelve cases × four weeks = 48 working weeks + four quarterly review/slip weeks
= 52 weeks.

| Quarter | Months | Weeks | Review |
|---|---|---|---|
| Q1' | M01–M03 | W53–W64 | W65 |
| Q2' | M04–M06 | W66–W77 | W78 |
| Q3' | M07–M09 | W79–W90 | W91 |
| Q4' | M10–M12 | W92–W103 | W104 |

- Weekly tags inside the owning repository: `w53` … `w104`.
- Case completion tag: `c01` … `c12`.
- The workspace root keeps its historical `w01`–`w04` tags; no new root tags.
- The **primary repository** owns the case README and figures. Contributing
  repositories are listed in each case card; they provide components, not
  duplicate reports.

## 3. Case map

| Case | Weeks | Industrial problem | Primary repo | Contributors | Evidence | Tool focus |
|---|---|---|---|---|---|---|
| C01 | W53–W56 | BOF endpoint carbon / phosphorus / temperature | E05 | E02, E01 | B | tabular ML, physics hybrid, 5-fold CV, UQ |
| C02 | W57–W60 | Blast-furnace hot-metal silicon soft sensor | E05 | E02 | B | time-series ML, XGBoost, conformal intervals |
| C03 | W61–W64 | EAF slag-foaming height soft sensor | E05 | E02 | B | LSTM, sensitivity pruning, SHAP |
| C04 | W66–W69 | Inclusion entrapment / centre band in continuous casting | E07 | E01, E02 | B | Fortran CFD, enthalpy–porosity, Lagrangian particles |
| C05 | W70–W73 | Macrosegregation in a 231 t steel ingot | E07 | E03, E01 | B | two-phase CFD, solute transport, GCI |
| C06 | W74–W77 | Quench distortion of large forged blocks | E10 | E07, E05 | B | FEM thermal–metallurgical coupling, surrogate |
| C07 | W79–W82 | Quench cracking in high-alloy tool steel | E10 | E10, E01 | B | damage model, FEM, crack-location validation |
| C08 | W83–W86 | LPBF keyhole and porosity, IN718 single tracks | E09 | E07, E01 | A | Fortran FVM, ray tracing, AM-Bench, calibration |
| C09 | W87–W90 | Real-time LPBF defect classification | E09 | E11, E06 | A | PINN surrogate, CNN-LSTM, multi-sensor data |
| C10 | W92–W95 | Steel surface-defect segmentation on a production line | E06 | E01 | A | U-Net/FPN, per-class Dice, inference timing |
| C11 | W96–W99 | Fatigue strength of NIMS steels | E05 | E01 | A | ML + SHAP + conformal UQ, OOD flags |
| C12 | W100–W103 | Hydrogen-assisted fatigue of API 5L pipelines | E11 | E05, E01 | A | ANN vs RF, interpolation test, error bands |

## 4. Case cards

### C01 · BOF endpoint prediction — W53–W56

**Primary repo:** `e05-calphad-mechanical-properties` · **Evidence: B** ·
**Reference:** Y2R01.

**Real problem.** In a basic oxygen furnace, over-blowing or under-blowing changes
endpoint carbon, phosphorus and temperature. Tata Steel India supplied **28,000
heats**; published results show a hybrid heat/mass-balance + ANN model reducing
NRMSE by **3.7% for carbon** and **9.77% for phosphorus** versus the pure ANN,
with five-fold cross-validation.

**Data strategy.** Plant data are not public. Rebuild the *hybrid* architecture
on an open steelmaking tabular surrogate or a synthetic heat generator whose
distributions are documented in `data/SOURCES.md`. Never label the surrogate
result as plant validation.

**Tool chain.** `metalkit` schema → energy/mass-balance features in Python →
ANN and hybrid model → five-fold CV → conformal intervals → model card.

**Deliverable.** `cases/bof_endpoint/` with baseline table, hybrid-vs-ANN
comparison, calibration plot, and a case README carrying the B-level statement.

**Acceptance.** Baseline and hybrid both run from one command; intervals have
empirical coverage reported; the 3.7% / 9.77% numbers appear only as cited
literature.

---

### C02 · Blast-furnace hot-metal silicon — W57–W60

**Primary repo:** `e05-calphad-mechanical-properties` · **Evidence: B** ·
**Reference:** Y2R02.

**Real problem.** Hot-metal [Si] indicates furnace thermal state, but sampling
is delayed. A Purdue University Northwest / U.S. Steel Gary Works pipeline used
robust preprocessing and XGBoost to predict the average Si of the next cast with
**91% accuracy over 200 target predictions**, using only the previous shift's
operating conditions.

**Data strategy.** Furnace data are not public. Use a documented open surrogate
with the same feature families (blast temperature, fuel injection, burden
composition, top gas) and a time-shifted target. Record the surrogate's
provenance.

**Tool chain.** `metalkit` type inference and anomaly detection → leakage-safe
time split → XGBoost → calibration and conformal intervals → SHAP stability
check across furnaces.

**Deliverable.** `cases/bf_silicon/` with a lag-aware validation design, one
score table, and an explicit note on measurement delay.

**Acceptance.** No random split across time; baseline comparison included;
91% is cited as external, not reproduced.

---

### C03 · EAF slag-foaming soft sensor — W61–W64

**Primary repo:** `e05-calphad-mechanical-properties` · **Evidence: B** ·
**Reference:** Y2R03.

**Real problem.** Slag foaming height is hard to measure online in an electric
arc furnace. An LSTM soft sensor on actual steelmaking data reported **RMSE
42.3, R² 0.905, correlation 0.963** for SS400; sensitivity pruning identified
electricity, carbon and oxygen as the dominant variables.

**Data strategy.** Plant time series are not public. Use an open or synthetic
sequential surrogate with the same three dominant inputs and a documented
sampling interval.

**Tool chain.** sequence builder → LSTM baseline → sensitivity-based pruning →
SHAP → interval forecast → model card.

**Deliverable.** `cases/eaf_foaming/` with a sequence-split protocol, pruning
report and a comparison against a non-sequential baseline.

**Acceptance.** The sequential model must be compared with a tabular baseline;
if it does not win, say so.

---

### C04 · Inclusion entrapment in continuous casting — W66–W69

**Primary repo:** `e07-cfd-macrosegregation` · **Evidence: B** ·
**References:** Y2R04, Y2R05, Y2R16.

**Real problem.** Non-metallic inclusions and argon bubbles become trapped in
the solidifying shell, producing centre inclusion bands detected by ultrasonic
testing of rolled plate. Published models used LES + enthalpy–porosity +
Lagrangian particle transport and validated shell growth against plant
measurements and flow against water-model dye injection.

**Data strategy.** UT maps and plant shell measurements are not public. Use the
published geometry and dimensionless parameters to build a reduced-order case
in our Fortran solver; compare qualitatively with the documented band location.

**Tool chain.** `libthermo` enthalpy–porosity kernel → mushy-zone Darcy source →
particle tracking → capture criterion → sensitivity to casting speed and argon
flow → V&V report using `docs/vv_template.md`.

**Deliverable.** `cases/cc_inclusions/` with shell-thickness check, particle
capture map, and a parameter sweep.

**Acceptance.** Energy conservation and front position are reported with
errors; the UT comparison is explicitly labelled external.

---

### C05 · Macrosegregation in a 231 t ingot — W70–W73

**Primary repo:** `e07-cfd-macrosegregation` · **Evidence: B** ·
**Reference:** Y2R06.

**Real problem.** A 231 t steel ingot develops positive segregation in the hot
top and negative segregation at the bottom. A two-phase model reproduced the
measured carbon and sulfur centreline profiles and showed the result is
sensitive to the critical solid volume fraction `gsc`.

**Data strategy.** Measured profiles are published in figures, not as an open
dataset. Digitise the published centreline profiles **with citation and
digitisation uncertainty**, and compare our solver's profile against them.

**Tool chain.** two-phase Fortran solver → solute transport → `gsc` sweep →
grid refinement with GCI → digitised-profile comparison.

**Deliverable.** `cases/ingot_231t/` with `case.yml`, concentration profiles,
GCI table, and a digitisation note.

**Acceptance.** Positive/negative zones reproduced; GCI reported; digitisation
error stated and not hidden inside the model error.

---

### C06 · Quench distortion of large forgings — W74–W77

**Primary repo:** `e10-heat-treatment-inverse-design` · **Evidence: B** ·
**Reference:** Y2R07.

**Real problem.** Water quenching of a large forged block creates thermal
gradients, residual stress and distortion. A coupled thermal–mechanical–
metallurgical FEM model predicted the distortion pattern and the maximum
thickness reduction with a **0.5 mm deviation** from measurement.

**Data strategy.** Phase properties and distortion measurements are not open.
Use literature-property ranges and an open surrogate geometry; report the
0.5 mm number as the paper's result, not ours.

**Tool chain.** property table with uncertainty → 3D thermal–phase–stress
coupling (simplified in-house) → surrogate for quench-medium choice → Pareto
study (distortion vs hardness).

**Deliverable.** `cases/forge_quench/` with a sensitivity study and a
distortion-vs-hardness front.

**Acceptance.** Mesh convergence shown; surrogate error measured against the
full model; no claim of matching the 0.5 mm plant result.

---

### C07 · Quench cracking with a damage criterion — W79–W82

**Primary repo:** `e10-heat-treatment-inverse-design` · **Evidence: B** ·
**Reference:** Y2R08.

**Real problem.** Quench cracking in high-alloy tool steel is driven by residual
stress and microstructural state. A coupled FEM model with the Oyane damage
criterion predicted crack-initiation locations in a V-notch specimen, validated
experimentally by crack morphology.

**Data strategy.** Experimental damage thresholds are not open. Calibrate the
criterion on documented literature ranges and run an in-silico V-notch case.

**Tool chain.** thermal–phase–stress FEM → Oyane damage → temperature-dependent
threshold → crack-location map → surrogate for screening quench schedules.

**Deliverable.** `cases/quench_crack/` with a damage map, threshold sensitivity
and a clear "predicted risk, not certified life" limitation.

**Acceptance.** Crack-location prediction shown to be sensitive to threshold;
uncertainty band reported.

---

### C08 · LPBF keyhole and porosity — W83–W86

**Primary repo:** `e09-lpbf-melt-pool-am-bench` · **Evidence: A** ·
**References:** Y2R09, Y2R15.

**Real problem.** In laser powder bed fusion, excessive energy density creates
a vapour depression (keyhole) and pores. NIST AM-Bench 2022 Challenge 3 measured
single-track IN718 melt pools under seven power/speed/spot conditions.
Published high-fidelity models reported up to **11% deviation in average
keyhole depth** and **2–8% in absorption time profile**.

**Data strategy.** AM-Bench data are public. Use them directly and record
measurement IDs and checksums.

**Tool chain.** Fortran FVM heat flow → simplified laser absorption model →
calibration against single-track geometry → validation on held-out conditions →
GCI and error bars.

**Deliverable.** `cases/ambench_keyhole/` with seven-condition comparison
table and calibrated heat-source parameters.

**Acceptance.** At least one condition is held out from calibration; errors
reported per condition, not only as a mean.

---

### C09 · Real-time LPBF defect classification — W87–W90

**Primary repo:** `e09-lpbf-melt-pool-am-bench` · **Evidence: A** ·
**References:** Y2R10, Y2R15.

**Real problem.** Post-build CT and sectioning detect defects only after the
build. A 2026 digital-twin study used AM-Bench IN625 and Ti-6Al-4V data with
hierarchical PINN surrogates and a CNN-LSTM classifier for six defect classes,
reporting macro-F1 **0.9841** and **98.72%** detection rate.

**Data strategy.** Use public AM-Bench data. Treat the reported edge latency
and scrap reduction as external results; do not reproduce them without the
same hardware and sensor streams.

**Tool chain.** melt-pool surrogate → thermal/geometry features → CNN-LSTM
classifier → conformal calibration → error analysis by defect class.

**Deliverable.** `cases/am_defect_twin/` with a per-class F1 table, confusion
matrix and ablation against a physics-free baseline.

**Acceptance.** Class imbalance handled explicitly; at least one physics
feature shown to change performance; latency measured on our own hardware or
not claimed.

---

### C10 · Steel surface-defect segmentation — W92–W95

**Primary repo:** `e06-steel-defect-cv` · **Evidence: A** ·
**References:** Y2R11, Y2R14.

**Real problem.** Severstal uses high-frequency cameras and needed pixel-level
localisation and classification of surface defects. A published U-Net/FPN
ensemble reported mean Dice above **0.915 (public)** and **0.905 (private)** at
over 1.5 images/s, then in the top 2% of the competition.

**Data strategy.** Kaggle Severstal data are public under competition terms.
Record the competition rules in `data/SOURCES.md`; never redistribute raw
images in the repository.

**Tool chain.** RLE mask decoder → U-Net/FPN baseline → per-class Dice →
inference timing → error gallery of small/faint defects.

**Deliverable.** `cases/severstal_segmentation/` with a per-class Dice table,
inference benchmark and a limitations section on class imbalance.

**Acceptance.** Per-class metrics, not just mean Dice; inference time measured
on one declared device.

---

### C11 · Fatigue strength of NIMS steels — W96–W99

**Primary repo:** `e05-calphad-mechanical-properties` · **Evidence: A** ·
**References:** Y2R12, Y2R03 (review context).

**Real problem.** Fatigue testing is slow and expensive. NIMS MatNavi provides
composition and processing data for 371 carbon/low-alloy, 48 carburizing and 18
spring steels. Published models reached R² above **0.97**, but the AIP review
warns that some models show **bimodal errors** and should be used cautiously.

**Data strategy.** Use the preprocessed supplementary dataset from Y2R12 where
licensing permits, or NIMS MatNavi under its terms. Record exact version.

**Tool chain.** composition/process features → baseline regression → gradient
boosting → SHAP vs metallurgical expectations → conformal intervals →
out-of-distribution flags → model card.

**Deliverable.** `cases/nims_fatigue/` with an error-distribution plot, not
only R².

**Acceptance.** Report error modality; intervals have empirical coverage;
OOD cases are identified rather than silently predicted.

---

### C12 · Hydrogen-assisted fatigue of pipeline steels — W100–W103

**Primary repo:** `e11-icme-end-to-end` · **Evidence: A** · **Reference:** Y2R13.

**Real problem.** Reusing natural-gas pipelines for hydrogen accelerates fatigue
crack growth. A 2025 study modelled API 5L X52, X70 and X100 using hydrogen
pressure and stress intensity factor as inputs; ANN Pearson R was **0.92 / 0.98
/ 0.95**, random forest R² reached **0.9963 / 0.9879 / 0.9925**, but RF failed
on unseen pressures while ANN interpolated better. Data and code are public.

**Data strategy.** Use the public repository listed in Y2R13, record its commit
hash, and keep the original train/test split.

**Tool chain.** ANN and RF reproduction → interpolation stress test → conformal
error bands → Paris-law phenomenological comparator → model card with safety
limitations.

**Deliverable.** `cases/h2_fatigue/` with per-grade parity plots, interpolation
table and a one-page integrity-management caveat.

**Acceptance.** Interpolation test executed exactly as described; low-pressure
degradation of accuracy reported; no safety claim beyond the data range.

---

## 5. Tool-interest coverage

| Tool / method | Cases where it is exercised |
|---|---|
| `metalkit` ingestion, schema, provenance | C01, C02, C03, C10, C11 |
| pandas / scikit-learn / XGBoost | C01, C02, C11, C12 |
| PyTorch / CNN-LSTM / PINN | C09 |
| SHAP / interpretability | C02, C03, C11 |
| Conformal / calibrated UQ | C01, C02, C09, C11, C12 |
| Modern Fortran CFD (`libthermo`) | C04, C05, C08 |
| FEM / damage mechanics | C06, C07 |
| Surrogate + Pareto inverse design | C06, C07 |
| NIST AM-Bench | C08, C09 |
| Kaggle / CV segmentation | C10 |
| pycalphad / thermodynamic features | Optional in C01, C11 if a TDB is available |

## 6. Quarterly gates for Year 2

| Gate | Week | Passing criteria |
|---|---|---|
| Y2G1 | W65 | Three B-level case reports with correct evidence language; no plant claim; data provenance complete |
| Y2G2 | W78 | Two CFD case reports with mesh convergence and GCI; digitisation error separated from model error |
| Y2G3 | W91 | Two AM case reports with public benchmark IDs; per-condition errors and held-out calibration |
| Y2G4 | W104 | Twelve case tags `c01`–`c12`; one cross-case article; honest limitations summary; all A-level numbers reproducible |

## 7. Risks and mitigations

- **Closed industrial data** → evidence levels A/B; B cases reproduce method only. Never invent plant numbers.
- **Digitising published figures** → record digitisation uncertainty and keep it separate from model error.
- **Surrogate data look convincing** → label every synthetic dataset in `data/SOURCES.md` and in figure captions.
- **Multi-repository cases** → one primary repo owns the case report; others link to it.
- **Scope creep** → four-week case boxes; if a case slips, use the quarterly review week, do not steal from the next case.

## 8. Reference map for Year 2

All entries were checked for existence on 24 November 2026. Numbers quoted in
the case cards come from these sources.

| ID | Citation |
|---|---|
| Y2R01 | Wang, R. *et al.* (2022). Hybrid Method for Endpoint Prediction in a Basic Oxygen Furnace. **Metals** 12(5), 801. DOI `10.3390/met12050801` |
| Y2R02 | Raza, O. *et al.* (2025). Prediction of Silicon Content in a Blast Furnace via Machine Learning: A Comprehensive Processing and Modeling Pipeline. **Materials** 18(3), 632. DOI `10.3390/ma18030632` |
| Y2R03 | Son, K. *et al.* (2021). Slag foaming estimation in the electric arc furnace using LSTM networks. **J. Materials Research and Technology** 12, 555–568. DOI `10.1016/j.jmrt.2021.02.085` |
| Y2R04 | Liu, Z. & Li, B. (2016). Transient motion of inclusion cluster in vertical-bending continuous casting caster. **Powder Technology** 287, 315–329. DOI `10.1016/j.powtec.2015.10.025` |
| Y2R05 | Chen, W., Ren, Y. & Zhang, L. (2018). Large Eddy Simulation on the Fluid Flow, Solidification and Entrapment of Inclusions in the Steel Along the Full Continuous Casting Slab Strand. **JOM** 70(12), 2968–2979. DOI `10.1007/s11837-018-3118-3` |
| Y2R06 | Tu, W., Shen, H. & Liu, B. (2014). Two-Phase Modeling of Macrosegregation in a 231 t Steel Ingot. **ISIJ International** 54(2), 351–355. DOI `10.2355/isijinternational.54.351` |
| Y2R07 | Bouissa, Y. *et al.* (2020). FEM modeling and experimental validation of quench-induced distortions of large size steel forgings. **Journal of Manufacturing Processes** 58, 592–605. DOI `10.1016/j.jmapro.2020.08.042` |
| Y2R08 | Gong, M. *et al.* (2026). Numerical simulation on quench cracking based on Oyane damage model. **Engineering Failure Analysis** 183, 110269. DOI `10.1016/j.engfailanal.2025.110269` |
| Y2R09 | Abdi, M., Mosbah, S. & Ayadi, M. (2025). High fidelity multi-physics modeling of laser metal interaction and keyhole dynamics in powder bed fusion. **Progress in Additive Manufacturing** 10, 1243–1260. DOI `10.1007/s40964-024-00702-0` |
| Y2R10 | Alfattani, R. & Hotami, M.M. (2026). Digital twin–driven multiscale modelling for real-time defect prediction in metal additive manufacturing. **Scientific Reports** 16, 27141. DOI `10.1038/s41598-026-58348-7` |
| Y2R11 | Qian, K. *et al.* (2020). Automated Detection of Steel Defects via Machine Learning based on Real-Time Semantic Segmentation. **ICVIP '19**, 42–46. DOI `10.1145/3376067.3376113` |
| Y2R12 | Agrawal, A. *et al.* (2014). Exploration of data science techniques to predict fatigue strength of steel from composition and processing parameters. **Integrating Materials and Manufacturing Innovation** 3, 8. DOI `10.1186/2193-9772-3-8` |
| Y2R13 | Aduwenye, P., Šebek, F. & Yeddu, H.K. (2025). Application of machine learning for predicting hydrogen-assisted fatigue crack growth. **Computational Materials Science** 260, 114207. DOI `10.1016/j.commatsci.2025.114207`. Data/code: `github.com/tRosJan/machine-learning-hydrogen-assisted-fatigue` |
| Y2R14 | Kaggle. **Severstal: Steel Defect Detection** competition. `kaggle.com/competitions/severstal-steel-defect-detection` |
| Y2R15 | NIST. **AM-Bench** additive manufacturing benchmark data. `nist.gov` / AM-Bench programme |
| Y2R16 | Chang, S.-M. & Thomas, B.G. (2021). Modeling of Inclusion Capture in a Steel Slab Caster with Vertical Section and Bending. **Metals** 11(4), 654. DOI `10.3390/met11040654` |

## 9. Starting rule

Do not begin C01 until Year 1 gate G2 has passed. Year 2 cases assume the data
quality gate, the model-card template and the V&V template are already working;
otherwise the cases become a way to hide weak foundations.
