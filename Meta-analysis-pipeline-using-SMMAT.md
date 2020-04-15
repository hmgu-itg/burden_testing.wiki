## Step 1: Creating per-cohort group files

This step extract all positions and alleles in the cohort of interest. This is to inform the variant selector of the available pool of variants. This is achieved using the `step1` script.

### Syntax
```bash
step1 [cohort_name] [vcf_file]

   [cohort_name] : name of the cohort
   [vcf_file]    : tabixed, gzipped VCF file. This can be single-chromosome or an autosomal file (but nothing else).
```

If you are using Singularity, then you have to wrap the call in a singularity one, like so:
```bash
singularity exec -B $(pwd) burden.1.6 step1 $COHORT_NAME $VCF_PATH
```

If you are using a job scheduler like SLURM, the call becomes:
```bash
sbatch --mem 2G -e step1.e -o step1.o --wrap "singularity exec -B $(pwd) burden.1.6 step1 $COHORT_NAME $VCF_PATH"
```

This task is not memory-intensive so small requirements should be sufficient. 

The output files will have the standardized naming `[cohort_name][.chrom_name].variantlist.gz` where `chrom_name` is automatically determined by the script.

If you produced per-chromosome files, you will need to concatenate them before the merging step can be run:
```bash
for i in {1..22}; do zcat $cohort_name.chr$i.variantlist.gz; done | gzip > $cohort_name.all.variantlist.gz
```

## Intermediate Step: Merging

This step can only be run with access to all variant files above from all cohorts. It merges all observed variation across the populations of study and applies filters.

### Syntax
```
collapse_varfiles.R [output_filename] [[file_1] ... ]

   [output_filename] : self-explanatory
   [[file_1] ... ]   : variant file from Step 1, separated by spaces
```
This script will discard positions with `AN==0` and tell you about it. It will also silently discard positions whose average minor allele frequency is greater than 0.05 and missingness greater than 0.01.
