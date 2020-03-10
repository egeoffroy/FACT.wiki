## Steps to Run Pipeline

#### Step 1: Clone the Repository to your directory.
`git clone https://github.com/egeoffroy/Fine-mapping_Pipeline.git`

#### Step 2: Change your working directory to this folder.
`cd Fine-mapping_Pipeline`

#### Step 3: Run the Program 

If you are working with gene expression prediction model eQTL files and GWAS Summary Statistics:


If you need to convert the genome build of your GWAS Summary Statistics to hg38, use the flag --liftover and specify what the current build is.

` ... --liftover hg37 `