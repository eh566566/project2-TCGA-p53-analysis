# project2-TCGA-p53-analysis

## Background: 
Multiple gene mutations can cause cancer. Within human cancer, TP53 is the most mutated gene. It is a tumour suppressor gene, located on chromosome 17 and encodes protein p53, which acts as a transcription factor. When a cell experiences stress, p53 switches on target genes, causing cell cycle arrest and DNA repair, senescence or apoptosis.
Mutations result in the loss of p53. This can cause downregulation of p53 target genes, upregulation of genes due to loss of repression by p53 checkpoints or gene expression can be unaffected by p53 loss. 

## Project:
This project is comprised of 3 notebooks: `01_cohort_table_Commit5`, `02_p53_analysis_Commit5`, `03_extension_Commit01` and provides code to answer the question, whether- and in which direction a gene’s expression varies with the loss of function of p53 in human tumours and analyses whether this effect could be attributed to a difference in gene copy number between TP53 wildtype and TP53 mutant tumours instead. 

## Gene and cancer focus:
Specifically, the gene RPS27L was analysed in liver hepatocellular carcinoma (LIHC).

## Conclusion:
RPS27L (ribosomal protein S27L) shows a significantly lower expression following p53 loss, with a median difference of - 0.75 (Mann-Whitney U test: p = 1.32e-214) supporting the hypothesis that RPS27L is a p53 target gene. A reduced copy number detected in TP53 mutant tumour samples (copy number difference : -0.17; Mann-Whitney U test: p = 6.17e-39) could also partly explain the lower gene expression (r_s = 0.28).

## Data: 
This project contains real, pseudonymised and pre-processed data from cancer patients from the Cancer Genome Atlas (TCGA) and healthy tissue sample data from the Genotype-Tissue Expression Project (GTEx).

## How to run notebook
To run, open the notebooks stated `01_cohort_table_Commit5`, `02_p53_analysis_Commit5` and `03_extension_Commit01`from the GitHub Repository in google colab and press [ ▷ Run all] at the top of the menu. The first cell downloads the necessary data files, installs packages for data analysis and sets up self-checks located throughout the notebook. The following cells contain alternating functions and self-checks. 
