# Overview
CONICSmat is a bayesian approach with hierarchical clustering. Segmentation and CNV inference comes from KS-test between adjacent predefined segments rather than an HMM or CBS for discovering new breakpoints

# Algorithm
Combines a Bayesian approach with hierarchical clustering
* Counts matrix:
  * Freeman-Tukey transformation to stabilize variance
  * Polynomial dynamic linear modeling (DLM) to smooth the outliers 
* Detect a subset of diploid cells with high confidence
  * Pool single cells using several small hierarchical clusters
  * Estimate variance of each cluster using a Gaussian mixture model (GMM)
  * Cluster with minimal variance == ‘confident diploid cells’
* Detection of chromosomal breakpoints
  * Poisson-gamma model and Markov chain Monte Carlo (MCMC) iteration to generate posterior means per gene window
  * Use KS-test to join adjacent windows that do not have significant differences in their mean
  * Split thousands of single-cells into clusters
    * Find consensus chromosome breakpoints and merge them together to form a union of genomic breakpoints
  * Final CN value is the posterior average of all genes spanning the adjacent chromosome breakpoints in each cell
  * Window-size of genomic bins is 5Mb (~20kb neighbouring gene distance * 25 genes per window)
* Hierarchical clustering of single-cell CN data to identify largest distance between aneuploid and diploid cells
* [PICTURE]
