## Normalize RNA Expression
   * Raw RNA expression was measured with Illumina HumanHT-12 microarrays. The analysis was done according to the `beadarray`R package best practices. This is Illumina's own package designed specifically for microarray data like these. [Here](https://www.bioconductor.org/packages/devel/data/experiment/vignettes/BeadArrayUseCases/inst/doc/BeadArrayUseCases.pdf) is a brief tutorial to get started with the package; you will also find some of the said best practices in this guide. Please also take a look [here](https://bioconductor.org/packages/devel/bioc/manuals/beadarray/man/beadarray.pdf) if you would like to see the `beadarray` documentation in full
   * Compared to mutation data, normalization of RNA expression is more straightforward. I will start with a list of required metadata files and the formats of file names and contents. You can also take a look for yourself using the test data provided in the `BeadarrayUseCases` package (following the first 6 pages of the [guide](https://www.bioconductor.org/packages/devel/data/experiment/vignettes/BeadArrayUseCases/inst/doc/BeadArrayUseCases.pdf) will suffice), but hopefully by giving you an overview of this information I can save you the legwork
   * I strongly recommend that you download the data to your local machine instead of working on the cluster for this pipeline, as you will need to use RStudio to create plots and save them to PDF files, and it is much more efficient to view these plots on an interface than through the terminal. For this dataset, all 153 of the expression raw data files are around 30 megabytes in size, so downloading the data should not pose an issue. We typically use an SFTP client (_eg_. [Cyberduck](https://cyberduck.io/)) to drag-and-drop files
<br><br>

### Materials and Methods
**Required files**
   * **RNA expression by Illumina HumanHT-12 microarrays, _N_=153**
   * **Raw TXT files from EGA:** `/mnt/work1/users/bhklab/Data/PDXT_data_RNA_expression`; downloaded to local machine
   * **Scanner metrics**, available on [Figshare](https://figshare.com/articles/Bruna_et_al_A_biobank_of_breast_cancer_explants_with_preserved_intra-tumor_heterogeneity_to_screen_anticancer_compounds_Cell_2016/2069274) (under `SCRIPTS_ExpressionPipeline`)
   * **Sample sheet**, available on [Figshare](https://figshare.com/articles/Bruna_et_al_A_biobank_of_breast_cancer_explants_with_preserved_intra-tumor_heterogeneity_to_screen_anticancer_compounds_Cell_2016/2069274) (under `SCRIPTS_ExpressionPipeline`, `ExpressionFullSampleSheet.csv`)

**File formats**
   * **TXT files:** These are the raw expression data generated from the microarray experiments
     * The name of each text file begins with an underscore (`_`), followed by a `SentrixID`, another underscore(`_`), and lastly a `SentrixPosition`, where `SentrixID` is a 10-digit number assigned to a beadchip, and `SentrixPosition` is a single letter ranging from A to L denoting one of the 12 arrays found on the beadchip. So the full file name looks like `_SentrixID_SentrixPosition` (_eg_. `_3999305070_A` corresponds to array `A` of beadchip `3999305070`)
     * Each TXT file maps exactly to 1 sample   

**R packages used**
   * `library(dplyr)`
   * `library(beadarray)`
   * `library(limma)`
   * `library(illuminaHumanv4.db)`
     * The examples in the BeadArrayUseCases [guide] (https://www.bioconductor.org/packages/devel/data/experiment/vignettes/BeadArrayUseCases/inst/doc/BeadArrayUseCases.pdf) use Humanv2; however, the authors of this study used Humanv4. So we stick with the authors' conventions on this one
<br><br>
### Step-by-Step Pipeline
**1. Quality control**
   * We begin the pipeline with quality control by plotting the signal-to-noise P95/P05 ratio across all the array files using the scanner metrics provided by the authors. You can see the plots [here](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/SignaltoNoise.pdf)
   * As per `beadarray` best practices, samples with P95/P05 of less than 10 are not included in downstream analysis. The sample sheet the authors provide contains their filtering criteria, however, we like to stick to gold standards and run the QC ourselves
     * [Here](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/high_quality_arrays.csv) is the list of high-quality arrays that we will end up keeping. You can also see a [comparison](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/QC_compare.csv) between ours and the authors' pipeline regarding which arrays to analyze and which ones not to

&nbsp;&nbsp;&nbsp;&nbsp;[`QC.R`](https://github.com/bhklab/BreastPDTX/blob/master/source/normalize_RNA_expression/QC.R)
<br><br>

**2. Read raw counts**
   * Follows the standard commands in the `beadarray` package

    Status update (12/11/18):
    For some reason the package is not recognizing the directories where I store the raw expression data. At this stage I suspect it is because the files are organized differently compared to the best practice examples. I will write a code to reorganize them (coming soon) and see if the problem persists.