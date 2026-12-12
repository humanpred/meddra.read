
<!-- README.md is generated from README.Rmd. Please edit that file -->

# meddra.read <a href="https://humanpred.github.io/meddra.read/"><img src="man/figures/logo.svg" align="right" height="139" alt="meddra.read website" /></a>

<!-- badges: start -->

[![Lifecycle:
experimental](https://img.shields.io/badge/lifecycle-experimental-orange.svg)](https://lifecycle.r-lib.org/articles/stages.html#experimental)
[![CRAN
status](https://www.r-pkg.org/badges/version/meddra.read)](https://CRAN.R-project.org/package=meddra.read)
[![Codecov test
coverage](https://codecov.io/gh/humanpred/meddra.read/graph/badge.svg)](https://app.codecov.io/gh/humanpred/meddra.read)
[![R-CMD-check](https://github.com/humanpred/meddra.read/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/humanpred/meddra.read/actions/workflows/R-CMD-check.yaml)
<!-- badges: end -->

The goal of meddra.read is to read in the MedDRA source distribution
files into a data.frame usable in R.

## Installation

Install the released version from CRAN:

``` r
install.packages("meddra.read")
```

or the development version from GitHub:

``` r
remotes::install_github("humanpred/meddra.read")
```

## Example

Here is how to load MedDRA data. You must have a directory with the
MedAscii and SeqAscii distribution files, they are not allowed to be
publicly distributed.

``` r
library(meddra.read)
meddra_raw <- read_meddra("/path/to/meddra_dist")
meddra_data <- join_meddra(meddra_raw)
smq_data <- join_smq(meddra_raw)
```

The package also bundles a small, fictional MedDRA-format dataset for
trying it out: `system.file("example_meddra", package = "meddra.read")`.
