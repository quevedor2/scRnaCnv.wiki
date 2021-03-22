# Overview
HoneyBADGER is a 3-state HMM that operates on both the allele-based (variant) space and expression space (Similar to inferCNV)

# Algorithm
## Expression-based HMM
* **Transition Matrix**: three hidden states for deletion, neutral and amplification
  * ![](https://user-images.githubusercontent.com/28355400/111994276-fa878600-8aed-11eb-814c-fb18c69dffa8.png)
  * t=1x10^-5 by default
* **Emission probabilities**: Continuous and defined by normal distribution 
  * mean and variance estimated from normalized expression data

## Allele-based HMM
* **Transition matrix**: two hidden states for LOH and neutral
  * ![](https://user-images.githubusercontent.com/28355400/111994310-0410ee00-8aee-11eb-9d3a-c37b37b8307a.png)
  * t=1x10^-5 by default
* **Emission probabilities**: Defined by the binomial distribution 
  * Size parameter given by the pooled coverage at the SNP position
  * P=0.1 for lesser allele for deletion/LOH
  * P=0.45 for lesser allele in neutral
* Transition probabilities based on the size of the regions expected to be able to detect


For a candidate region, 

![](https://user-images.githubusercontent.com/28355400/111994329-0a9f6580-8aee-11eb-8d10-80695b653dc0.png)

let :
  S^k=1 if cell k has a CNV 
  S^k =0 if cell k is copy number neutral. 
  dd^k=1 for a copy-number gain 
  dd^k=0 for a copy-number loss
  S^k and dd^k together capture the copy-number status for cell k
  gexp^k is the observed average normalized gene expression for genes within the region

### Expression-based Approach
* If a copy loss, there is an expected expression magnitude change by −𝜃0 on average and +𝜃0 for a copy-number gain relative to a normal reference.
* Genes used for modeling are restricted to only highly expressed genes in both test and normal expression references to ensure that these deviations in expression are reflective on average of underlying copy number changes rather than to differences in drop-out rates
* Estimate posterior distribution of  [S^k, dd^k | gexp^k]
