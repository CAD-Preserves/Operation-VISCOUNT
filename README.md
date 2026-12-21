# Operation-VISCOUNT

<div align = "center">
  <img src = "https://cdn.confoederatio.org/logos/preserves_coat_of_arms_logo.png" height = "64"> &nbsp; <img src = "https://confoederatio.org/gfx/interface/logos/crd_coat_of_arms_logo.png" height = "64"> 
</div>

> [!IMPORTANT]
> Within **Confoederatio**, <ins>Operations</ins> refer to internal sprints whose codebases are not planned to be maintained for the long-term, unlike <ins>Projects</ins>, which are intended to face end users. Operational outputs are typically entrusted to the **Preservés** after completion.

<img src = "https://cdn.confoederatio.org/velkscala/viscount_planning_map.png" width = "100%">
<div align = "center">Figure 1. Macroregions by order-of-precedence within VISCOUNT, grouped by statistical convenience. Codenames are used to avoid geographical/cultural connotations.</div>

## Abstract.

**VISCOUNT** was originally arranged as a hybrid headcount reassessment and subadministrative mapping effort for [Eoscala](https://github.com/ConfoederatioVF/Eoscala) and [Atlas](https://github.com/ConfoederatioVF/Atlas) across the entire Holocene.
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
