
_**Note:** We recommend using SMMAT even in a single-cohort setting for its computational efficiency._

You can run 3 different pipelines using MUMMY:
![](https://github.com/hmgu-itg/burden_testing/blob/master/SMMAT_pipelines.png?raw=true)

### Pipeline 1. Single-cohort variant aggregation test using MONSTER

#### 1. Prepare resource files

#### 2. Run the tests

### Script version

The list of prerequisites needed is described [here](https://github.com/hmgu-itg/burden_testing/wiki/Script-Version-Requirements).
[add install steps]

### Pipeline 2. Single-cohort variant aggregation test using SMMAT

#### 1. Create variant lists, for every cohort
This is a simple file describing the chromosome, position and alleles of all the variants present in your cohort. It is produced by the `step1` script, which is documented [here]().

#### 2. Merge variant lists (meta-analysis only)
In case several cohorts are to be meta-analysed, merge variant lists into a single unified file, and apply the variant filters you think are appropriate.

#### 3. Prepare resource files, for every cohort
These are resource files that the pipeline needs in order to perform variant selection. They are downloaded from various Internet resources and converted into a format the pipeline understands. Use the `prepare_regions` command for this, documented [here]().

#### 4. Create set file, once across all cohorts
Taking as input your single-cohort or merged variant list, create a set file
