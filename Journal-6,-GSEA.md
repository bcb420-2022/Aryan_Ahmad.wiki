## Procedure

1. Download GSEA application
2. Download relevant data
   * `MesenvsImmuno_RNASeq_ranks.rnk`
   * `Human_GOBP_AllPathways_no_GO_iea_March_01_2022_symbol.gmt`
3. Load Bader dataset and MesenvsImmuno Ranked List
4. Load Geneset size and permutation parameters
5. Run and open results
6. Open Mesenchymal subtype results `na_pos` in html and click on the top gene
7. Open Immunoreactive subtype results `na_neg` in html and click on the top gene

## Results

### 1. Explain the reasons for using each of the above parameters.

A max and min geneset is used to remove any outliers or significantly low or high amounts that could skew the data. Gene set permutation allows for a proper distribution and estimating significance 

### What is the top gene set returned for the Mesenchymal sub type? 

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

####      1. What is its pvalue, ES, NES and FDR associated with it.

P-Value: 0.0
ES: 0.86
NES: 2.55
FDR: 0.0

####      2. How many genes in its leading edge?

144

####      3. What is the top gene associated with this geneset.

The top gene set is FBN1.

### What is the top gene set returned for the Immunoreactive subtype?

HALLMARK_INTERFERON_ALPHA_RESPONSE

####      1. What is its pvalue, ES, NES and FDR associated with it.

P-Value: 0.0
ES: -0.86
NES: -2.91
FDR: 0.0

####      2. How many genes in its leading edge?

80 are in its leading edge

####      3. What is the top gene associated with this geneset.

PROCR is the top gene.