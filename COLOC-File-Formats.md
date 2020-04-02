### GWAS Summary Statistics file
A GWAS Summary Statistics file from the [GWAS Catalog](https://www.ebi.ac.uk/gwas/) with the same genome build as the matrix eQTL file. If the GWAS file is not in the same build, it must be lifted over into the correct genome build. 

A sample of a GWAS Summary Statistics file:

```
chromosome      base_pair_location      other_allele    effect_allele   effect_allele_frequency n       beta   standard_error  p_value INFO-score      variant_id      ci_lower        ci_upper        odds_ratio
1       10539   C       A       0.005571024     29328   -2.210477       5.098206        0.664594        0.46    rs537182016     NA      NA      NA
1       10616   CCGCCGTTGCAAAGGCGCGCCG  C       0.9946522       29328   3.51153 4.731806        0.4580194       0.604   rs376342519     NA      NA      NA

```

For the COLOC pipeline, the GWAS SS file must be one of the harmonised files newly released by the GWAS Catalog. Otherwise the columns will not have the appropriate names. 

### Gene Expression Prediction Model Matrix eQTL data

```
PROBE_ID   individual1 individual2 individual3
gene1       expression  expression  expression
gene2       expression  expression  expression
gene3       expression  expression  expression
``` 

### .frq PLINK file
To generate this type of file, please refer to [here](http://zzz.bwh.harvard.edu/plink/summary.shtml).

This file has five columns: 
    * CHR       Chromosome

    * SNP       SNP identifier

    * A1        Allele 1 code (minor allele)

    * A2        Allele 2 code (major allele)

    * MAF       Minor allele frequency

    * NCHROBS   Non-missing allele count

### PrediXcan/S-PrediXcan Significant Genes File

```
GENE	gene_name	gene	zscore	effect_size	P	var_g	pred_perf_r2	pred_perf_pval	n_snps_used	n_snps_in_cov	n_snps_in_model	PROBE_ID	CHR	BP
ENSG00000119408	NEK6	ENSG00000119408.12	-4.492593547	-0.048466404	7.04E-06	0.140039815	0.195332991	6.43E-30	50	63	63	ENSG00000119408.12	9	127020249


```