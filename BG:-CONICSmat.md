# Overview

# Algorithm
CONICSmat uses a genes-by-cells expression table to estimate CNVs using log2(CPM/10+1)
* Pre-defined CNV regions (CNVCR)
  * If no pre-defined regions, CONICSmat uses autosomal chr-arms
* Computes xij, the average log2(CPM/10+1) for the ith CNVCR and jth cell
* Mean-center these values: 
  * xij-uj where uj is the average log2(CPM/10+1) over all genes in the jth cell
* Z-score standardize the data mean-centered values
* EM to fit a 2-component Gaussian mixture models to the z-scores
  * Mixtools R package
* 1-component Gaussian is also fit for each CNVCR
* Chi-square likelihood-ratio test to compare the 2-component and 1-component models
  * Assigns a p-value for each test
  * FDR adjusted p-value
* CNVCRs can favor the 2-component model over the 1-component at FDR <0.05 as putative CNVs
* CNV i in cell j is assigned a status based upon which of the k=2 fitted modes has greater posterior probability
* ![](https://user-images.githubusercontent.com/28355400/111994199-dfb51180-8aed-11eb-8700-69cf3f3bec00.png)
