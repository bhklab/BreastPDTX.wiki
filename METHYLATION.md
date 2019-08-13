## Methylation

### Overview

   * Methylation profiling was performed by reduced representation bisulfite sequencing (RRBS)
   * Using Bismark (v0.16.3) ([guide](https://www.bioinformatics.babraham.ac.uk/projects/bismark/Bismark_User_Guide.pdf)), methylation was called for CpG, CHG or CHH sites (where H can be either A, T or C)
   * Results were generated for original top (OT), original bottom (OB), complementary top (CTOT), and complementary bottom (CTOB)

### Materials and Methods
   * **Raw RRBS BAM files:** _N_=68
   * **Tools**
     * Bismark, v0.16.3
     * Samtools, v0.1.19

### Step-by-Step Pipeline
1. **Extract methylated sites**
   * The BAM files have already undergone alignment and deduplication steps, so they can be directly processed by Bismark's methylation extractor
   * Results are stored in `/mnt/work1/users/bhklab/Users/jenny/methylation/extractor`


&nbsp;&nbsp;&nbsp;&nbsp;[`methylation_extractor.sh`](https://github.com/bhklab/BreastPDTX/blob/master/source/methylation/methylation_extractor.sh)