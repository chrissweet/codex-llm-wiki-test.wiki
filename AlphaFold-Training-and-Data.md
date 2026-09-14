---
type: concept
up: "[[AlphaFold-Protein-Structure-2021]]"
source: "https://doi.org/10.1038/s41586-021-03819-2"
tags: [protein-structure, alphafold, jumper-2021]
---

# AlphaFold training and data

The 2021 AlphaFold training procedure combines experimentally determined structures with self-generated structural labels and joint sequence reconstruction.

## Dates and database provenance

All values here describe the supplied paper's configuration. The PDB copy used for training was downloaded 28 August 2019, but structures eligible for training had a maximum release date of 30 April 2018. Template lookup at prediction time used PDB downloaded 14 May 2020 and PDB70 downloaded 13 May 2020. These download dates must not be substituted for the training release cutoff. [Methods 'Inputs and data sources' and 'Training regimen', PDF p. 8.]

MSA lookup used UniRef90 v2020_01, BFD, Uniclust30 v2018_08 and MGnify v2018_12. HHBlits searched BFD plus Uniclust30; HHSearch searched PDB70 for templates; jackhmmer searched UniRef90 and clustered MGnify. Searches favor high recall, so raw alignments may include spurious matches, consistent with training inputs. [Methods, PDF p. 8.]

## Big Fantastic Database (BFD)

The paper reports BFD containing 65,983,866 families, represented as MSAs and HMMs, covering 2,204,359,010 sequences. Construction started with 2,423,213,294 sequences from UniProt (2017-11), soil and marine catalogues. MMseqs2/Linclust clustered at 30% sequence identity and 90% coverage of the shorter sequence, yielding 345,159,030 clusters; removing clusters with fewer than three members left 61,083,719 clusters. [Methods 'Inputs and data sources', PDF p. 8.]

Next, 166,510,624 Metaclust NR (2017-05) representatives, excluding sequences shorter than 150 residues, were matched to cluster representatives. The 25,347,429 unmatched sequences were clustered separately and added. FAMSA produced MSAs and HMMs followed the Uniclust HH-suite protocol. These counts describe construction stages, not additional final-database sequences to sum indiscriminately. [Same section.]

## Supervised training and self-distillation

PDB chains are sampled inversely to cluster size in a 40%-identity clustering. Initial crops are 256 residues and batch size is 128, using 128 TPU v3 cores with one example per core. Initial convergence takes around 10 million samples and about one week; fine-tuning with 384-residue crops, larger MSAs and reduced learning rate takes about four additional days. [Methods 'Training regimen', PDF p. 8.]

An initial model predicts structures for 355,993 Uniclust sequences using full MSAs (approximately 350,000 in the main text). A new model trains from scratch with 75% of examples sampled from the prediction set using subsampled MSAs and 25% from clustered PDB. The main text describes filtering predictions to a high-confidence subset; exact masking/filter rules are deferred to supplementary material and are not supplied here. [Source p. 587; Methods, PDF p. 8.]

Training uses FAPE plus auxiliary distogram cross-entropy, masked-MSA reconstruction, binned per-residue lDDT-Cα prediction, and side-chain loss; fine-tuning adds structure-violation loss. The BERT-style MSA objective is jointly trained with structure prediction, not a separate pretraining phase. Five models use different random seeds and template configurations. Post-CASP14 fine-tuning adds the pTM objective used in Figure 2d. [Source p. 587; Methods, PDF pp. 8-9.]

## Sequence-database ablation

Rerunning CASP14 proteins with the same models but modified MSA sources lowered mean accuracy by 0.4 GDT when removing BFD, 0.7 GDT when removing MGnify, and 6.1 GDT when removing both. Most targets changed little, but a few had differences exceeding 20 GDT. These are reported rerun effects, not additive independent contributions; at least one metagenomic source matters greatly for targets poorly represented in UniRef. [Methods 'Inputs and data sources', PDF p. 8.]

## Source

All source-attributed claims refer to [Jumper et al. (2021)](AlphaFold-Protein-Structure-2021), [DOI](https://doi.org/10.1038/s41586-021-03819-2). Locators identify sections in the supplied PDF.

See also: [Highly accurate protein structure prediction with AlphaFold (2021)](AlphaFold-Protein-Structure-2021), [AlphaFold architecture](AlphaFold-Architecture), [AlphaFold evaluation and confidence](AlphaFold-Evaluation-and-Confidence), [AlphaFold limitations and inference](AlphaFold-Limitations-and-Inference), [Index](index_codex-llm-wiki-test).
