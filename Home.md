# Welcome to the MUMMY wiki!

## Introduction

This is the wiki for the `burden_testing` repository, nicknamed MUMMY, which contains a software suite for running rare variant aggregation tests from next-generation sequencing data. It started out as a collection of perl scripts wrapping the [MONSTER software](http://galton.uchicago.edu/~mcpeek/software/MONSTER/). It was used in this configuration to run the analyses for [this article](https://pubmed.ncbi.nlm.nih.gov/30405126/) and [this one](https://doi.org/10.1101/854752). This early version has been released as v1.0, available for download in the [releases section](https://github.com/hmgu-itg/burden_testing/releases/tag/v1.0). In this configuration, it is a "MONSTER wrapper", hence the nickname.

In order to maximise compatibility and ease of deployment, we have packaged the software in a singularity container. We have also added support for a second software, SMMAT, which is described in [this article](https://pubmed.ncbi.nlm.nih.gov/30639324/). Like MONSTER, SMMAT allows fitting a mixed model, thereby taking into account fine population structure and other random effects. It also has an efficient implementation that makes it orders of magnitude faster to run than MONSTER.

## Value added

MUMMY simplifies running SMMAT and MONSTER, in that it takes care of all the format conversions for you. It also writes genome-wide gene set files and performs variant selection for every gene according to the selection and weighting criteria of your choosing.


## Quick Start

* First, head over to the [installation page](https://github.com/hmgu-itg/burden_testing/wiki/Prerequisites-and-installation)
* [Prepare](https://github.com/hmgu-itg/burden_testing/wiki/Data-input) your data
* Then, read about the [three pipelines](https://github.com/hmgu-itg/burden_testing/wiki/Pipelines-overview) you can run using this software.
* Finally, [prepare your data]() and run!

## Data input

[describe the input files needed]
