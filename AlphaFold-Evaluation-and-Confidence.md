---
type: concept
up: "[[AlphaFold-Protein-Structure-2021]]"
source: "https://doi.org/10.1038/s41586-021-03819-2"
tags: [protein-structure, alphafold, jumper-2021]
---

# AlphaFold evaluation and confidence

AlphaFold's accuracy and confidence evidence must be interpreted with the paper's distinct domain, chain and residue evaluation scopes.

## CASP14 blind evaluation

CASP14 ran in May-July 2020 using recently solved structures not publicly disclosed to participants. AlphaFold entered as AlphaFold2. Figure 1 compares 87 protein domains with the top 15 of 146 entries. [Source pp. 583-584.]

| Metric on CASP14 domains | AlphaFold median (95% CI) | Best alternative median (95% CI) |
|---|---|---|
| Backbone Cα RMSD95 | 0.96 Å (0.85-1.16 Å) | 2.8 Å (2.7-4.0 Å) |
| All-atom RMSD95 | 1.5 Å (1.2-1.6 Å) | 3.5 Å (3.1-4.2 Å) |

Source p. 584. Figure 1a's backbone confidence intervals use 10,000 bootstrap samples. The all-atom figures are reported in the main text; supplementary Figure 14 itself was not supplied.

## Recent-PDB cohort and subset accuracy

The recent-PDB collection was downloaded 15 February 2021 and filtered to releases after 30 April 2018. Filtering excludes single-amino-acid sequences, ambiguous chemical components, unknown residues, NMR structures, chains with fewer than 16 resolved residues, chains with fewer than 80 resolved Cα atoms, and chains longer than 1,400 residues. Exact duplicates use the most-resolved representative, followed by highest-resolution representatives of 40%-identity clusters. The resulting base cohort contains 10,795 chains. [Methods 'Test set of recent PDB sequences', PDF p. 9.]

For Figure 2a, exclude chains with a training-era template exceeding 40% identity over more than 1% of the chain: the resulting 3,144 chains have median full-chain Cα RMSD95 1.46 Å, 95% CI 1.40-1.56 Å. Full-chain RMSD reflects both domain accuracy and interdomain packing. This subset median is not the median for all 10,795 chains. [Source p. 585, Fig. 2a.]

Figure 2b examines side-chain accuracy on 5,317 chains with observed side chains and resolution better than 2.5 Å; included side chains have B-factor <30 Å². A χ1 rotamer is correct when its torsion is within 40° of reference. Backbone and side-chain accuracy correlate; no exact curve values are inferred from the plotted points. [Source p. 585, Fig. 2b.]

## Confidence calibration

On the 10,795-chain base cohort, Figure 2c compares mean pLDDT over resolved regions to actual lDDT-Cα: fitted lDDT-Cα = 0.997 × pLDDT - 1.17, Pearson r = 0.76. Figure 2d compares pTM to full-chain TM-score: fitted TM-score = 0.98 × pTM + 0.07, r = 0.85. Shaded fit intervals use 10,000 bootstrap samples. The pTM models were fine-tuned after CASP14. [Source p. 585; Methods PDF p. 9.]

pLDDT estimates local per-residue accuracy and is predicted from final structure-module activations. pTM estimates global superposition accuracy from pairwise error predictions derived from the final pair representation. Neither score is a measured experimental accuracy; population-level correlations do not guarantee any one prediction. [Source pp. 584-587; last sentence is an interpretation of the evaluation scope.]

## Metric definitions and cautions

- RMSD95: five iterations of least-squares alignment and retaining the 95% of Cα atoms with lowest alignment errors; final RMSD on retained atoms. This reduces sensitivity to crystal artifacts but may discard genuine modeling errors. [Methods 'Metrics', PDF p. 9.]
- lDDT is a local distance-difference metric; lDDT-Cα uses only Cα atoms and omits penalties for clashes and structural violations. It evaluates domain accuracy without explicit domain segmentation. [Same section.]
- GDT scores CASP domains; TM-score assesses global full-chain superposition. Their units/scales must not be mixed with RMSD in Å or with each other. [Same section.]

## Named structural examples

| Target | Evidence in Figure 1 (p. 584) |
|---|---|
| T1049 / PDB 6Y4F | RMSD95 0.8 Å; TM-score 0.93; four C-terminal B-factor-outlier residues omitted from the illustration |
| T1056 / PDB 6YJ1 | RMSD 0.59 Å within 8 Å of Zn; zinc itself is not explicitly predicted |
| T1044 / PDB 6VR4 | 2,180-residue chain; RMSD95 2.2 Å, TM-score 0.96; the illustrated prediction was made after CASP without intervention |

These examples illustrate capability rather than defining a universal error bound.

## Source

All source-attributed claims refer to [Jumper et al. (2021)](AlphaFold-Protein-Structure-2021), [DOI](https://doi.org/10.1038/s41586-021-03819-2). Locators identify sections in the supplied PDF.

See also: [Highly accurate protein structure prediction with AlphaFold (2021)](AlphaFold-Protein-Structure-2021), [AlphaFold architecture](AlphaFold-Architecture), [AlphaFold training and data](AlphaFold-Training-and-Data), [AlphaFold limitations and inference](AlphaFold-Limitations-and-Inference), [Index](index_codex-llm-wiki-test).
