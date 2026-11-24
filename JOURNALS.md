# Journal & Dataset Download List — Manual Acquisition Guide

> Version 2.0 · 24 November 2026 · companion to [`CASES.md`](CASES.md)
> **Purpose:** the complete, itemised list of every journal paper, book, standard
> and open dataset cited by the portfolio, with a direct link and a manual
> download route for each one. Use this to build your local `papers/pdf/`
> library by hand.
> All artefacts are in **English**.

---

## 0. How to use this document

1. Read **§2** once (the six-step recipe). It is the same for every item.
2. Start with **§4.1 Priority 1** — the 17 entries (14 papers/books + 3 open
   datasets) needed for cases C01–C04, i.e. what you need in the first 17 weeks.
3. For each row, click the **DOI link**, save the PDF using the filename in **§7**,
   and tick the box in **§8**.
4. If a paper is paywalled, follow the decision tree in **§3**. Do not skip the
   paper silently — record that it was inaccessible (§8 has a column for it).
5. **§6** tells you exactly which references belong to which case, so you can
   download case-by-case instead of all 55 at once.

Counts: **31** foundation references (`R01`–`R31`) + **16** industrial-case
papers (`Y2R01`–`Y2R16`) + **8** datasets/code (`D01`–`D08`) = **55 entries**.
Seven `R` entries are *compound* references bundling two papers — see **§5**;
those require two separate downloads, so the real PDF count is about 62.

---

## 1. Access and copyright policy (please read)

- **Use legal routes only.** This guide deliberately lists no shadow-library or
  pirate sources. Use publisher pages, open-access repositories, institutional
  access, interlibrary loan, or an author's own copy.
- **You may keep downloaded PDFs for private study.** You may **not** commit them
  to the GitHub repositories. Publisher PDFs are almost never redistributable,
  and the portfolio's `.gitignore` excludes `papers/pdf/`. What you commit is
  the **citation** (`references.bib`, `JOURNALS.md`, README `## References`) —
  never the file.
- **Record provenance, not possession.** A case report must cite the DOI even if
  you could not obtain the full text. §8 has an `Access` column for this.
- **Do not cite a paper you have not been able to read.** If a paywalled paper
  stays inaccessible, use it only bibliographically and say so in the case
  README (this is also rule 4 of `CASES.md` §8).
- Access status below is an **expectation based on the journal's normal model**,
  not a guarantee. Always verify at the DOI link. Licence terms change.

---

## 2. The six-step manual download recipe

For **every** row in §4:

| Step | Action |
|---|---|
| 1 | Click the DOI link (`https://doi.org/...`). It resolves to the publisher's article page. |
| 2 | Look for **"Download PDF"**, **"Full text"**, or an open-access padlock-free link. Save it. |
| 3 | If blocked, try the free full-text finders in order: **Unpaywall** (browser extension or `unpaywall.org`), **CORE** (`core.ac.uk`), **OpenAlex** (`openalex.org`), **Semantic Scholar** (`semanticscholar.org`), **Google Scholar** (`scholar.google.com` — check the `[PDF]` link on the right), **arXiv** (`arxiv.org`), **PubMed Central** (`pmc.ncbi.nlm.nih.gov`), and the author's institutional repository. |
| 4 | If still blocked, try **ResearchGate** / **Academia.edu** for an author-deposited copy, or the **corresponding author's homepage** (search the exact title + "PDF"). |
| 5 | If still blocked, use your **university/company library proxy or interlibrary loan**, or email the corresponding author. A polite one-paragraph request with the title and DOI usually works. |
| 6 | Rename the file per **§7**, put it in `papers/pdf/`, and tick **§8**. |

Useful generic portals (not a substitute for the DOI link, but they find legal
author copies):

| Portal | URL | Best for |
|---|---|---|
| DOI resolver | `https://doi.org/` | Always start here |
| Unpaywall | `https://unpaywall.org/` | Legal OA version of a paywalled paper |
| CORE | `https://core.ac.uk/` | Aggregated institutional repositories |
| OpenAlex | `https://openalex.org/` | OA location + citation graph |
| Semantic Scholar | `https://www.semanticscholar.org/` | OA PDF links |
| Google Scholar | `https://scholar.google.com/` | `[PDF]` links, author copies |
| arXiv | `https://arxiv.org/` | Preprints (R09, many ML papers) |
| PubMed Central | `https://pmc.ncbi.nlm.nih.gov/` | Life/materials science OA |
| Crossref search | `https://search.crossref.org/` | Confirm a DOI / find a missing one |
| J-STAGE | `https://www.jstage.jst.go.jp/` | ISIJ International and Japanese journals |
| NIST AM-Bench | `https://www.nist.gov/ambench` | Benchmark measurements and challenge data |

---

## 3. Paywall decision tree

```
DOI link ──► free PDF? ──► YES ──► save, tick §8, mark "OA"
                │
                NO
                ▼
   Unpaywall / CORE / OpenAlex / Semantic Scholar / Scholar [PDF]
                │
      found legal OA copy? ──► YES ──► save, mark "OA copy"
                │
                NO
                ▼
   arXiv preprint? (especially R04, R07, R09, R22, Y2R09, Y2R12)
                │
      found? ──► YES ──► save preprint, mark "preprint", note version
                │
                NO
                ▼
   ResearchGate / author homepage / institutional repository
                │
      found? ──► YES ──► save, mark "author copy"
                │
                NO
                ▼
   Library proxy / interlibrary loan / email corresponding author
                │
      obtained? ──► YES ──► save, mark "library/ILL"
                │
                NO
                ▼
   Mark "INACCESSIBLE" in §8. Cite by DOI only. Never invent a number
   from a paper you could not read.
```

---

## 4. Master download list

**Legend — Access:** `OA` = expected fully open access · `HYBRID` = subscription
journal with possible OA articles/author copies · `SUB` = subscription expected ·
`BOOK` = book/standard, buy or borrow · `DATA` = dataset or code, free download.

**Legend — Priority:** `1` = needed for C01–C04 (start here) · `2` = C05–C09 ·
`3` = C10–C12 and background.

---

### 4.1 Priority 1 — start here (C01–C04)

| ID | Full citation | Direct link | Type | Access | Used by | ✔ |
|---|---|---|---|---|---|---|
| R01 | Olson, G.B. (1997). Computational Design of Hierarchically Structured Materials. *Science* 277(5330), 1237–1242 | [10.1126/science.277.5330.1237](https://doi.org/10.1126/science.277.5330.1237) | Journal | SUB | C11, C12, narrative | ☐ |
| R02 | Jain, A., Ong, S.P., Hautier, G., *et al.* (2013). The Materials Project: A materials genome approach to accelerating materials innovation. *APL Materials* 1(1), 011002 | [10.1063/1.4812323](https://doi.org/10.1063/1.4812323) | Journal | OA | C04, D08 | ☐ |
| R03 | Agrawal, A. & Choudhary, A. (2016). Perspective: Materials informatics and big data — Realization of the "fourth paradigm". *APL Materials* 4, 053208 | [10.1063/1.4946894](https://doi.org/10.1063/1.4946894) | Journal | OA | C11 | ☐ |
| R04 | Ramprasad, R., Batra, R., Pilania, G., Mannodi-Kanakkithodi, A., Kim, C. (2017). Machine learning in materials informatics: recent applications and prospects. *npj Computational Materials* 3, 54 | [10.1038/s41524-017-0056-5](https://doi.org/10.1038/s41524-017-0056-5) | Journal | OA | C04 | ☐ |
| R05 | Butler, K.T., Davies, D.W., Cartwright, H., Isayev, O., Walsh, A. (2018). Machine learning for molecular and materials science. *Nature* 559(7715), 547–555 | [10.1038/s41586-018-0337-2](https://doi.org/10.1038/s41586-018-0337-2) | Journal | SUB | C04, C12 | ☐ |
| R06 | Ong, S.P., Richards, W.D., Jain, A., *et al.* (2013). Python Materials Genomics (pymatgen): A robust, open-source Python library for materials analysis. *Computational Materials Science* 68, 314–319 | no DOI in the plan — [search by title on Crossref](https://search.crossref.org/) or [Scholar](https://scholar.google.com/) | Journal | HYBRID | C04 | ☐ |
| R07 | Ward, L., Dunn, A., Faghaninia, A., *et al.* (2018). Matminer: An open source toolkit for materials data mining. *Computational Materials Science* 152, 60–69 | [10.1016/j.commatsci.2018.05.018](https://doi.org/10.1016/j.commatsci.2018.05.018) | Journal | HYBRID (arXiv preprint exists) | C01, C02, C04 | ☐ |
| R08 | Dunn, A., Wang, Q., Ganose, A., Dopp, D., Jain, A. (2020). Benchmarking materials property prediction methods: the Matbench test set and Automatminer reference algorithm. *npj Computational Materials* 6, 138 | [10.1038/s41524-020-00406-3](https://doi.org/10.1038/s41524-020-00406-3) | Journal | OA | C01, C04, D04 | ☐ |
| R16 | Voller, V.R. & Prakash, C. (1987). A fixed grid numerical modelling methodology for convection-diffusion mushy region phase-change problems. *Int. J. Heat Mass Transfer* 30(8), 1709–1719 | [10.1016/0017-9310(87)90317-6](https://doi.org/10.1016/0017-9310(87)90317-6) | Journal | SUB | **C03, C07, C09** | ☐ |
| R17 | Bennon, W.D. & Incropera, F.P. (1987). A continuum model for momentum, heat and species transport in binary solid-liquid phase change systems — I. Model formulation. *Int. J. Heat Mass Transfer* 30, 2161–2170 | [10.1016/0017-9310(87)90094-9](https://doi.org/10.1016/0017-9310(87)90094-9) | Journal | SUB | C03, C07 | ☐ |
| R19 | Voller, V.R. & Swaminathan, C.R. (1991). General source-based method for solidification phase change. *Numerical Heat Transfer B* | no DOI in the plan — [Scholar](https://scholar.google.com/) / [Crossref](https://search.crossref.org/) | Journal | SUB | C03 | ☐ |
| R20 | Patankar, S.V. (1980). *Numerical Heat Transfer and Fluid Flow*. Hemisphere | book — library / second-hand / publisher | Book | BOOK | C03, C07 | ☐ |
| R31 | Oberkampf, W.L. & Roy, C.J. (2010). *Verification and Validation in Scientific Computing*. Cambridge University Press; plus **ASME V&V 20** (2009) standard | book + standard — library / ASME | Book+standard | BOOK | C01, C03, C07, C11, C12 | ☐ |
| Y2R12 | Agrawal, A. *et al.* (2014). Exploration of data science techniques to predict fatigue strength of steel from composition and processing parameters. *Integrating Materials and Manufacturing Innovation* 3, 8 | [10.1186/2193-9772-3-8](https://doi.org/10.1186/2193-9772-3-8) | Journal | OA | C01, C02, C05, C12, D05 | ☐ |
| D01 | Buscema, M., Terzi, S. & Tastle, W. (2010). Steel Plates Faults [Dataset]. UCI Machine Learning Repository. CC BY 4.0 | [archive.ics.uci.edu/dataset/198/steel+plates+faults](https://archive.ics.uci.edu/dataset/198/steel+plates+faults) · DOI [10.24432/C5J88N](https://doi.org/10.24432/C5J88N) | Data | DATA | C01, C02 | ☐ |
| D04 | MatBench v0.1 (Dunn *et al.* 2020), 13 supervised tasks incl. `matbench_steels` | [matbench.materialsproject.org](https://matbench.materialsproject.org/) · [github.com/materialsproject/matbench](https://github.com/materialsproject/matbench) · [docs.materialsproject.org](https://docs.materialsproject.org/services/ml-and-ai-applications/matbench) | Data+code | DATA | C01, C04 | ☐ |
| D08 | Materials Project (CC BY 4.0, academic use) | [materialsproject.org](https://materialsproject.org/) | Data | DATA | C04 | ☐ |

---

### 4.2 Priority 2 — C05–C09

| ID | Full citation | Direct link | Type | Access | Used by | ✔ |
|---|---|---|---|---|---|---|
| R09 | Xiong, J., Zhang, T.-Y., Shi, S.-Q. (2020). Machine Learning of Mechanical Properties of Steels. *Science China Technological Sciences*; arXiv:2003.01943 | [10.1007/s11431-020-1599-5](https://doi.org/10.1007/s11431-020-1599-5) · [arXiv:2003.01943](https://arxiv.org/abs/2003.01943) | Journal + preprint | SUB / **OA preprint** | C02, C05 | ☐ |
| R10 | Choi, D.-K. (2019). Data-Driven Materials Modeling with XGBoost Algorithm and Statistical Inference Analysis for Prediction of Fatigue Strength of Steels. *Int. J. Precision Engineering and Manufacturing* 20(1) | [10.1007/s12541-019-00048-6](https://doi.org/10.1007/s12541-019-00048-6) | Journal | SUB | C05 | ☐ |
| R11 | Xiong, J. (2021). *Materials informatics and its application to metallic materials design and discovery*. PhD Thesis, The Hong Kong Polytechnic University | no DOI — [PolyU institutional repository](https://theses.lib.polyu.edu.hk/) or [Scholar](https://scholar.google.com/) | Thesis | OA (thesis repo) | C05 | ☐ |
| R12 | Chen, J., Wang, J., He, Y., *et al.* (2025). Investigation on the interpretable machine-learning model for predicting mechanical properties of DH auto-steel plates. *Materials Today Communications* | [10.1016/j.mtcomm.2025.112674](https://doi.org/10.1016/j.mtcomm.2025.112674) | Journal | HYBRID | C05 | ☐ |
| R13 | Otis, R. & Liu, Z.-K. (2017). pycalphad: CALPHAD-based Computational Thermodynamics in Python. *Journal of Open Research Software* 5(1), 1 | [10.5334/jors.140](https://doi.org/10.5334/jors.140) | Journal | OA | C05 | ☐ |
| R18 | Beckermann, C. & Viskanta, R. (1988); Ni, J. & Beckermann, C. (1991). A volume-averaged two-phase model for transport phenomena during solidification. *Metall. Mater. Trans. A* — **compound, see §5** | no DOI in the plan — [Crossref](https://search.crossref.org/) / [Scholar](https://scholar.google.com/) | Journal (×2) | SUB | C07 | ☐ |
| R21 | Rappaz, M. (1989). Modelling of microstructure formation in solidification processes. *International Materials Reviews* 34(1), 93 | no DOI in the plan — [Crossref](https://search.crossref.org/) / [Scholar](https://scholar.google.com/) | Journal | SUB | C07, C08 | ☐ |
| R22 | DeWitt, S., Rudraraju, S., Montiel, D., Andrews, W.B., Thornton, K. (2020). PRISMS-PF: A general framework for phase-field modeling with a matrix-free finite element method. *npj Computational Materials* 6, 29 | [10.1038/s41524-020-0298-5](https://doi.org/10.1038/s41524-020-0298-5) | Journal | OA | C08 | ☐ |
| R23 | Boettinger, W.J., Warren, J.A., Beckermann, C., Karma, A. (2002). Phase-field simulation of solidification. *Annual Review of Materials Research* 32 | no DOI in the plan — [Crossref](https://search.crossref.org/) / [Annual Reviews](https://www.annualreviews.org/) | Journal | SUB | C08 | ☐ |
| R24 | Burke, J.E. & Turnbull, D. (1952); Hillert, M. (1965) — grain growth law `dⁿ − d₀ⁿ = Kt` — **compound, see §5** | no DOI in the plan — [Scholar](https://scholar.google.com/) | Journal (×2) | SUB | C08 | ☐ |
| R27 | Khairallah, S.A., Anderson, A.T., Rubenchik, A., King, W.E. (2016). Laser powder-bed fusion additive manufacturing: Physics of complex melt flow and formation mechanisms of pores, spatter, and denudation zones. *Acta Materialia* 108, 36–45 | no DOI in the plan — [Crossref](https://search.crossref.org/) / [Scholar](https://scholar.google.com/) | Journal | SUB (LLNL author copy often available) | C09 | ☐ |
| R28 | King, W.E., *et al.* (2015). Observation of keyhole-mode laser melting in laser powder-bed fusion additive manufacturing. *J. Materials Processing Technology* | no DOI in the plan — [Crossref](https://search.crossref.org/) / [Scholar](https://scholar.google.com/) | Journal | SUB | C09 | ☐ |
| R29 | Rosenthal, D. (1946); Eagar, T.W. & Tsai, N.-S. (1983) — analytical weld-pool solution — **compound, see §5** | no DOI in the plan — [Scholar](https://scholar.google.com/) | Journal (×2) | SUB | C09 | ☐ |
| R30 | NIST **AM-Bench** (2018, 2022, 2025) measurement & challenge papers | [nist.gov/ambench](https://www.nist.gov/ambench) | Benchmark/data | DATA | C09, D06 | ☐ |
| Y2R01 | Wang, R. *et al.* (2022). Hybrid Method for Endpoint Prediction in a Basic Oxygen Furnace. *Metals* 12(5), 801 | [10.3390/met12050801](https://doi.org/10.3390/met12050801) | Journal | OA (MDPI) | C05 | ☐ |
| Y2R02 | Raza, O. *et al.* (2025). Prediction of Silicon Content in a Blast Furnace via Machine Learning: A Comprehensive Processing and Modeling Pipeline. *Materials* 18(3), 632 | [10.3390/ma18030632](https://doi.org/10.3390/ma18030632) | Journal | OA (MDPI) | C05 | ☐ |
| Y2R03 | Son, K. *et al.* (2021). Slag foaming estimation in the electric arc furnace using LSTM networks. *J. Materials Research and Technology* 12, 555–568 | [10.1016/j.jmrt.2021.02.085](https://doi.org/10.1016/j.jmrt.2021.02.085) | Journal | OA | C05 | ☐ |
| Y2R04 | Liu, Z. & Li, B. (2016). Transient motion of inclusion cluster in vertical-bending continuous casting caster. *Powder Technology* 287, 315–329 | [10.1016/j.powtec.2015.10.025](https://doi.org/10.1016/j.powtec.2015.10.025) | Journal | SUB | C07 | ☐ |
| Y2R05 | Chen, W., Ren, Y. & Zhang, L. (2018). Large Eddy Simulation on the Fluid Flow, Solidification and Entrapment of Inclusions in the Steel Along the Full Continuous Casting Slab Strand. *JOM* 70(12), 2968–2979 | [10.1007/s11837-018-3118-3](https://doi.org/10.1007/s11837-018-3118-3) | Journal | SUB | C07 | ☐ |
| Y2R06 | Tu, W., Shen, H. & Liu, B. (2014). Two-Phase Modeling of Macrosegregation in a 231 t Steel Ingot. *ISIJ International* 54(2), 351–355 | [10.2355/isijinternational.54.351](https://doi.org/10.2355/isijinternational.54.351) | Journal | OA ([J-STAGE](https://www.jstage.jst.go.jp/)) | C07 | ☐ |
| Y2R09 | Abdi, M., Mosbah, S. & Ayadi, M. (2025). High fidelity multi-physics modeling of laser metal interaction and keyhole dynamics in powder bed fusion. *Progress in Additive Manufacturing* 10, 1243–1260 | [10.1007/s40964-024-00702-0](https://doi.org/10.1007/s40964-024-00702-0) | Journal | HYBRID | C09 | ☐ |
| Y2R10 | Alfattani, R. & Hotami, M.M. (2026). Digital twin–driven multiscale modelling for real-time defect prediction in metal additive manufacturing. *Scientific Reports* 16, 27141 | [10.1038/s41598-026-58348-7](https://doi.org/10.1038/s41598-026-58348-7) | Journal | OA | C09 | ☐ |
| Y2R11 | Qian, K. *et al.* (2020). Automated Detection of Steel Defects via Machine Learning based on Real-Time Semantic Segmentation. *ICVIP '19*, 42–46 | [10.1145/3376067.3376113](https://doi.org/10.1145/3376067.3376113) | Conference | SUB (ACM DL) | C06 | ☐ |
| Y2R14 | Kaggle. **Severstal: Steel Defect Detection** competition | [kaggle.com/competitions/severstal-steel-defect-detection](https://www.kaggle.com/competitions/severstal-steel-defect-detection) | Data | DATA (account + rules) | C06, D03 | ☐ |
| Y2R15 | NIST. **AM-Bench** additive manufacturing benchmark data | [nist.gov/ambench](https://www.nist.gov/ambench) | Data | DATA | C09, D06 | ☐ |
| Y2R16 | Chang, S.-M. & Thomas, B.G. (2021). Modeling of Inclusion Capture in a Steel Slab Caster with Vertical Section and Bending. *Metals* 11(4), 654 | [10.3390/met11040654](https://doi.org/10.3390/met11040654) | Journal | OA (MDPI) | C07 | ☐ |
| D02 | NEU-DET surface defect database (Northeastern University, 6 defect classes) | no canonical DOI — search "NEU-DET surface defect database" on [Scholar](https://scholar.google.com/) / [GitHub](https://github.com/) / Kaggle; verify licence before use | Data | DATA | C02, C06 | ☐ |
| D03 | Kaggle Severstal: Steel Defect Detection — same as Y2R14 | [kaggle.com/competitions/severstal-steel-defect-detection](https://www.kaggle.com/competitions/severstal-steel-defect-detection) | Data | DATA | C06 | ☐ |
| D05 | NIMS MatNavi / Agrawal *et al.* (2014) fatigue-strength supplementary dataset | start from [10.1186/2193-9772-3-8](https://doi.org/10.1186/2193-9772-3-8) (supplementary files); MatNavi via [mits.nims.go.jp](https://mits.nims.go.jp/) (registration may be required) | Data | DATA | C05 | ☐ |
| D06 | NIST AM-Bench 2022 Challenge 3 (IN718 single tracks) — same as R30/Y2R15 | [nist.gov/ambench](https://www.nist.gov/ambench) | Data | DATA | C09 | ☐ |

---

### 4.3 Priority 3 — C10–C12 and background

| ID | Full citation | Direct link | Type | Access | Used by | ✔ |
|---|---|---|---|---|---|---|
| R14 | Kaufman, L. & Ansara, I. (1973); Sundman, B., Jansson, B., Andersson, J.-O. (1985). *CALPHAD* 9, 153 — **compound, see §5** | no DOI in the plan — [Crossref](https://search.crossref.org/) / [Scholar](https://scholar.google.com/) | Journal (×2) | SUB | C05 (background) | ☐ |
| R15 | Saunders, N. & Miodownik, A.P. (1998). *CALPHAD: A Comprehensive Guide*. Pergamon | book — library / second-hand | Book | BOOK | C05 (background) | ☐ |
| R25 | Hall, E.O. (1951); Petch, N.J. (1953) — Hall–Petch `σ_y = σ₀ + k d^(−1/2)` — **compound, see §5** | no DOI in the plan — [Scholar](https://scholar.google.com/) | Journal (×2) | SUB | C04, C05 (constraint) | ☐ |
| R26 | Avrami, M. (1939); Koistinen, D.P. & Marburger, R.B. (1959) — JMAK & martensite fraction — **compound, see §5** | no DOI in the plan — [Scholar](https://scholar.google.com/) | Journal (×2) | SUB | C08, C10 | ☐ |
| Y2R07 | Bouissa, Y. *et al.* (2020). FEM modeling and experimental validation of quench-induced distortions of large size steel forgings. *Journal of Manufacturing Processes* 58, 592–605 | [10.1016/j.jmapro.2020.08.042](https://doi.org/10.1016/j.jmapro.2020.08.042) | Journal | SUB | C10 | ☐ |
| Y2R08 | Gong, M. *et al.* (2026). Numerical simulation on quench cracking based on Oyane damage model. *Engineering Failure Analysis* 183, 110269 | [10.1016/j.engfailanal.2025.110269](https://doi.org/10.1016/j.engfailanal.2025.110269) | Journal | SUB | C10 | ☐ |
| Y2R13 | Aduwenye, P., Šebek, F. & Yeddu, H.K. (2025). Application of machine learning for predicting hydrogen-assisted fatigue crack growth. *Computational Materials Science* 260, 114207 | [10.1016/j.commatsci.2025.114207](https://doi.org/10.1016/j.commatsci.2025.114207) | Journal | HYBRID | C11, D07 | ☐ |
| D07 | Public data & code for Y2R13 (API 5L X52/X70/X100) | [github.com/tRosJan/machine-learning-hydrogen-assisted-fatigue](https://github.com/tRosJan/machine-learning-hydrogen-assisted-fatigue) | Data+code | DATA | C11 | ☐ |

---

## 5. Compound references — these need more than one PDF

Seven `R` IDs in `GRAND_PLAN.md` §6 bundle two historically linked papers into
one line. If you download only one, your reference is incomplete. Split them as
follows (search by the exact author/title on [Crossref](https://search.crossref.org/)
or [Google Scholar](https://scholar.google.com/)):

| ID | Download A | Download B | Why both |
|---|---|---|---|
| R14 | Kaufman & Ansara (1973), *CALPHAD* | Sundman, Jansson & Andersson (1985), *CALPHAD* 9, 153 | Foundations of the Gibbs/sublattice models |
| R18 | Beckermann & Viskanta (1988) | Ni & Beckermann (1991), *Metall. Mater. Trans. A* | Two-phase solidification model, original + volume-averaged form |
| R24 | Burke & Turnbull (1952) | Hillert (1965) | Grain-growth law and its theoretical basis |
| R25 | Hall (1951) | Petch (1953) | The two independent experiments behind Hall–Petch |
| R26 | Avrami (1939) | Koistinen & Marburger (1959) | JMAK kinetics + martensite fraction equation |
| R29 | Rosenthal (1946) | Eagar & Tsai (1983) | Analytical moving heat source, original + temperature-field form |
| R31 | Oberkampf & Roy (2010), Cambridge UP | ASME V&V 20 (2009) standard | Book for method, standard for reporting format |

Name the two files with a suffix, e.g. `R25_hall1951.pdf` and
`R25_petch1953.pdf`, and keep both under the same ID in `references.bib`.

---

## 6. Per-case download checklist

Use this to fetch only what one project needs. Every case README's
`## Journal references` section must match this list.

| Case | Repository | References to download |
|---|---|---|
| **C01** | `e01-infra-toolchain` | R07, R08, R31, Y2R12, D01, D04 |
| **C02** | `e02-data-lake-quality-gate` | R07, R09, Y2R12, D01, D02 |
| **C03** | `e03-fortran-solver-core` | R16, R17, R19, R20, R31 |
| **C04** | `e04-matbench-benchmark` | R02, R04, R05, R06, R07, R08, D04, D08 |
| **C05** | `e05-calphad-mechanical-properties` | R09, R10, R11, R12, R13, R14, R15, Y2R01, Y2R02, Y2R03, Y2R12, D05 |
| **C06** | `e06-steel-defect-cv` | Y2R11, Y2R14, D02, D03 |
| **C07** | `e07-cfd-macrosegregation` | R16, R17, R18(A+B), R20, R21, R31, Y2R04, Y2R05, Y2R06, Y2R16 |
| **C08** | `e08-phase-field-microstructure` | R21, R22, R23, R24(A+B), R26(A) |
| **C09** | `e09-lpbf-melt-pool-am-bench` | R27, R28, R29(A+B), R30, Y2R09, Y2R10, Y2R15, D06 |
| **C10** | `e10-heat-treatment-inverse-design` | R26(A+B), Y2R07, Y2R08 |
| **C11** | `e11-icme-end-to-end` | R01, R03, R31, Y2R13, D07 |
| **C12** | `e12-release-paper-portfolio` | R01, R05, R07, R31, Y2R12 |

**Smallest possible start:** C01 needs only **4 papers + 2 datasets**
(R07, R08, R31, Y2R12, D01, D04) — three of them open access. That is enough to
begin week 1 without a single paywall.

---

## 7. Local file naming and folder layout

The planning artefacts live at the workspace root; the BibTeX library and the
paper notes live in the E12 repository folder. Downloaded PDFs stay local and
are never committed.

```
D:/Github/Metallurgy Project/
├── JOURNALS.md                              <- this file (root, committed to root Git)
├── CASES.md                                 <- master case plan (root)
├── e12-release-paper-portfolio/
│   └── papers/
│       ├── references.bib                   <- full BibTeX (committed to E12)
│       ├── notes/                           <- reading notes (committed to E12)
│       ├── LOCAL_CATALOG.md                 <- your private download log (NOT committed)
│       └── pdf/                             <- downloaded PDFs (NEVER committed)
│           ├── R01_olson1997_science.pdf
│           ├── R08_dunn2020_matbench.pdf
│           ├── R25_hall1951.pdf
│           ├── R25_petch1953.pdf
│           ├── Y2R01_wang2022_bof.pdf
│           └── ...
└── eNN-.../
    └── data/raw/                            <- downloaded datasets (NOT committed)
```

Filename rule: `<ID>_<first-author><year>_<short-slug>.pdf`, lowercase, no
spaces, ASCII only. For compound references add the second author as a suffix
(see §5). Datasets do not go in `pdf/` — they go in the owning repository's
`data/raw/` (also gitignored) with a `data/SOURCES.md` entry and checksum.

The root `.gitignore` and `e12-release-paper-portfolio/.gitignore` already
contain the required rules:

```
papers/pdf/
papers/LOCAL_CATALOG.md
data/raw/*
!data/raw/.gitkeep
```

`LOCAL_CATALOG.md` should record, per item: ID, filename, download date,
source URL, access route (OA / OA copy / preprint / author copy / library / ILL
/ INACCESSIBLE), and DOI verification. This is your evidence that the citation
was actually checked.

---

## 8. Download tracking sheet

Copy this into `papers/LOCAL_CATALOG.md` and tick as you go.

| ID | Filename | Date | Access route | DOI verified | Notes |
|---|---|---|---|---|---|
| R01 | ☐ | | | ☐ | |
| R02 | ☐ | | | ☐ | |
| R03 | ☐ | | | ☐ | |
| R04 | ☐ | | | ☐ | |
| R05 | ☐ | | | ☐ | |
| R06 | ☐ | | | ☐ | no DOI in plan — find via Crossref |
| R07 | ☐ | | | ☐ | arXiv preprint likely |
| R08 | ☐ | | | ☐ | |
| R09 | ☐ | | | ☐ | use arXiv:2003.01943 if paywalled |
| R10 | ☐ | | | ☐ | |
| R11 | ☐ | | | ☐ | PolyU thesis repository |
| R12 | ☐ | | | ☐ | |
| R13 | ☐ | | | ☐ | |
| R14 A/B | ☐ | | | ☐ | compound — 2 files |
| R15 | ☐ | | | ☐ | book |
| R16 | ☐ | | | ☐ | **critical benchmark** |
| R17 | ☐ | | | ☐ | **critical benchmark** |
| R18 A/B | ☐ | | | ☐ | compound — 2 files |
| R19 | ☐ | | | ☐ | |
| R20 | ☐ | | | ☐ | book |
| R21 | ☐ | | | ☐ | |
| R22 | ☐ | | | ☐ | |
| R23 | ☐ | | | ☐ | |
| R24 A/B | ☐ | | | ☐ | compound — 2 files |
| R25 A/B | ☐ | | | ☐ | compound — 2 files |
| R26 A/B | ☐ | | | ☐ | compound — 2 files |
| R27 | ☐ | | | ☐ | LLNL author copy likely |
| R28 | ☐ | | | ☐ | |
| R29 A/B | ☐ | | | ☐ | compound — 2 files |
| R30 | ☐ | | | ☐ | NIST AM-Bench — data, not PDF |
| R31 A/B | ☐ | | | ☐ | book + ASME standard |
| Y2R01 | ☐ | | | ☐ | |
| Y2R02 | ☐ | | | ☐ | |
| Y2R03 | ☐ | | | ☐ | |
| Y2R04 | ☐ | | | ☐ | |
| Y2R05 | ☐ | | | ☐ | |
| Y2R06 | ☐ | | | ☐ | |
| Y2R07 | ☐ | | | ☐ | |
| Y2R08 | ☐ | | | ☐ | |
| Y2R09 | ☐ | | | ☐ | |
| Y2R10 | ☐ | | | ☐ | |
| Y2R11 | ☐ | | | ☐ | |
| Y2R12 | ☐ | | | ☐ | |
| Y2R13 | ☐ | | | ☐ | |
| Y2R14 | ☐ | | | ☐ | Kaggle — data, not PDF |
| Y2R15 | ☐ | | | ☐ | NIST — data, not PDF |
| Y2R16 | ☐ | | | ☐ | |
| D01 | ☐ | | | ☐ | UCI — data |
| D02 | ☐ | | | ☐ | NEU-DET — verify licence |
| D03 | ☐ | | | ☐ | Kaggle — data |
| D04 | ☐ | | | ☐ | MatBench — data/code |
| D05 | ☐ | | | ☐ | NIMS / Agrawal supplementary |
| D06 | ☐ | | | ☐ | AM-Bench — data |
| D07 | ☐ | | | ☐ | GitHub — code/data |
| D08 | ☐ | | | ☐ | Materials Project — data |

---

## 9. Verification and caveats

- All DOIs printed here are copied **verbatim** from `GRAND_PLAN.md` §6 and
  `YEAR2_PLAN.md` §8, where their existence was checked on 24 November 2026.
  Where the plan records **no DOI**, this document says so and gives a
  title-based search route instead of inventing one. Do the same yourself.
- `R06`, `R18`, `R19`, `R21`, `R23`, `R24`, `R25`, `R26`, `R27`, `R28`, `R29`,
  `R11`, `R14`, `R15`, `R20` have **no DOI in the plan**. When you find the real
  DOI, add it to `references.bib` and to this table — that is a useful
  contribution to your own repository.
- `Y2R08` (2026) and `Y2R10` (2026) are very recent; verify volume/page
  numbers and the final DOI at the publisher before citing them in a case README.
- Access status (`OA` / `HYBRID` / `SUB`) is an expectation from the journal's
  usual model, not a verified per-article fact. Confirm at the DOI link.
- **Open datasets are not journals** but are included because `CASES.md` §1
  forbids plant data; every case depends on one of them. Their licences differ —
  record each in `data/SOURCES.md` before use.
- Never commit publisher PDFs, Kaggle images, or API keys. See §1 and §7.

---

## 10. Related documents

| Document | Role |
|---|---|
| [`CASES.md`](CASES.md) | Master case-driven plan; §1 data policy, §3 case map, §4 case cards, §8 reference policy |
| [`GRAND_PLAN.md`](GRAND_PLAN.md) §6 | Curated reference map `R01`–`R31` with the role of each citation |
| [`YEAR2_PLAN.md`](YEAR2_PLAN.md) §8 | Industrial-case reference map `Y2R01`–`Y2R16` |
| [`papers/references.bib`](e12-release-paper-portfolio/papers/references.bib) | Full BibTeX for all IDs |
| [`REPOSITORIES.md`](REPOSITORIES.md) | Which repository owns each case |
| [`WEEKLY_PLAN.md`](WEEKLY_PLAN.md) | 52-week cadence and gates |
