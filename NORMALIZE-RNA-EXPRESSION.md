## Normalize RNA Expression
   * Raw RNA expression was measured with Illumina HumanHT-12 microarrays. The analysis was done according to the `beadarray`R package best practices. This is Illumina's own package designed specifically for microarray data like these. [Here](https://www.bioconductor.org/packages/devel/data/experiment/vignettes/BeadArrayUseCases/inst/doc/BeadArrayUseCases.pdf) is a brief tutorial to get started with the package; you will also find some of the said best practices in this guide. Please also take a look [here](https://bioconductor.org/packages/devel/bioc/manuals/beadarray/man/beadarray.pdf) if you would like to see the `beadarray` documentation in full
   * Compared to mutation data, normalization of RNA expression is more straightforward. I will start with a list of required metadata files and the formats of file names and contents. You can also take a look for yourself using the test data provided in the `BeadarrayUseCases` package (the first 6 pages of the [guide](https://www.bioconductor.org/packages/devel/data/experiment/vignettes/BeadArrayUseCases/inst/doc/BeadArrayUseCases.pdf) will suffice), but hopefully by giving you an overview of this information I can save you the legwork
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
     * The examples in the BeadArrayUseCases [guide](https://www.bioconductor.org/packages/devel/data/experiment/vignettes/BeadArrayUseCases/inst/doc/BeadArrayUseCases.pdf) use Humanv2; however, the authors of this study used Humanv4. So we stick with the authors' conventions on this one
<br><br>
### Step-by-Step Pipeline
**1. Quality control**
   * We begin the pipeline with quality control by plotting the signal-to-noise P95/P05 ratio across all the array files using the scanner metrics provided by the authors. You can see the plots [here](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/SignaltoNoise.pdf)
   * As per `beadarray` best practices, samples with P95/P05 of less than 10 are not included in downstream analysis. The sample sheet the authors provide contains their filtering criteria, however, we like to stick to gold standards and run the QC ourselves
     * [Here](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/high_quality_arrays.csv) is the list of high-quality arrays that we will end up keeping. You can also see a [comparison](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/QC_compare.csv) between ours and the authors' pipeline regarding which arrays to analyze and which ones not to

&nbsp;&nbsp;&nbsp;&nbsp;[`arrays_to_include.R`](https://github.com/bhklab/BreastPDTX/blob/master/source/normalize_RNA_expression/arrays_to_include.R)

**2. Read raw counts and QC**
   * Make sure you have downloaded everything from the Required Files section
   * When we first grab the expression TXT files from the remote server, all of these raw data files would just go to one directory. However, for the `beadarray` functions to work, we must organize the directory into sub-directories. The basic format is that each beadchip will have its own sub-directory, and inside each of these sub-directories there is one scanner metrics file corresponding to the same beadchip. Which is to say, suppose we download all the raw files to our local machine and put it in a directory called `\expression`, we will need to sort `\expression\_3999305070_A.txt` through `expression\_3999305070_L.txt`, along with `\ScannerMetrics\3999305070\metrics.txt` would all be in a directory named `\expression\3999305070`. On top of this, we will also need the `ExpressionFullSampleSheet.csv`, which by convention is renamed to `\expression\sampleSheet.csv`. These organization steps can be done in a single shell script

&nbsp;&nbsp;&nbsp;&nbsp;[`exp.sh`](https://github.com/bhklab/BreastPDTX/blob/master/source/normalize_RNA_expression/exp.sh)
   * Following the standard commands in the `beadarray` package, use the `readIllumina` function to read the raw expression files into R
   * It is customary to generate a plot of [control probes](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/control_probes.pdf), as well as to remove spatial artifacts using the `beadarray` function `BASH()` (literature [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2639304/); not to be confused with a bash shell script). This is the most time-consuming step and takes about a whole day for this dataset. The results for both the before and after BASH call are found on Google Drive
 
&nbsp;&nbsp;&nbsp;&nbsp;[`QC.R`](https://github.com/bhklab/BreastPDTX/blob/master/source/normalize_RNA_expression/QC.R)

**3. Summarize intensity values and calculate detection levels**
   * Take the values after the BASH call and log2 transform the raw intensities so that the new dataset ranges from 0 to 16. This is done using the `summarize()` function which automatically does the transformation. The log2 transformed intensities will be used to normalize RNA expression. [Here](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/log2_intensity.pdf) is a boxplot of the log2 intensities of all the arrays. Note that most arrays should have a median log2 intensity of 5 or 6. If they fall below 4 you may have log2 transformed twice
   * Also get _p_-values on how many of the beads were actually [detected](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/detection_pval.Rda)
   * Results

&nbsp;&nbsp;&nbsp;&nbsp;[`summarize.R`](https://github.com/bhklab/BreastPDTX/blob/master/source/normalize_RNA_expression/summarize.R)

**4. Preprocess and visualize batch effects**
   * Use the `propexpr()` function
   * [Here](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/expressed_probes.pdf) is a plot of the proportion of probes expressed above the level of negative controls
   * [Here](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/MDS_batch.pdf) is the MDS plot visualizing batch effects

&nbsp;&nbsp;&nbsp;&nbsp;[`preprocess.R`](https://github.com/bhklab/BreastPDTX/blob/master/source/normalize_RNA_expression/preprocess.R)

**5. Normalize**
   * Take the log2 transformed intensities from step 2 and apply quantile normalization using the `normaliseIllumina(..., method="quantile")` function (maybe you could also try a Z instead of an S?). What you get is an `ExpressionSetIllumina` object, which has the structure of an `ExpressionSet`
   * From here, annotate with gene symbols using `illuminaHumanv4()` and filter out the poor-quality reads
   * [Results](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/after_normalization.Rda)

&nbsp;&nbsp;&nbsp;&nbsp;[`normalize.R`](https://github.com/bhklab/BreastPDTX/blob/master/source/normalize_RNA_expression/normalize.R)

**6. Create an `ExpressionSet` object**
  * Technically the result from step 5 is an `ExpressionSet` object, but the column names of the expression matrix show up as array names instead of sample names, while the row names are Illumina probe IDs where we want gene names. Thankfully, the sample names and gene names are available in the `pData` and `fData` of the output of the last step, respectively. The `pData` includes both an `ID` and a `SAMPLE_NAME`. What we want is the `ID` column if we want to compare against the paper. There are some overlaps between these columns; however, I've only come across the IDs and not the “sample names” in their literature… I suspect the `SAMPLE_NAME` was used in their previous publications that have since become their IDs
   * Unfortunately, there are no methods that act directly on the `ExpressionSetIllumina` to modify this object. Best to extract the necessary information and create an `ExpressionSet` from scratch ([guide](https://www.bioconductor.org/packages/release/bioc/vignettes/Biobase/inst/doc/ExpressionSetIntroduction.pdf))
   * [Results](https://github.com/bhklab/BreastPDTX/blob/master/data/results/normalize_RNA_expression/final_eset.Rda)

&nbsp;&nbsp;&nbsp;&nbsp;`create_eset.R`