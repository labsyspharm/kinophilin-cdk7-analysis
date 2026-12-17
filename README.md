# Kinophilin CDK7 inhibitor PRISM analysis

Analysis of PRISM cell line viability profiling for YKL-5-124 and analogs
(YNW-042, YNW-10-135, ...) against DepMap biomarkers (expression, CRISPR,
dependency) and with pathway enrichment (FORA / FGSEA).

Scripts:
- `prism.Rmd` — the full analysis. Reproduces all figures and tables in the manuscript.

Outputs are stored in the following directories:
- `prism/` — model results, enrichment tables, supplementary xlsx
- `plots/prism/` — figures

## Data

No input data are stored in this repository. `prism.Rmd` downloads every
input file directly from Synapse when it runs, using
`synExtra::synDownloader()`. Files are cached in `~/data`, so they are only
downloaded the first time. You need a Synapse account, and you must be logged in
(`synapser::synLogin()`).

| Synapse ID    | Contents                                        |
|---------------|-------------------------------------------------|
| `syn73616950` | PRISM MTS030 results (zip)                      |
| `syn74766124` | PRISM MTS031 results (zip, includes YNW-042)    |
| `syn73616961` | PRISM YKL-5-124 results (zip)                   |
| `syn73615969` | DepMap biomarker matrices (HDF5)                |
| `syn75113176` | DepMap gene dependency scores (CSV)             |
| `syn73674394` | DepMap cell line metadata (CSV)                 |

## Runtime

The full analysis should complete within about 3 hours on a machine with
12 cores. The model fitting and enrichment steps run in parallel with up to
11 workers (`plan(multicore, workers = 11)`). Change `workers` to match your
machine. `multicore` forks processes, so it is not available on Windows or
inside RStudio. Use `plan(multisession, workers = 11)` on Windows or RStudio.

Fitted models are saved to `prism/model_res_raw_*.qs2`. If these files exist,
the model fitting is skipped on later runs.

## Runtime dependencies

Developed with R 4.6.1.

CRAN:

```r
install.packages(c(
  "tidyverse", "here", "conflicted", "powerjoin", "hdf5r", "qs2", "readxl",
  "openxlsx", "furrr", "future", "lme4", "lmerTest", "emmeans", "broom",
  "broom.mixed", "car", "ashr", "msigdbr", "ggrepel", "ggbeeswarm", "ggrastr",
  "ggvenn", "ggnewscale", "ggthemes", "paletteer", "envalysis", "scales",
  "systemfonts", "seriation", "cluster", "withr"
))
```

Bioconductor:

```r
BiocManager::install("fgsea")
```

Synapse access:

- **synapser** — the official Synapse R client, distributed through Sage
  Bionetworks' own repository rather than CRAN:
  `install.packages("synapser", repos = c("http://ran.synapse.org", "https://cloud.r-project.org"))`.
  Requires a (free) Synapse account; log in once with `synapser::synLogin()`
  (or set up a personal access token).
- **synExtra** — helper functions for downloading and caching Synapse files,
  installed from GitHub: `remotes::install_github("ArtemSokolov/synExtra")`.

Installation typically takes less than 15 minuts on MacOS and Windows, and substantially
longer on Linux due to compilation of many packages from source.

## Package versions

Versions used to produce the results (R 4.6.1, macOS, aarch64).

| Package     | Version    | Source       |
|-------------|------------|--------------|
| ashr        | 2.2-63     | CRAN         |
| broom       | 1.0.12     | CRAN         |
| broom.mixed | 0.2.9.7    | CRAN         |
| car         | 3.1-5      | CRAN         |
| cluster     | 2.1.8.2    | CRAN         |
| conflicted  | 1.2.0      | CRAN         |
| dplyr       | 1.2.1      | CRAN         |
| emmeans     | 2.0.3      | CRAN         |
| envalysis   | 0.7.0      | CRAN         |
| fgsea       | 1.38.0     | Bioconductor |
| forcats     | 1.0.1      | CRAN         |
| furrr       | 0.4.0      | CRAN         |
| future      | 1.70.0     | CRAN         |
| ggbeeswarm  | 0.7.3      | CRAN         |
| ggnewscale  | 0.5.2      | CRAN         |
| ggplot2     | 4.0.3      | CRAN         |
| ggrastr     | 1.0.2      | CRAN         |
| ggrepel     | 0.9.8      | CRAN         |
| ggthemes    | 5.2.0      | CRAN         |
| ggvenn      | 0.1.19     | CRAN         |
| hdf5r       | 1.3.12     | CRAN         |
| here        | 1.0.2      | CRAN         |
| lme4        | 2.0-1      | CRAN         |
| lmerTest    | 3.2-1      | CRAN         |
| lubridate   | 1.9.5      | CRAN         |
| Matrix      | 1.7-5      | CRAN         |
| msigdbr     | 26.1.0     | CRAN         |
| openxlsx    | 4.2.8.1    | CRAN         |
| paletteer   | 1.7.0      | CRAN         |
| powerjoin   | 0.2.0      | CRAN         |
| purrr       | 1.2.2      | CRAN         |
| qs2         | 0.2.0      | CRAN         |
| readr       | 2.2.0      | CRAN         |
| readxl      | 1.4.5      | CRAN         |
| scales      | 1.4.0      | CRAN         |
| seriation   | 1.5.8      | CRAN         |
| stringr     | 1.6.0      | CRAN         |
| synapser    | 2.1.5.356  | ran.synapse.org |
| synExtra    | 0.4.4      | GitHub       |
| systemfonts | 1.3.2      | CRAN         |
| tibble      | 3.3.1      | CRAN         |
| tidyr       | 1.3.2      | CRAN         |
| tidyverse   | 2.0.0      | CRAN         |
| withr       | 3.0.3      | CRAN         |


## License

The code in this repository is released under the MIT License (see `LICENSE.md`).
