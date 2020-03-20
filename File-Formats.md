### Gene Expression Prediction Model Matrix eQTL data

```
PROBE_ID   individual1 individual2 individual3
gene1       expression  expression  expression
gene2       expression  expression  expression
gene3       expression  expression  expression
``` 

### LD annotation file
A file containing the chromosome number, start location, and stop location for each gene. The chromosome column should include the string 'chr' before each chromosome number. 

```
chr  start stop
chr1  100   120
chr1  120   140
```

### Gene annotation file
A file containing chromosome number, gene_id, gene_name, start location, end location, and gene type, 

```
chr     gene_id                 gene_name   start   end     gene_type
1       ENSG00000223972.4       DDX11L1     11869   14412   pseudogene
1       ENSG00000227232.4       WASH7P      14363   29806   pseudogene
1       ENSG00000243485.2       MIR1302-11  29554   31109   lincRNA
1       ENSG00000237613.2       FAM138A     34554   36081   lincRNA
```

### GWAS Summary Statistics file
A GWAS Summary Statistics file from the [GWAS Catalog](https://www.ebi.ac.uk/gwas/) with the same genome build as the matrix eQTL file. If the GWAS file is not in the same build, it must be lifted over into the correct genome build. 

A sample of a GWAS Summary Statistics file:

```
chromosome      base_pair_location      other_allele    effect_allele   effect_allele_frequency n       beta   standard_error  p_value INFO-score      variant_id      ci_lower        ci_upper        odds_ratio
1       10539   C       A       0.005571024     29328   -2.210477       5.098206        0.664594        0.46    rs537182016     NA      NA      NA
1       10616   CCGCCGTTGCAAAGGCGCGCCG  C       0.9946522       29328   3.51153 4.731806        0.4580194       0.604   rs376342519     NA      NA      NA

```



* Note: Column names vary across studies. Script 07a finds the chromosome, beta, standard error, base position, other allele, and effect allele columns to calculate the z-score; however, it only finds columns that match either : 

Chromosome column -- chr, chrom, or chromosome

Base Position column -- bp, base_position, pos, or base_pair_location

Beta column -- beta, Beta, or effect_size

Standard Error column -- SE or standard_error

Effect allele column -- allele1 or effect_allele

Other allele column -- allele2 or other_allele

