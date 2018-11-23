# BREAST CANCER PDTX

Bruna, A. _et al._ (2016). A biobank of breast cancer explants with preserved intra-tumor heterogeneity to screen anticancer compounds. _Cell._ **167**(1):260-274.
   * [Manuscript](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5037319/)
   * [Dataset](https://www.ebi.ac.uk/ega/studies/EGAS00001001913)

## 1. Objectives
   * Create, standardize, and automate a computational pipeline for breast cancer PDTX data ("BCaPE") (authors' scripts available on [Figshare](https://figshare.com/articles/Bruna_et_al_A_biobank_of_breast_cancer_explants_with_preserved_intra-tumor_heterogeneity_to_screen_anticancer_compounds_Cell_2016/2069274)) and store as PSet objects on [PharmacoGx](https://bioconductor.org/packages/release/bioc/html/PharmacoGx.html) once results are confirmed
   * The types of data available are:
     * SNV and indel by whole-exome sequencing (WES) `COMPLETE`
     * RNA expression by microarray `IN PROGRESS`
     * Copy number variation by shallow whole-genome sequencing (sWGS) `UPCOMING`
     * Methylation by reduced representation bisulfite sequencing (RRBS) `UPCOMING`
     * Drug response `UPCOMING`
   * Corroborate authors' findings that PDTX and PDTC represent their originating tumors by reproducing Figure 2B `IN PROGRESS`
   * Biomarker discovery with machine learning `UPCOMING`
<br><br>

## 2. Materials and Methods
### 1. SNV and Indel Discovery
   * **Primary and metastatic tumor WES with matched normals, _N_=19**
   * **Raw BAM files from EGA:** `/mnt/work1/users/bhklab/Data/Breast_Cancer_PDTX`
   * **Reference genome:** `/mnt/work1/users/bhklab/Users/jenny/BREAST_CANCER_PDTX_REFERENCE_GENOME/BREAST_CANCER_PDTX.fa`
     * Concatenation of UCSC [hg19](http://hgdownload.cse.ucsc.edu/goldenPath/hg19/chromosomes/) and [mm10](http://hgdownload.cse.ucsc.edu/goldenPath/mm10/chromosomes/) reference genomes, as per [Callari _et al._ (2018)](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4414-y)
   * **Intervals:** `/mnt/work1/users/bhklab/Users/jenny/INTERVALS/autox.bed`
     *  Subset of [Nextera Rapid Capture Exome Unique Intervals File](https://support.illumina.com/downloads/nextera_rapid_capture_exome_unique_intervals_file.html) containing autosomes and chromosome X
     * WES platform as stated in manuscript; target intervals as per [original pipeline](https://figshare.com/articles/Bruna_et_al_A_biobank_of_breast_cancer_explants_with_preserved_intra-tumor_heterogeneity_to_screen_anticancer_compounds_Cell_2016/2069274) (under `SCRIPTS_SNVsPipeline`, `annotateVariants.R`)

   * **Tools**
     * Bash, v4.1.2(1)-release
     * BEDTools, v2.23.0
     * Genome Analysis Toolkit, v3.6 and above
     * Oncotator, v1.5.3.0 and above
     * R, v3.2.2
     * Tabix, v0.2.6
     * [VCF_Parser](https://github.com/moonso/vcf_parser)
     * VCFTools, v0.1.12
     * **IMPORTANT:** If a tool version is not specified with "and above," it is suggested that you stick to the listed versions only, as the later ones have not yet been tested

### 2. Normalize RNA Expression

## 3. Sample Nomenclature and Organization
   * As with most PDTX studies, data were collected from breast cancer patients' tumor and adjacent normal tissue, from which PDTXs and subsequently PDTCs were derived. This forms the rationale behind the naming of individual sample IDs

   * Each sample ID contains 2 fields: a `PATIENT` field and a `TYPE` field; the two fields are separated by a dash (`-`), so a sample ID looks like `PATIENT-TYPE`

   * As quoted from the manuscript, the general structure of `TYPE` follows the format `A0C0`, where

     * A: Type of sample (N = normal; T = tumor; X = xenograft)

     * 0: If the sample is a xenograft, number of passage (starting with zero)

     * C: Presence of C indicates PDTC

     * 0: Number of days of culture

     * Any R, R1 in the name indicates a replicate; however, from sample nomenclature alone there is no way to differentiate between biological and technical replicates; this information is available in the sample sheet used for expression data, available on [Figshare](https://figshare.com/articles/Bruna_et_al_A_biobank_of_breast_cancer_explants_with_preserved_intra-tumor_heterogeneity_to_screen_anticancer_compounds_Cell_2016/2069274) (inside `SCRIPTS_ExpressionPipeline`) as well as [here](https://github.com/bhklab/BreastPDTX/blob/master/2_Normalize_RNA_Expression/ExpressionFullSampleSheet.csv)

   * For example, `STG139M-X5R1C7` means `patient STG139M, passage 7 of cells derived from the 5th passage of the PDTX (and presumably 1st replicate - waiting on authors' confirmation)`

   * See the summary [here](https://github.com/bhklab/BreastPDTX/blob/master/PDTX_structure.xlsx). You will find information on each sample's model, type, and PDTX/PDTC passage. You can also generate this file yourself by running [`PDTX_structure.R`](https://github.com/bhklab/BreastPDTX/blob/master/PDTX_structure.R)
<br><br>

## 4. Computational Pipelines
   * There are 5 pipelines in total, each of which takes care of one of the aforementioned data types:
     * [SNV and Indel Discovery](https://github.com/bhklab/BreastPDTX/wiki/SNV-AND-INDEL-DISCOVERY)
     * [Normalize RNA Expression](https://github.com/bhklab/BreastPDTX/wiki/NORMALIZE-RNA-EXPRESSION)
     * Copy Number Analysis `COMING SOON`
     * RRBS Methylation `COMING SOON`
     * Drug Screening `COMING SOON`
   * It does not matter which pipeline is run first as they are all independent of one another, but it is recommended that you read through each section in its entirety before implementing the pipeline

### 1. SNV and Indel Discovery

   * [**OVERALL WORKFLOW**](https://drive.google.com/file/d/1hby8VSfkaM44ielOZ63gv13aFkidw0Gh/view?usp=sharing)

   * First, create the [required directories and files](https://docs.google.com/document/d/10bqm2DxDDBjVQTBH6X9WLTzd67f-kVW5xb9jNoQK0nI/edit?usp=sharing). The pipeline steps are to be run in series afterwards

   * Please refer to this [spreadsheet](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/file_stats.xlsx) summarizing the total number of files after each step to verify that the correct files are processed

**1. Evaluate sequencing coverage depth**

&nbsp;&nbsp;&nbsp;&nbsp;[`coverage.sh`](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/coverage.sh)

&nbsp;&nbsp;&nbsp;&nbsp;[Coverage statistics](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/coverage_summary.xlsx) for the selected BAM files, marked up as filtering criteria for Step 7 later:

   * If the depth of a sample is less than 20X, it is highlighted in red. For these samples, a manual check was performed to see whether they have replicates that are larger than 20X and they are documented as such
   * Samples whose depth is greater than 20X are highlighted in green
   * Additionally, for models whose normal sample has a below 20X depth and without replicates (_ie_. `STG143` and `VHIO093`), they are treated as tumor-only models and are not included in SNV analysis, even if the tumor and PDTX samples pass the depth filter



**2. Index BAM files**

&nbsp;&nbsp;&nbsp;&nbsp;**Read this first:**
   * This only needs to be run once. I have already completed this step, so for subsequent runs of the pipeline this will not need to be implemented


&nbsp;&nbsp;&nbsp;&nbsp;[`index.sh`](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/index.sh)



**3. Call variants**



&nbsp;&nbsp;&nbsp;&nbsp;[`variant_calling.sh`](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/variant_calling.sh)

&nbsp;&nbsp;&nbsp;&nbsp;**Notes:**

   * Some models have only 1 normal sample while others (`STG139` and `STG335`) have multiple/replicated normal samples. For now these are put in separate directories to facilitate processing of somatic mutations


**4. Subset somatic variants**


   
&nbsp;&nbsp;&nbsp;&nbsp;[`subset_somatic_variants.sh`](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/subset_somatic_variants.sh)


**5. Filter and select high-quality reads**


    
&nbsp;&nbsp;&nbsp;&nbsp;[`quality_filter_select.sh`](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/quality_filter_select.sh)


**6. Annotate variants (model-wide)**


&nbsp;&nbsp;&nbsp;&nbsp;**Read this first:**
   * Make sure you have installed [VCF_Parser](https://github.com/moonso/vcf_parser) before running this step


&nbsp;&nbsp;&nbsp;&nbsp;[`merge.sh`](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/merge.sh)

&nbsp;&nbsp;&nbsp;&nbsp;[`annotate.sh`](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/annotate.sh)

&nbsp;&nbsp;&nbsp;&nbsp;**Notes:**

  * When samples are merged across the same model, some variants appear multi-allelic (_ie_. different alternative alleles called in different samples at the same locus, despite the same model). Oncotator cannot parse these variants and they were split into "biallelic" variants at the same position, although there are [problems](https://gatkforums.broadinstitute.org/gatk/discussion/3148/how-to-deal-with-multiallelic-sites-in-the-vcf) associated with this
   * There is a new tool called Funcotator (documentation [here](https://software.broadinstitute.org/gatk/documentation/tooldocs/4.0.8.1/org_broadinstitute_hellbender_tools_funcotator_Funcotator.php)) that handles multi-allelic variants. This is a beta tool but we are in the process of testing it out and updating the shell script accordingly




**7. Select high-coverage samples**

   * Manually filter out samples whose depth is less than 20X, according to the coverage statistics
     * Store the high-coverage SNV and indels VCFs (compressed) in separate SNP and INDEL directories, respectively
       * SNP directory: `/mnt/work1/users/bhklab/Users/jenny/somatic_mutations/SNP`
       * INDEL directory: `/mnt/work1/users/bhklab/Users/jenny/somatic_mutations/INDEL`
     * Store the low-coverage samples in the DISCARD directory
       * DISCARD directory: `/mnt/work1/users/bhklab/Users/jenny/somatic_mutations/DISCARD`

**!!!IMPORTANT!!!**

   * If you have not already done so, please check this [spreadsheet](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/file_stats.xlsx) to confirm the correct number of files in each directory
   * [**SUMMARY STATISTICS: NUMBER OF VARIANTS**](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/summary_stats.xlsx)

**8. Compare results between pipelines**

&nbsp;&nbsp;&nbsp;&nbsp;[`intersect_variant.sh`](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/intersect_variants.sh)

&nbsp;&nbsp;&nbsp;&nbsp;[`intersect_variant.R`](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/intersect_variants.R)

&nbsp;&nbsp;&nbsp;&nbsp;[Results](https://github.com/bhklab/BreastPDTX/blob/master/1_SNV_and_Indel_Discovery/compare_between_pipelines.xlsx)

&nbsp;&nbsp;&nbsp;&nbsp;**Notes:**
  
   * The shell script subsets the intersection using my pipeline, while the R script subsets it using the authors' pipeline
   
    Status update:
    We are in the process of identifying the causes of major discrepancies found between the pipelines for indels

**9. Save as PSet object** `COMING SOON`

&nbsp;&nbsp;&nbsp;&nbsp;`code.R`

&nbsp;&nbsp;&nbsp;&nbsp;**Notes:**
   * Contents (compressed VCF files of individual samples) of SNP and INDEL directories readily stored as PSet objects on PharmacoGx
<br><br>

### 2. Normalize RNA Expression
   * Raw RNA expression was measured with Illumina HumanHT-12 microarrays. The analysis was done according to the `beadarray`R package best practices. This is Illumina's own package designed specifically for microarray data like these. [Here](https://www.bioconductor.org/packages/devel/data/experiment/vignettes/BeadArrayUseCases/inst/doc/BeadArrayUseCases.pdf) is a brief tutorial to get started with the package; you will also find some of the said best practices in this guide. Please also take a look [here](https://bioconductor.org/packages/devel/bioc/manuals/beadarray/man/beadarray.pdf) if you would like to see the `beadarray` documentation in full
   * Compared to mutation data, normalization of RNA expression is more straightforward. I will start with a list of required metadata files and the formats of file names and contents. You can also take a look for yourself using the test data provided in the `beadarrayUseCases` package (following the first 6 pages of the [guide](https://www.bioconductor.org/packages/devel/data/experiment/vignettes/BeadArrayUseCases/inst/doc/BeadArrayUseCases.pdf) will suffice), but hopefully by giving you an overview of this information I can save you the legwork
   * I strongly recommend that you download the data to your local machine instead of working on the cluster for the expression pipeline, as you will need to use RStudio to create plots and save them to PDF files, and it is much more efficient to view these plots on an interface than through the terminal. For this dataset, all 153 of the expression raw data files are around 30 megabytes in size, so downloading the data should not pose an issue. We typically use an SFTP client (_eg_. Cyberduck) to drag-and-drop files
<br><br>

**1. Required files and their formats**


**2. R packages used**

**3. Quality control**
   * We begin the pipeline with quality control by calculating and plotting the signal-to-noise P95/P05 ratio across all the array files using the scanner metrics provided by the authors. You can see the plots here and the summary data frame here
   * As per `beadarray` best practices, samples with P95/P05 of less than 10 are not included in downstream analysis. The sample sheet the authors provide contains their filtering criteria, however, we like to stick to gold standards and run the QC ourselves. Here is a comparison between ours and the authors' pipeline regarding which arrays to analyze and which ones not to