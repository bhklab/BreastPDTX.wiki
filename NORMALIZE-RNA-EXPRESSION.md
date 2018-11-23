### Normalize RNA Expression
   * Raw RNA expression was measured with Illumina HumanHT-12 microarrays. The analysis was done according to the `beadarray`R package best practices. This is Illumina's own package designed specifically for microarray data like these. [Here](https://www.bioconductor.org/packages/devel/data/experiment/vignettes/BeadArrayUseCases/inst/doc/BeadArrayUseCases.pdf) is a brief tutorial to get started with the package; you will also find some of the said best practices in this guide. Please also take a look [here](https://bioconductor.org/packages/devel/bioc/manuals/beadarray/man/beadarray.pdf) if you would like to see the `beadarray` documentation in full
   * Compared to mutation data, normalization of RNA expression is more straightforward. I will start with a list of required metadata files and the formats of file names and contents. You can also take a look for yourself using the test data provided in the `BeadarrayUseCases` package (following the first 6 pages of the [guide](https://www.bioconductor.org/packages/devel/data/experiment/vignettes/BeadArrayUseCases/inst/doc/BeadArrayUseCases.pdf) will suffice), but hopefully by giving you an overview of this information I can save you the legwork
   * I strongly recommend that you download the data to your local machine instead of working on the cluster for this pipeline, as you will need to use RStudio to create plots and save them to PDF files, and it is much more efficient to view these plots on an interface than through the terminal. For this dataset, all 153 of the expression raw data files are around 30 megabytes in size, so downloading the data should not pose an issue. We typically use an SFTP client (_eg_. [Cyberduck](https://cyberduck.io/)) to drag-and-drop files
<br><br>

### Materials and Methods
**1. Required files and their formats**


**2. R packages used**
<br><br>
### Step-by-Step Pipeline
**1. Quality control**
   * We begin the pipeline with quality control by plotting the signal-to-noise P95/P05 ratio across all the array files using the scanner metrics provided by the authors. You can see the plots [here](https://github.com/bhklab/BreastPDTX/blob/master/2_Normalize_RNA_Expression/SignaltoNoise.pdf)
   * As per `beadarray` best practices, samples with P95/P05 of less than 10 are not included in downstream analysis. The sample sheet the authors provide contains their filtering criteria, however, we like to stick to gold standards and run the QC ourselves
     * [Here](https://github.com/bhklab/BreastPDTX/blob/master/2_Normalize_RNA_Expression/high_quality_arrays.csv) is the list of high-quality arrays that we will end up keeping. You can also see a [comparison](https://github.com/bhklab/BreastPDTX/blob/master/2_Normalize_RNA_Expression/QC_compare.csv) between ours and the authors' pipeline regarding which arrays to analyze and which ones not to

&nbsp;&nbsp;&nbsp;&nbsp;[`normalize_expression_QC.R`](https://github.com/bhklab/BreastPDTX/blob/master/2_Normalize_RNA_Expression/normalize_expression_QC.R)