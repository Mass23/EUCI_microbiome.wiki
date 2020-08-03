# The microbiome of Ecosystems under cryospheric influence
Three datasets:
- Amplicon: Primer Pair 1 (Klindworth et al. 2013)
- Amplicon: Primer Pair 2 (Caporaso et al. 2012)
- Metagenomes dataset (Milanese et al. 2019)

Amplicon datasets pipeline
- Trimmomatic: trimmed reads in sliding window (4bp) at the first occurrence of a mean quality below 15
- DADA2: qiime2 plugin, default parameters

Metagenomes pipeline
- IMP pipeline

## 1. Core taxonomies
The aim of this part is to describe the core taxonomies of the EUCI microbiome doing prevalence analyses comparing the two amplicon datasets. 

## 2. Specific taxonomies
The aim of this part is to compare EUCI communities to a wide range of environmental samples in the dataset using differential abundance.

## 3. Ecosystem comparison
The aim  of this part is to compare the different ecosystems of EUCI: glaciers, freshwater, marine using differential abundance.

## 4. Core functions
The aim of this part is to define the functions that are present in all the EUCI metagenomes.

## 5. Specific functions
The aim of this part is to compare the function of EUCI metagenomes to all the samples coming from different environments using an enrichment analysis (deseq2) on the KEGG annotation.

## 6. Cold adaptation genes
The aim of this part is to retrieve CDS of cold adaptation genes (Barria et al. 2013) in the metagenomes and test for signs of positive selection on the sequences coming from EUCIs.
