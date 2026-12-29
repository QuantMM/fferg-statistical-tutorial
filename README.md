# Statistical Modeling of ffERG Response Profiles: An R Tutorial

[![DOI](https://zenodo.org/badge/github/1514340595.svg)](https://doi.org/10.5281/zenodo.25704104)

This repository hosts **Supplementary Material 2** for the article

> Kim, S., & Suh, M. *Statistical Modeling of Full-Field Electroretinography Response Profiles: A Practical Tutorial from Conventional Approaches to Flexible Models.* Manuscript submitted to *Experimental Eye Research*.

The tutorial uses R to show, step by step, how different analytical strategies represent repeated stimulus measurements in full-field electroretinography (ffERG) intensity–response profiles and account for within-subject dependence. It is written for eye researchers who know ffERG data well but have limited training in statistics.

**Read the tutorial online:** https://quantmm.github.io/fferg-statistical-tutorial/

## Contents

The tutorial has four parts:

1. **Setup and data import**: the experimental design and preparing the data.
2. **Exploratory data analysis**: individual and group-level response profiles.
3. **Common statistical approaches**: ANOVA at single stimulus levels, ANOVA on summary measures (mean and peak response), nonparametric alternatives, repeated-measures ANOVA and linear mixed-effects models.
4. **Generalized additive models (GAMs)**: nonlinear response profiles, with subject-level random effects.

## Repository structure

| File | Description |
|---|---|
| `index.html` | The full tutorial: R code, output and explanations. GitHub Pages serves this file. |
| `data/11steps Scoptopic.csv` | Tutorial dataset: scotopic ffERG responses of 28 rats (6, 6, 8 and 8 per group) at 11 light intensities (308 rows). |
| `CITATION.cff` | Citation information for this repository. |
| `LICENSE` | MIT License for the R code. |
| `LICENSE-CC-BY-4.0.md` | CC BY 4.0 notice for the text, figures and data. |

## Dataset

The dataset comes from McClinton et al. (2020), a 2 × 2 factorial study of diet (control vs. carrot supplementation) and disease status (non-diabetic vs. diabetic) in rats. It is redistributed here with the permission of the original study authors.

| Variable | Description |
|---|---|
| `ratid` | Animal identifier |
| `light` | Light intensity step (5–15) |
| `awave` | a-wave amplitude |
| `bwave` | b-wave amplitude (not used in the tutorial) |
| `lightbwave` | Stimulus intensity at each step, in log units (not used in the tutorial) |
| `OP` | Oscillatory potential amplitude (not used in the tutorial) |
| `diet` | Diet group (0 = control, 1 = carrot supplementation) |
| `disease` | Disease status (0 = non-diabetic, 1 = diabetic) |

The worked examples use `ratid`, `light`, `awave`, `diet` and `disease`. The tutorial dataset is the analysis source for every example in the tutorial. Do not assume it is identical to the dataset originally analyzed in SAS by McClinton et al. (2020).

**Source study:** McClinton, K. J., Aliani, M., Kuny, S., Sauvé, Y., & Suh, M. (2020). Differential effect of a carotenoid-rich diet on retina function in non-diabetic and diabetic rats. *Nutritional Neuroscience, 23*(11), 838–848. https://doi.org/10.1080/1028415X.2018.1563664

## Reproducing the analyses

1. Install R (version 4.5.0 or later is recommended) and, optionally, RStudio.
2. Install the required packages:

   ```r
   install.packages(c("ggplot2", "knitr", "ez", "lme4", "lmerTest", "mgcv"))
   ```

3. Create a project folder, make a subfolder named `data` and save `11steps Scoptopic.csv` there.
4. Copy the code blocks from the tutorial into your R session in order. Each code block has a copy button.

The tutorial was generated with R 4.5.0, ggplot2 3.5.2, ez 4.4.0, lme4 1.1.37, lmerTest 3.1.3, mgcv 1.9.1 and knitr 1.50.

## How to cite

If you use this tutorial, please cite both the article and this repository.

> Kim, S., & Suh, M. (2026). *Statistical Modeling of ffERG Response Profiles: An R Tutorial* (Version 1.0.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25704105

To cite all versions of this repository (always resolving to the latest version), use the concept DOI: https://doi.org/10.5281/zenodo.25704104

GitHub's **"Cite this repository"** button (right sidebar) gives the citation in APA and BibTeX format, using `CITATION.cff`.

## License

- **R code:** [MIT License](LICENSE)
- **Text, figures and data:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CC-BY-4.0.md)

## Contact

Sunmee Kim, Department of Psychology, University of Manitoba (sunmee.kim@umanitoba.ca)
