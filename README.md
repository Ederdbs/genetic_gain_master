# Genetic Gain — Master's Dissertation

R code and functions used to estimate **genetic gain** for corn grain yield
in southern Brazil, developed for the master's dissertation:

> Silva, E. D. B. (2015). *Ganho genético para produtividade de grãos de
> milho na região sul do Brasil*. Master's dissertation, Universidade
> Federal de Santa Maria. <https://repositorio.ufsm.br/handle/1/5135>

The study analyzed 30,292 grain-yield observations from 135 corn genotypes
evaluated in 2,826 trials (2001–2013), estimating an overall genetic gain of
79 kg/ha/year via a mixed-model approach, with a larger gain above 700 m
elevation (94 kg/ha/year) than below it (74 kg/ha/year).

## Contents

- `Ganho_Genetico_vignette.Rmd` — a self-contained vignette demonstrating
  the two genetic-gain functions on **simulated** data (see below).

### The two genetic-gain functions

- `g_ven()` — pairwise comparison of consecutive years using only the
  cultivars common to both years (Vencovsky method), tested via ANOVA.
- `g_like()` — linear mixed model (REML, `lme4`) plus Bayesian resampling
  (`MCMCglmm`) to estimate the genotype random effect and the genetic gain
  between years from those solutions.

## Data availability

The original trial data behind the dissertation are **proprietary** and are
not included in this repository. `Ganho_Genetico_vignette.Rmd` reproduces
the same analysis workflow on a fully simulated dataset (calibrated to the
79 kg/ha/year gain reported in the dissertation) so the functions can be
inspected and reused without the original data.

## Requirements

R packages: `reshape`, `plyr`, `lme4`, `lmerTest`, `MCMCglmm`, `lattice`,
`latticeExtra`, `coda`, `gridExtra`.
