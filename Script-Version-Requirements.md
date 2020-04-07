In order for you to run the pipeline in its original script version, the following programs have to be in the path:

* [liftOver](https://genome.sph.umich.edu/wiki/LiftOver)
* [MONSTER](https://www.stat.uchicago.edu/~mcpeek/software/MONSTER/)
* [bgzip/tabix](http://www.htslib.org/doc/tabix.html)
* [bedtools](http://bedtools.readthedocs.io/en/latest/)

The following items should be available:

* [bigWigTools](https://genome.ucsc.edu/goldenpath/help/bigWig.html)
* [Linsight genome-wide scores](http://compgen.cshl.edu/~yihuang/LINSIGHT/)
* [CADD genome-wide scores](http://cadd.gs.washington.edu/)
* [Eigen scores computed genome-wide](http://www.columbia.edu/~ii2135/eigen.html) (The downloaded Eigen scores have to be processed... see details below)
* linked features file (preparation of the file is detailed below.)

The filtering of variants partially based on the annotation found in the vcf files. The following INFO fields have to be present:

* **consequence** - the most severe [consequence](http://www.ensembl.org/info/genome/variation/predicted_data.html) assigned to the variant based on Ensembl [VEP](http://www.ensembl.org/info/docs/tools/vep/index.html)
* **lof** - [loftee](https://github.com/konradjk/loftee) loss-of-function annotation (HC and LC for the high confidence and low confidence variants respectively)
* **AN**, **AC** and **AF** for filtering for allele frequency and missingness.
