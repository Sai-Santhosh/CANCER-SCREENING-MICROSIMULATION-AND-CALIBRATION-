<!-- README.md is generated from README.Rmd. Please edit that file -->

# Cancer Natural History and Screening: Discrete-Event Simulation and Calibration Pipeline

**Author:** Sai Santhosh V C  
**License:** MIT (see [LICENSE](LICENSE))

- [Overview](#overview)
- [File directory](#file-directory)
- [Installation](#installation)
- [Methodology references](#methodology-references)

## Overview

This repository contains a discrete-event simulation (DES) modeling pipeline for cancer natural history, screening interventions, and population health. The project implements:

- **Mathematical and optimization models** for cancer-related research (disease progression, screening strategies).
- **Microsimulation / Monte Carlo** models of disease progression and cancer care processes.
- **Model calibration** using observational and registry-style targets via:
  - **IMABC** (Incremental Mixture Approximate Bayesian Computation), and
  - **BayCANN** (Bayesian Calibration with Artificial Neural Networks).
- **Statistical analysis** and validation of model outputs against calibration targets.
- **R** as the primary language, with Stan for Bayesian calibration and optional TensorFlow/Keras for BayCANN.

The pipeline follows a transparent, reproducible structure suitable for health services research and medical decision modeling. The model schema (cancer natural history and screening) is illustrated below.

<figure id="id">
<img src="figs/model_schema_screening.png" class="class"
style="width:70.0%;height:70.0%"
alt="Figure 1. Cancer natural history and screening model schema" />
<figcaption aria-hidden="true"><strong>Figure 1</strong>. Cancer natural
history and screening model schema</figcaption>
</figure>

## File directory

The repository layout follows the [DARTH](http://darthworkgroup.com) coding framework (see Alarid-Escudero et al., *PharmacoEconomics*, 2019).

- `analysis`: Core R scripts run in numeric order for calibration, validation, and application. `00_create_priors.R` is optional (target-informed priors). Use either `02_IMABC` or `02_BayCANN` for calibration.
- `configs`: YAML configuration files for paths and parameters (bladder, colorectal, simulated).
- `data`: Input data for calibration (targets, priors, SEER-style survival inputs).
- `output`: Generated outputs from analysis scripts.
- `figs`: Figures produced by the analysis.
- `R`: R functions used by the analysis (model inputs, decision model, calibration, BayCANN helpers).
- `stan`: Stan model for BayCANN calibration.
- `_ground_truth`: Scripts and data to simulate artificial ground truth and validate the pipeline.
- `tests`: Unit tests for key functions.

The `slurm` subfolders contain `sbatch` scripts for running analyses on a SLURM HPC cluster (optional).

## Installation

Tested with R 4.4.x on Windows/macOS.

1. Install [R](https://www.r-project.org/) and [RStudio](https://www.rstudio.com/products/rstudio/download/) if needed.

2. Clone the repository (replace with your repo URL):

``` bash
git clone https://github.com/<your-username>/cancer_modeling_des.git
cd cancer_modeling_des
```

3. Open the RStudio project `tutorial_cancer_modeling_des.Rproj`.

4. Restore dependencies:

``` r
renv::restore()
```

5. For **BayCANN**, install TensorFlow per [tensorflow.rstudio.com/install](https://tensorflow.rstudio.com/install/). Example:

``` r
install.packages("remotes")
remotes::install_github("rstudio/tensorflow")
reticulate::install_python()
library(tensorflow)
install_tensorflow(envname = "r-tensorflow")
```

Verify with:

``` r
library(tensorflow)
tf$constant("Hello TensorFlow!")
```

6. Adjust `configs/*.yaml` and data under `data/` as needed for your cancer site or scenario.

## Methodology references

- **DARTH framework:** Alarid-Escudero F, Krijkamp EM, Pechlivanoglou P, Jalal HJ, Kao SYZ, Yang A, Enns EA. A Need for Change! A Coding Framework for Improving Transparency in Decision Modeling. *PharmacoEconomics*. 2019;37(11):1329–1339.

- **IMABC:** Rutter CM, Ozik J, DeYoreo M, Collier N. Microsimulation model calibration using Incremental Mixture Approximate Bayesian Computation. *Ann Appl Stat*. 2019;13(4):2189–212.

- **BayCANN:** Jalal H, Trikalinos TA, Alarid-Escudero F. BayCANN: Streamlining Bayesian calibration with artificial neural network metamodeling. *Front Physiol*. 2021;12:662314.

- **Emulator-based calibration (CISNET):** Pineda-Antunez C, Seguin C, van Duuren LA, Knudsen AB, Davidi B, Nascimento de Lima P, et al. Emulator-Based Bayesian Calibration of the CISNET Colorectal Cancer Models. *Med Decis Making*. 2024;44(5):543–53.
