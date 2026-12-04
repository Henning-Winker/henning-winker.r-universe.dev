# Henning Winker's R-universe

[![R-universe status](https://henning-winker.r-universe.dev/badges/:registry)](https://github.com/r-universe/henning-winker)
[![Packages](https://henning-winker.r-universe.dev/badges/:total)](https://henning-winker.r-universe.dev/)

R packages for fisheries stock assessment, population trend analysis, simulation
and harvest strategy evaluation, developed for capacity-building and training
courses.

Packages are built automatically for **Windows, macOS and Linux** at
<https://henning-winker.r-universe.dev>. You install ready-made binaries with
`install.packages()`: no Rtools, Xcode or compiler needed, even for the
packages with compiled TMB code.

---

## Quick install

Copy and paste this into R:

```r
repos <- c(
  hw   = "https://henning-winker.r-universe.dev",
  flr  = "https://flr.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
)

install.packages(
  c("JABBA3", "JARA2", "FLicc", "FLiccApp", "cpueTargeting", "FLOSS", "mmsyFM", "casimir"),
  repos = repos
)
```

All three repositories are needed: your packages come from here, the FLR
dependencies (`FLCore`, `ggplotFL`, `FLBRP`, `FLasher`, `FLife`, `FLRef`, ...)
from the [FLR universe](https://flr.r-universe.dev), and everything else from
CRAN.

To install just one package, replace the vector with its name, e.g.
`install.packages("JABBA3", repos = repos)`.

---

## Packages

### [JABBA3](https://henning-winker.r-universe.dev/JABBA3) &nbsp;·&nbsp; [GitHub](https://github.com/Henning-Winker/JABBA3) &nbsp;·&nbsp; [User guide](https://henning-winker.github.io/JABBA3/)
**Bayesian state-space surplus production models in RTMB.**
The next generation of JABBA (Just Another Bayesian Biomass Assessment). Fits
state-space surplus production models in well under a second, with full
posteriors via `tmbstan` (NUTS) when needed. Inputs and outputs follow FLR
conventions for use with `ggplotFL`, `FLRef` and `mse`, and helpers convert
classic JABBA inputs.

### [JARA2](https://henning-winker.r-universe.dev/JARA2) &nbsp;·&nbsp; [GitHub](https://github.com/Henning-Winker/JARA2) &nbsp;·&nbsp; [User guide](https://henning-winker.github.io/JARA2/)
**State-space population trend analysis for IUCN Red List assessments in RTMB.**
The next generation of JARA (Just Another Red-list Assessment). Fits a random
walk with drift to relative indices, census counts or mixed trends in about a
second, and turns the change over three generations into IUCN category
probabilities (criteria A1-A4, with uncertainty in generation length). Adds
time blocks with break effects, STARS change-point screening, joint indicators
across stocks, OSA residuals, retrospective Red List status and hindcasting,
with JABBA3-style graphics. Takes data frames, `FLIndices` and JABBA/JABBA3
inputs.

### [FLicc](https://henning-winker.r-universe.dev/FLicc) &nbsp;·&nbsp; [GitHub](https://github.com/Henning-Winker/FLicc) &nbsp;·&nbsp; [User guide](https://henning-winker.github.io/FLicc/FLicc_user_guide.html) &nbsp;·&nbsp; [Intro vignette](https://henning-winker.github.io/FLicc/FLicc_intro_vignette.html)
**Length-interval catch-curve models in TMB.**
FLR-friendly implementation of equilibrium multi-gear length-interval
catch-curve models, inspired by `fishblicc`, for data-limited assessment from
length-frequency data.

### [FLiccApp](https://henning-winker.r-universe.dev/FLiccApp) &nbsp;·&nbsp; [GitHub](https://github.com/sschirico/FLiccApp) &nbsp;·&nbsp; [Website](https://sschirico.github.io/FLiccApp/) &nbsp;·&nbsp; [User guide](https://sschirico.github.io/FLiccApp/articles/fliccapp-02-user-guide.html)
**Shiny app for FLicc length-based assessment.**
A step-by-step app on top of FLicc: load length compositions by gear and year,
enter life history, set selectivity and catch shares, fit and check the model,
compare runs and ensembles, and read the spawning potential ratio (SPR), F
relative to the SPR target and length-based indicators. Every step calls an
FLicc function, so a run can be repeated in a script. Start it with
`FLiccApp::run_app()`. By Sophia Chirico and Henning Winker.

### [cpueTargeting](https://henning-winker.r-universe.dev/cpueTargeting) &nbsp;·&nbsp; [GitHub](https://github.com/Henning-Winker/cpueTargeting) &nbsp;·&nbsp; [Website](https://henning-winker.github.io/cpueTargeting/) &nbsp;·&nbsp; [Real-data guide](https://henning-winker.github.io/cpueTargeting/real-data-guide.html) &nbsp;·&nbsp; [Logbook OM guide](https://henning-winker.github.io/cpueTargeting/logbook-om-guide.html)
**Simulators and tools for CPUE targeting and standardization.**
Multispecies operating models for exploring spatial and vertical targeting
(including longline hook-depth by hooks-between-floats), plus a step-by-step
toolbox for real catch and effort data: formatting, species curves, fleet and
catch-composition exploration, habitat-based subsetting, and targeting
covariates via PCA and clustering of fishing tactics.

### [FLOSS](https://henning-winker.r-universe.dev/FLOSS) &nbsp;·&nbsp; [GitHub](https://github.com/Henning-Winker/FLOSS) &nbsp;·&nbsp; [Website](https://henning-winker.github.io/FLOSS/) &nbsp;·&nbsp; [User guide](https://henning-winker.github.io/FLOSS/articles/floss-02-user-guide.html)
**FL Operating model and Sampling Simulator.**
Builds multi-fleet, multi-species age-structured operating models from
life-history parameters, selectivity, catchability and a target MSY, and
generates the data such fisheries produce: catch, effort, CPUE, survey
indices, length frequencies and biological samples. Designed for trainers who
need realistic example datasets with a known truth.

### [mmsyFM](https://henning-winker.r-universe.dev/mmsyFM) &nbsp;·&nbsp; [GitHub](https://github.com/Henning-Winker/mmsyFM) &nbsp;·&nbsp; [Website](https://henning-winker.github.io/mmsyFM/)
**Multispecies MSY fleet model for mixed-fishery harvest strategies.**
Simulates fleet segments allocating fishing days across métiers by expected
profit, on top of surplus-production stocks. Finds multispecies MSY subject to
a safeguard for every stock, and tunes and tests effort- and closure-based
harvest strategies with assessment and implementation error.

### [casimir](https://henning-winker.r-universe.dev/casimir) &nbsp;·&nbsp; [GitHub](https://github.com/Henning-Winker/casimir) &nbsp;·&nbsp; [Website](https://henning-winker.github.io/casimir/) &nbsp;·&nbsp; [User guide](https://henning-winker.github.io/casimir/articles/casimir-02-user-guide.html)
**Catch sampling inference methods: a catch estimator simulator for training.**
Simulates a small-scale fishery with known landings (from the logbook
simulator of `cpueTargeting`), lets trainees design a stratified multi-stage
landing-site survey, draw samples with optional planted field problems, raise
them to catch per species with the FAO training estimators, and compare
designs by bias, precision and cost. Includes a `shiny` app with a hide-truth
switch for trainers.

---

## For course participants

**Make it permanent.** To avoid typing the repositories every time, add them
to your `.Rprofile` so `install.packages()` and `update.packages()` just work:

```r
usethis::edit_r_profile()   # opens the file; paste the line below, save, restart R
options(repos = c(hw   = "https://henning-winker.r-universe.dev",
                  flr  = "https://flr.r-universe.dev",
                  CRAN = "https://cloud.r-project.org"))
```

**Update before a course.**

```r
update.packages(ask = FALSE, repos = repos)
```

**Troubleshooting**

- *"package 'X' is not available"*: check that all three repositories are in
  `repos`, and that your R version is recent (R ≥ 4.1; binaries are built for
  the current and previous R release).
- *Installation asks to compile from source*: answer **No** to install the
  ready-made binary.
- *Old version still loaded*: restart R (in RStudio: Session → Restart R)
  and try again.
- Check your setup with `packageVersion("JABBA3")` and `sessionInfo()`.

---

## Acknowledgements

FLR packages are maintained by the [FLR project](https://flr-project.org) and
hosted at <https://flr.r-universe.dev>. Infrastructure by
[R-universe](https://r-universe.dev) (rOpenSci).

## For maintainers

Packages are listed in [`packages.json`](packages.json). R-universe rebuilds
on every push to a listed repository, but users only receive an update through
`update.packages()` when the `Version:` field in `DESCRIPTION` is bumped.
Build logs: <https://github.com/r-universe/henning-winker/actions>.
