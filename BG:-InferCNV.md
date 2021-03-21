# Overview
InferCNV is the Broad Institutes implementation of CNV inference from scRNAseq. It is widely used and has excellent documentation on their github repo:

## Link
* Package: [inferCNV Wiki](https://github.com/broadinstitute/infercnv/wiki/Bayesian-Network-Latent-Mixture-Model)
* [Anoop P. Patel, Itay Tirosh, et al. Single-cell RNA-seq highlights intratumoral heterogeneity in primary glioblastoma. Science. 2014 Jun 20: 1396-1401](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4123637/)
* [Tirosh I et al. Dissecting the multicellular ecosystem of metastatic melanoma by single-cell RNA-seq. Science. 2016 Apr 8;352(6282):189-96](http://www.ncbi.nlm.nih.gov/pubmed/27124452)
* [Tirosh I et al. Single-cell RNA-seq supports a developmental hierarchy in human oligodendroglioma. Nature. 2016 Nov 10;539(7628):309-313. PubMed PMID: 27806376; PubMed Central PMCID: PMC5465819.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5465819/)
* [Venteicher AS, Tirosh I, et al. Decoupling genetics, lineages, and microenvironment in IDH-mutant gliomas by single-cell RNA-seq. Science. 2017 Mar 31;355(6332).PubMed PMID: 28360267; PubMed Central PMCID: PMC5519096.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5519096/)
* [Puram SV, Tirosh I, et al. Single-Cell Transcriptomic Analysis of Primary and Metastatic Tumor Ecosystems in Head and Neck Cancer. Cell. 2017 Dec 14;171(7):1611-1624.e24. PubMed PMID: 29198524; PubMed Central PMCID: PMC5878932.](https://www.ncbi.nlm.nih.gov/pubmed/29198524)

# Algorithm
Steps of the algorithm to setup inferCNV object:
1. Filter genes found in fewer than `min_cells_per_gene` from count matrix
2. Normalize sequencing depth
3. Scaled to sum to the median total read count across all cells
> * Log transformation
4. Mean-centering of gene expression (in log space)
5. Winsorization: Any `abs(log(x+1)) > max_centered_threshole (default=3)` is capped
6. Chromosome-level smoothing:
7. Takes a weighted running average of a 101 gene sliding window (pyramidal weighting scheme)
8. Median-centering cells:
> * Centers each cells median expression to 0; assume that most genes are not CNV
9. Subtract mean of normal from the mean of the tumor cells
10. Revert the log transformation

***

HMM-based CNV predictions
* i3-HMM: Similar to HoneyBADGER:
  * three-states for DEL, NEUT, and AMP
* i6-HMM: A six-state CNV
  * 0x:	Complete loss
  * 0.5x:	Loss of one copy
  * 1x:	Neutral
  * 1.5x:	One copy gain
  * 2x:	Two copy gain
  * 3x:	Gain of >2x copies
