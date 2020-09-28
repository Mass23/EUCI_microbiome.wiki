# The microbiome of ecosystems under cryospheric influence
Three datasets:
- Amplicon: Primer Pair 1 (Klindworth et al. 2013)
- Amplicon: Primer Pair 2 (Caporaso et al. 2012)
- Metagenomes dataset (Milanese et al. 2019)

Amplicon datasets pipeline
- Trimmomatic: trimmed reads in sliding window (4bp) at the first occurrence of a mean quality below 15
- DADA2: qiime2 plugin, default parameters

Metagenomes pipeline
- IMP pipeline

# 1. Datasets
The aim of this part is to describe the core taxonomies of the EUCI microbiome doing prevalence analyses.

## 1.1 Metadata
### 1.1.1 Ecosystems
**EUCI**
- Snow ecosystem
- Ice ecosystem (cryoconites, glacier ice, etc.)
- Freshwater ecosystem (cryosphere-fed)
- Marine ecosystem (cryosphere-fed)
- Soil (permafrost, chronosequence)

**Non-EUCI**
- Soil (soils, rocks, microbial mats, etc.)
- Marine (sediments, waters, etc.)
- Freshwater (rivers, streams, wetlands, hot springs, etc.)

# 2. Analyses

## 2.1 Specific features
### 2.1.1 Random forest
### 2.1.2 Differential abundance
### 2.1.3 Comparison with Prevalence

## 2.2 Core features
### 2.2.1 Core microbiome definition
### 2.2.2 Phylogenetic analysis: microdiversity

## 2.3 KEGG enrichment analysis

## 2.4 Ecosystems comparison