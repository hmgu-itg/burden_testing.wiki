# Welcome to the MUMMY wiki!

## Introduction

This is the wiki for the `burden_testing` repository, nicknamed MUMMY, which contains a software suite for running rare variant aggregation tests from next-generation sequencing data. It started out as a collection of perl scripts wrapping the [MONSTER software](http://galton.uchicago.edu/~mcpeek/software/MONSTER/). It was used in this configuration to run the analyses for [this article](https://pubmed.ncbi.nlm.nih.gov/30405126/) and [this one](https://doi.org/10.1101/854752). This early version has been released as v1.0, available for download in the [releases section](https://github.com/hmgu-itg/burden_testing/releases/tag/v1.0). In this configuration, it is a "MONSTER wrapper", hence the nickname.

In order to maximise compatibility and ease of deployment, we have packaged the software in a singularity container. We have also added support for a second software, SMMAT, which is described in [this article](https://pubmed.ncbi.nlm.nih.gov/30639324/). Like MONSTER, SMMAT allows fitting a mixed model, thereby taking into account fine population structure and other random effects. It also has an efficient implementation that makes it orders of magnitude faster to run than MONSTER.

## Value added

MUMMY simplifies running SMMAT and MONSTER, in that it takes care of all the format conversions for you. It also writes genome-wide gene set files and performs variant selection for every gene according to the selection and weighting criteria of your choosing.


## Pipeline overview

 ** Note: ** We recommend using SMMAT even in a single-cohort setting for its computational efficiency.
### Single-cohort variant aggregation test using MONSTER

#### 1. Prepare resource files

#### 2. Run the tests

### Script version

The list of prerequisites needed is described [here](https://github.com/hmgu-itg/burden_testing/wiki/Script-Version-Requirements).
[add install steps]

### Single-cohort variant aggregation test and meta-analysis using SMMAT

#### 1. Create variant lists, for every cohort
This is a simple file describing the chromosome, position and alleles of all the variants present in your cohort. It is produced by the `step1` script, which is documented [here]().

#### 2. Merge variant lists (meta-analysis only)
In case several cohorts are to be meta-analysed, merge variant lists into a single unified file, and apply the variant filters you think are appropriate.

#### 3. Prepare resource files, for every cohort
These are resource files that the pipeline needs in order to perform variant selection. They are downloaded from various Internet resources and converted into a format the pipeline understands. Use the `prepare_regions` command for this, documented [here]().

#### 4. Create set file, once across all cohorts
Taking as input your single-cohort or merged variant list, create a set file

## Data input

[describe the input files needed]
