# BREAST CANCER PDTX

Bruna, A. _et al._ (2016). A biobank of breast cancer explants with preserved intra-tumor heterogeneity to screen anticancer compounds. _Cell._ **167**(1):260-274.
   * [Manuscript](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5037319/)
   * [Dataset](https://www.ebi.ac.uk/ega/studies/EGAS00001001913)

## 1. Objectives
   * Create, standardize, and automate a computational pipeline for breast cancer PDTX data ("BCaPE"; authors' scripts available on [Figshare](https://figshare.com/articles/Bruna_et_al_A_biobank_of_breast_cancer_explants_with_preserved_intra-tumor_heterogeneity_to_screen_anticancer_compounds_Cell_2016/2069274)) and store as PSet objects on [PharmacoGx](https://bioconductor.org/packages/release/bioc/html/PharmacoGx.html) once results are confirmed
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
   * For a full list of materials and methods, please take a look at the individual pipelines. You can locate them on the sidebar to the right of this page
<br><br>

Important to note, some files are csv export of supplementary data from the manuscript, for example raw_drug.csv comes from https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5037319/bin/mmc4.xlsx

<br><br>

## 3. Sample Nomenclature and Organization
   * As with most PDTX studies, data were collected from breast cancer patients' tumor and adjacent normal tissue, from which PDTXs and subsequently PDTCs were derived. This forms the rationale behind the naming of individual sample IDs

   * Each sample ID contains 2 fields: a `PATIENT` field and a `TYPE` field; the two fields are separated by a dash (`-`), so a sample ID looks like `PATIENT-TYPE`

   * As quoted from the manuscript, the general structure of `TYPE` follows the format `A0C0`, where

     * A: Type of sample (N = normal; T = tumor; X = xenograft)

     * 0: If the sample is a xenograft, number of passage (starting with zero)

     * C: Presence of C indicates PDTC

     * 0: Number of days of culture

     * Any R, R1 in the name indicates a replicate; however, from sample nomenclature alone there is no way to differentiate between biological and technical replicates; this information is available in the sample sheet used for expression data, available on [Figshare](https://figshare.com/articles/Bruna_et_al_A_biobank_of_breast_cancer_explants_with_preserved_intra-tumor_heterogeneity_to_screen_anticancer_compounds_Cell_2016/2069274) (inside `SCRIPTS_ExpressionPipeline`) as well as [here](https://github.com/bhklab/BreastPDTX/blob/master/data/ExpressionFullSampleSheet.csv)

   * For example, `STG139M-X5R1C7` means `patient STG139M, passage 7 of cells derived from the 5th passage of the PDTX (and presumably 1st replicate - waiting on authors' confirmation)`

   * See the summary [here](https://github.com/bhklab/BreastPDTX/blob/master/data/results/PDTX_structure.xlsx). You will find information on each sample's model, type, and PDTX/PDTC passage. You can also generate this file yourself by running [`PDTX_structure.R`](https://github.com/bhklab/BreastPDTX/blob/master/source/PDTX_structure.R)
<br><br>

## 4. Computational Pipelines
   * There are 5 pipelines in total, each of which takes care of one of the aforementioned data types:
     * [SNV and Indel Discovery](https://github.com/bhklab/BreastPDTX/wiki/SNV-AND-INDEL-DISCOVERY)
     * [Normalize RNA Expression](https://github.com/bhklab/BreastPDTX/wiki/NORMALIZE-RNA-EXPRESSION)
     * [Copy Number Analysis](https://github.com/bhklab/BreastPDTX/wiki/COPY-NUMBER-ANALYSIS)
     * [Methylation](https://github.com/bhklab/BreastPDTX/wiki/METHYLATION)
     * [Drug Sensitivity](https://github.com/bhklab/BreastPDTX/wiki/DRUG-SENSITIVITY)
   * It does not matter which pipeline you run first as they are all independent of one another, but it is recommended that you read through each section in its entirety before implementing the pipeline