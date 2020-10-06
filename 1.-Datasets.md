Three datasets:
- 16s amplicon: Primer Pair 1 (Klindworth et al. 2013, forward - CCTACGGGNGGCWGCAG,   reverse - GACTACHVGGGTATCTAATCC)
- 16s amplicon: Primer Pair 2 (Caporaso et al. 2012,   forward - GTGCCAGCMGCCGCGGTAA, reverse - GGACTACHVGGGTWTCTAAT)
- Metagenomes dataset (Milanese et al. 2019)

Amplicon datasets pipeline
- Trimmomatic: trimmed reads in sliding window (4bp) at the first occurrence of a mean quality below 15
- DADA2: qiime2 plugin, default parameters

Metagenomes pipeline
- IMP pipeline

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
- Freshwater (rivers, streams, wetlands, etc.)
- Air
