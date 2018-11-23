### SNV and Indel Discovery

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