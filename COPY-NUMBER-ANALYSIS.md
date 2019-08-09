## Copy Number Analysis

### Overview
   * The authors performed copy number analysis (CNA) using shallow whole genome sequencing (sWGS) and ran it through the R package `QDNAseq`. However, we are sticking with the BHKLAB pipeline which normally runs CNA using varScan. The thing is, with the varScan pipeline, the sWGS files do not have enough depth for any copy number calls to be significant after segmentation. We tackled this by running varScan2 on the WES files used in somatic mutation analysis
   * Followed the CNA workflow of [varScan](http://varscan.sourceforge.net/copy-number-calling.html). Details below
<br><br>

### Materials and Methods
   * **Primary and metastatic tumor WES with matched normals, _N_=19**
   * **Raw BAM files from EGA:** `/mnt/work1/users/bhklab/Data/Breast_Cancer_PDTX`
   * **Reference genome:** `/mnt/work1/users/bhklab/Users/jenny/BREAST_CANCER_PDTX_REFERENCE_GENOME/BREAST_CANCER_PDTX.fa`
     * Concatenation of UCSC [hg19](http://hgdownload.cse.ucsc.edu/goldenPath/hg19/chromosomes/) and [mm10](http://hgdownload.cse.ucsc.edu/goldenPath/mm10/chromosomes/) reference genomes, as per [Callari _et al._ (2018)](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4414-y)
   * **Modified perl script for merging segments:** `/mnt/work1/users/bhklab/Users/jenny/CNA/src/mergeSegments_updated.pl`
   * **Chromosome arm sizes file:** `/mnt/work1/users/bhklab/Users/jenny/CNA/armsizes.txt`
   * Tools
     * Bash, v4.1.2(1)-release
     * SAMtools, v0.1.19
     * varScan, v2.4.0
     * R, v3.5.1
   * R packages used
     * `library(DNAcopy)`
<br><br>

### Step-by-Step Pipeline
**1. Create MPILEUP files from BAM files**
   * Required files are tumor BAM files with matched normals, of which we have both
   * Filter out zero-depth reads

&nbsp;&nbsp;&nbsp;&nbsp;[`mpileup.sh`](https://github.com/bhklab/BreastPDTX/blob/master/source/copy_number_analysis/mpileup.sh)

** 2. Preliminary calls with varScan copyCaller**

&nbsp;&nbsp;&nbsp;&nbsp;[`copyCaller.sh`](https://github.com/bhklab/BreastPDTX/blob/master/source/copy_number_analysis/copyCaller.sh)

**3. CBS segmentation**
  * Some changes from the code on the [varScan documentation](http://varscan.sourceforge.net/copy-number-calling.html). Mainly we need the _p_-value of the copy number calls by calling `seg.pvalue()`

&nbsp;&nbsp;&nbsp;&nbsp;[`segmentation.R`]

**4. Merge adjacent segments**
   * There is a perl script called `mergeSegments.pl` script from the [varScan scripts folder](https://sourceforge.net/projects/varscan/files/scripts/). However, for it to work on this dataset you have to delete a few variables from line 134. The modified script is called `mergeSegments_updated.pl`; the path is listed above
   * The chromosome armsizes file comes into use here

&nbsp;&nbsp;&nbsp;&nbsp;[`merge_segments.sh`]