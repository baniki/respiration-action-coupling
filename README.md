# Respiration–Action Coupling During Self-Initiated Action

R code for the main analyses of:

> Shibata, H., & Ohira, H. (2026). *Respiration–action coupling during self-initiated action:
> Evidence for action alignment with ongoing breathing.* **Biological Psychology.**
> DOI: [add on publication]

## Scope

This repository contains the R code for the **main-text analyses**: basic measurements
(Results 3.1), the exhalation-ratio analysis (Figure 3), and the respiratory interval and
depth mixed-effects models (Figure 4).

The circular-uniformity (Hodges–Ajne) and PPC analyses with Figure 2, and the exploratory /
Supplementary analyses, were run in MATLAB or in separate scripts. That code, and the
individual-level data, are available from the corresponding author on reasonable request.

## Structure

```
respiration-action-coupling/
├── respiration-action-coupling.Rproj
├── README.md
├── .gitignore
├── analysis/                            # run in order
│   ├── 01_read_data.Rmd                 #   import, exclusions, basic measurements (3.1)
│   ├── 02_exhalation_ratio.Rmd          #   exhalation-ratio analysis (Fig. 3)
│   └── 03_respiratory_interval_depth.Rmd#   interval & depth mixed models (Fig. 4)
├── data/                                # (git-ignored) place data here — on request
└── figures/                             # (git-ignored) output
```

## Requirements

R ≥ 4.3.1:

```r
install.packages(c(
  "tidyverse", "rstatix", "tidyplots", "lme4", "lmerTest", "emmeans", "here"
))
```

## Use

1. Open `respiration-action-coupling.Rproj` in RStudio.
2. Place the data under `data/` (obtained on request).
3. Knit the notebooks in order (01 → 02 → 03). Paths resolve from the project root via
   `here::here()`, so nothing is machine-specific.

**Depth normalization (03).** Methods 2.6.2 z-scores half-cycle amplitudes within each
participant over *all* valid half-cycles from the whole task. The depth CSV here holds the
event-window half-cycles; to match the manuscript exactly, supply per-participant mean/SD
from the full half-cycle table (MATLAB output) in the marked chunk.

## Data availability

Individual-level data are not shared here (informed-consent constraints) and are available
from the corresponding author on reasonable request. The scripts expect data under `data/`
and write figures to `figures/`; both are git-ignored.

## Contact

Hiroshi Shibata — shibata.hiroshi.r6@f.mail.nagoya-u.ac.jp

*Please cite the paper if you reuse any part of this code.*
