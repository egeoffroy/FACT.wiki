## Steps to Run FASTENLOC with Sample Data

Download the appropriate files from [here](https://drive.google.com/file/d/1BwvR-Su6vGLfWKZbIGK2D8NSTyyPjd21/view?usp=sharing).
```
cd ./FACT
mv sample_data/YRI_all1Mb_fastenloc.eqtl.annotation.vcf.gz ./db2fastenloc/
python3 finemap.py --fastenloc_SS --pop YRI --LD /your/path/AFR_fourier_ls-all.bed --pheno_id Wojcik_Height --gwas_SS /your/path/31217584-GCST008053-EFO_0004339-build37.f.tsv.gz

```

This analysis takes approximately 4 minutes and 49 seconds. This YRI FASTENLOC eQTL annotation file was made using only chromosomes 21 and 22.

Note: It is necessary that the FASTENLOC annotation file is moved to the db2fastenloc folder.

## Steps to Run COLOC with Sample Data

```
cd ./FACT
python3 finemap.py --coloc --pop YRI --pop_size 107 --meqtl meqtl_YRI_input.txt --gwas_SS 31217584-GCST008053-EFO_0004339-build37.f.tsv.gz  --pheno_id Wojcik_Height --frq YRI_plink.frq

```