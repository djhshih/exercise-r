# Programming Exercises for R

## Instructions

Please submit your R scripts (or R Markdown files) and PDF (or HTML) outputs.
Do *not* include any data files.

## Mutation data analysis

The mutation data is in `data/mutations_sclc_ucologne_2015.rds`.  
The clinical data is in `data/pheno_sclc_ucologne_2015.tsv`.

1. Categorize variants based on their expected effects using the
   `data/mutation_effects.tsv` table.
   Generate a count matrix containing the numbers of loss-of-function
   and neutral mutations for each gene.
2. Implement a statistical test that determines whether a gene has a
   significantly higher proportion of loss-of-function mutations
   (excluding mutations with uncertain effects),
   compared to other genes.
3. Identify candidate tumour suppressor genes using this statistical test,
   adjusting for multiple hypothesis testing.
   The output table should contain:
     - gene symbol
     - an estimate of effect size
     - p value
     - q value
4. Perform a literature search and explain the function of each candidate
   gene specifically in small cell lung cancer.
5. Compare the tumour mutation burden in smokers vs. non-smokers.


## Differential gene expression analysis

The expression data is in `data/expr_sclc_ucologne_2015.rds`.

1. Define two groups of tumours as early stage (stages I-II) vs. advanced stage
   tumours (stages III-IV), while excluding samples missing stage information.
2. Identify genes that differentially expressed in early vs. advanced stage
   tumours using an appropriate R package.


## Integrative analysis

The structural variant data is in `data/sv_sclc_ucologne_2015.tsv`.

1. For each gene involved in a structural variant (SV), determine the expression 
   level of the gene in the sample that harbours the SV.
2. Identify SVs that satisfy the following critiera:
      - The involved pair of genes both have higher expression levels
        in samples with the SV compared to samples without the SV.
      - The second gene in the pair is in frame.

