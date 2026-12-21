# Operation-VISCOUNT

<div align = "center">
  <img src = "https://cdn.confoederatio.org/logos/preserves_coat_of_arms_logo.png" height = "64"> &nbsp; <img src = "https://confoederatio.org/gfx/interface/logos/crd_coat_of_arms_logo.png" height = "64"> 
</div>

> [!IMPORTANT]
> Within **Confoederatio**, <ins>Operations</ins> refer to internal sprints whose codebases are not planned to be maintained for the long-term, unlike <ins>Projects</ins>, which are intended to face end users. Operational outputs are typically entrusted to the **Preservés** after completion.

> [!WARNING]
> You are looking at **internal research**. Internal research is not typically intended or optimised for end users, and contains primitive artefacts which often need correction at later data pipeline stages, or human review.

<img src = "https://cdn.confoederatio.org/velkscala/viscount_planning_map.png" width = "100%">
<div align = "center">Figure 1. Macroregions by order-of-precedence within VISCOUNT, grouped by statistical convenience. Codenames are used to avoid geographical/cultural connotations.</div>

## Abstract.

**VISCOUNT** was a headcount reassessment and subadministrative mapping effort developed for [Velkscala](https://github.com/ConfoederatioVF/Velkscala) and [Atlas](https://github.com/ConfoederatioVF/Atlas) across the entire Holocene. It was originally developed between 8 November 2026 and 11 December 2026, and functions purely as a raw input for Stadestér/Velkscala, providing substrata rasters and settlement gazetteers for later processing in areas more established datasets do not cover.
- E-mail: [vf@confoederatio.org](mailto:vf@confoederatio.org)
- Viscount Research Dump: [Datavault](https://datavault.confoederatio.org/s/KQGzFH3xmYpcAXC) | [Intellte](https://intellte.confoederatio.org/) | ⚠️ The latter website is a WIP for storing internal research and manuscripts.
- **Repositories by macroregion:** [1. CENTAUR-II](https://github.com/CAD-Preserves/CENTAUR) | [2. POLARIS-II](https://github.com/CAD-Preserves/POLARIS) | [3. PRETA](https://github.com/CAD-Preserves/PRETA) | [4. JADE](https://github.com/CAD-Preserves/JADE) | [5. INDUS](https://github.com/CAD-Preserves/INDUS) | [6. CASTLE](https://github.com/CAD-Preserves/CASTLE) | [7. MANDALA](https://github.com/CAD-Preserves/MANDALA) | [8. SARAY](https://github.com/CAD-Preserves/SARAY) | [9. HANDBOOK](https://github.com/CAD-Preserves/HANDBOOK) | [10. MAGNETIC](https://github.com/CAD-Preserves/MAGNETIC) | [11. QUIPU](https://github.com/CAD-Preserves/QUIPU) | [12. JAGUAR](https://github.com/CAD-Preserves/JAGUAR) | [13. AUSTRAL](https://github.com/CAD-Preserves/AUSTRAL) | [14. NICETHI](https://github.com/CAD-Preserves/NICETHI)
- Legacy macroregions: [1. CENTAUR-I](https://github.com/ConfoederatioVF/Project-CENTAUR) | [2. POLARIS-I](https://github.com/ConfoederatioVF/Project-POLARIS)

---

Each macroregion has a list of relatively uniform literature reviews, structured into chapters. Each chapter has subchapters, which each contain a literature review and settlement gazetteer, alongside associated bibliographies, figures, and `.Rmd` reproduction files. These gazetteers are used to form settlement layers per macroregion, which are integrated into [Stadestér](https://github.com/ConfoederatioVF/Stadester).

A summary paper, typically titled 'Studies on Population' is placed at the root of the folder, serving as a table of contents for the macroregion. A `manifests/` folder contains metadata `.json5` files, and root figures are contained in `figures/`. Shared resources are placed in the `_shared/` folder, typically split between:
1. `census/`: Census scrapes for the target macroregion.
2. `gis/`: GIS datasets for the given macroregion, typically demographic regions not directly related to political boundaries.
3. `scripts/`: Data wrangling scrapes for the target macroregion, mainly related to kriging and proxy modelling.
4. `settlements/`: Gazetteer packs for the target macroregion to be merged into Stadestér.
5. `sites_<subregion>/`: Archaeological registry scrapes for the target macroregion.
6. `subadmin/`: HGIS dataset scrapes for the target macroregion (ADM0-ADM3). Integrated into Atlas.

Finally, project-wide resources are placed in private folders, mostly regarding shared GIS resources and research dumps, as well as Intellte and `.Rmd` relevant assets.

---

## Methodology.

<img src = "https://cdn.confoederatio.org/velkscala/autotracer_model_01.png" width = "100%">
<div align = "center">Figure 2. Diagnostic plots for the autotracer model used in VISCOUNT for producing subadministrative maps.</div><br>

**Automation Efforts:**

As a bottom-up effort aimed at assessing human population across the entire globe at a 5-arcmin. resolution with vector-based settlements and enumerations where available, VISCOUNT leaned significantly on automated techniques in production. The replication of our methods is recommended only for the slightly insane.

This brute-force pathway was split into four separate tools:
1. Recursive scrapers, typically using Puppeteer/Selenium.
2. Retrieval-augmented generation (RAG) over the scraper-built context, typically in swarms of auditor-worker pairs with enforced random spot-checks. Once finished, a system-wide auditing swarm was used to ensure complete coverage prior to handoff for human refinement.
3. Custom computer vision models fine-tuned for georeferencing and segmentation, used in reconstructing subadministrative divisions. See [Harbinger](https://github.com/ConfoederatioVF/Harbinger) for the previous generation of this model.
4. Historical toponym harnesses using System One models for name/settlement flagging paired with remediation agents.

Finally, automated test gates were imposed for kriging and mass-conservation, alongside invariant contracts to prevent behavioural regression, mass culling, or ungrounded synthetic data. After passing, subchapters would be passed off for human-in-the-loop refinement and manual review via [Dataview](https://dataview.confoederatio.org/)-driven EDA and CI/CD.

**Dasymetric Allocation:**

For an initial substrata, we modelled carrying capacity based on a coupled Miami-Montréal model with additive terms: [Ramankutty et al. (2002)](https://doi.org/10.1046/j.1466-822x.2002.00294.x) for agricultural capacity, [Binford (2001)](https://archive.org/details/constructingfram0000binf)-[Eriksson et al. (2012)](https://www.pnas.org/doi/10.1073/pnas.1209494109) for aquatic capacity, and [Tallavaara et al. 2018](https://www.pnas.org/doi/pdf/10.1073/pnas.1715638115) for hunter-gatherers.

<img src = "https://cdn.confoederatio.org/velkscala/carrying_capacity_10000BC.png" width = "100%">
<div align = "center">Figure 3. Modelled carrying capacity for 10000BC, factoring in coastal changes (Hollinger).</div><br>

Finally, for substrata regression kriging, we made sure to scrape every publicly-accessible archaeological register open to the internet. This was kriged over the carrying capacity substrata, and scaled by regional chapter estimations. Bottom-up scaling was used to preserve finer administrative details where enumerations and reliable estimates were present, following an ADM3 > ADM2 > ADM1 schedule with temporal reconciliation and coarse mass conservation.

This yielded true substrata population rasters which could then be composited for Velkscala, via settlement composition and reconciliation, ensuring globally consistent population rasters.
