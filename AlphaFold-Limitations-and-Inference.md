---
type: concept
up: "[[AlphaFold-Protein-Structure-2021]]"
source: "https://doi.org/10.1038/s41586-021-03819-2"
tags: [protein-structure, alphafold, jumper-2021]
---

# AlphaFold limitations and inference

The supplied 2021 system has strong but conditional accuracy, with alignment depth, physical context and compute configuration affecting its use.

## Alignment depth and cross-chain context

Accuracy falls substantially below approximately 30 effective aligned sequences and gains become small beyond approximately 100. Figure 5a uses median per-residue Neff, not raw MSA row count: non-gap counts are sequence-weighted at an 80% identity threshold over positions non-gap in either sequence. [Source p. 588; Methods, PDF p. 9.]

Figure 5a restricts recent-PDB chains to those with at most 25% of long-range contacts between different heteromer chains. It compares template coverage >60% (6,743 chains) and <30% (1,596 chains), assessed at 30% sequence identity. Thus these approximate depth thresholds come from a filtered cohort, not a universal guarantee. [Fig. 5a, p. 588.]

The authors hypothesize that MSA information helps find the coarse fold early, while subsequent high-accuracy refinement depends less on it. This is a hypothesis, not an independently established causal result. Accuracy is weaker where heterotypic contacts dominate over intrachain or homotypic contacts, such as bridging domains shaped by other proteins. Homomers may still be accurately predicted: Figure 5b shows intertwined homotrimer PDB 6SK0 without input stoichiometry and with only a weak template. Full heterocomplex prediction is proposed as future work in this paper. [Source p. 588.]

## Learned physical context and scope

The model is trained toward structures likely to appear in the PDB. It can implicitly respect a ligand, ion or stoichiometry when predictable from sequence, but this does not mean it explicitly predicts those components. For example, Figure 1c evaluates a zinc-binding site without explicit zinc prediction. The paper's success concerns structure prediction, not a demonstrated solution to protein-folding kinetics or every context-dependent conformation. [Source pp. 584, 588; final sentence is a scope interpretation.]

Recent-PDB evaluation excludes NMR structures and chains longer than 1,400 residues, among other filters, so its cohort-wide results should not be generalized unqualified to those excluded groups. [Methods PDF p. 9; see evaluation page.]

## Inference runtime: configuration matters

The paper predicts with five trained models and selects by predicted confidence. The following are neural-network timings for a single model on V100 using the released implementation with XLA, not complete five-model pipeline times. [Methods 'Inference regimen', PDF p. 9.]

| Sequence length | CASP14-style ensembling | Without ensembling |
|---|---|---|
| 256 residues | 4.8 minutes | 0.6 minutes |
| 384 residues | 9.2 minutes | 1.1 minutes |
| 2,500 residues | 18 hours | 2.1 hours |

The authors report approximately 8× acceleration without ensembling and very close or equal accuracy, motivating its use for most post-CASP inference. The original CASP implementation was slower than these XLA timings. Genetic-database searches and final relaxation add CPU time excluded from this table. [Same section.]

A 16-GB V100 supports approximately 1,300 residues without ensembling; memory grows approximately quadratically with residue count. For 2,500 residues, unified memory was used: one V100 performed computation, but four GPUs were requested in the cloud setup to provide sufficient memory. This is not a standard single-16-GB-GPU in-memory benchmark. [Same section.]

## Uningested evidence

Detailed algorithms, loss weights, ablation training configurations and extended validation reside in the separate supplementary information. The supplied PDF refers to a companion human-proteome paper, but its proteome-specific results are not independently captured here. No claims about later AlphaFold versions are implied.

## Source

All source-attributed claims refer to [Jumper et al. (2021)](AlphaFold-Protein-Structure-2021), [DOI](https://doi.org/10.1038/s41586-021-03819-2). Locators identify sections in the supplied PDF.

See also: [Highly accurate protein structure prediction with AlphaFold (2021)](AlphaFold-Protein-Structure-2021), [AlphaFold architecture](AlphaFold-Architecture), [AlphaFold training and data](AlphaFold-Training-and-Data), [AlphaFold evaluation and confidence](AlphaFold-Evaluation-and-Confidence), [Chignolin AlphaFold prediction](Chignolin-AlphaFold-Prediction), [Index](index_codex-llm-wiki-test).
