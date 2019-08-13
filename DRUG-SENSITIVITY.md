## Drug Sensitivity

### Overview
   * Drug sensitivity data is curated into a `PharmacoSet` object using the R package `PharmacoGx`. [Here](https://www.bioconductor.org/packages/release/bioc/vignettes/PharmacoGx/inst/doc/CreatingPharmacoSet.pdf) is a guide that walks through how this is done. The section relevant to this part of the study is on page 5: `2.6 sensitivity`

### Materials and Methods
   * **Raw drug sensitivity values with individual intensity points:** [here](https://github.com/bhklab/BreastPDTX/blob/master/data/RawDataDrugsSingleAgents.csv)
   * **R packages used**
     * `library(PharmacoGx)`

### Step-by-Step Pipeline
   * This is more of a results summary than a pipeline, because the [guide](https://www.bioconductor.org/packages/release/bioc/vignettes/PharmacoGx/inst/doc/CreatingPharmacoSet.pdf) to create a PSet object is quite straightforward. I just followed this to a T

   * [Results](https://github.com/bhklab/BreastPDTX/tree/master/data/results/sensitivity)
   * [**FINAL PSET!!!**](https://github.com/bhklab/BreastPDTX/blob/master/data/results/sensitivity/BreastPDTX_PSet)
   * [Source code](https://github.com/bhklab/BreastPDTX/tree/master/source/sensitivity)