---
type: concept
up: "[[AlphaFold-Protein-Structure-2021]]"
source: "https://doi.org/10.1038/s41586-021-03819-2"
tags: [protein-structure, alphafold, jumper-2021]
---

# AlphaFold architecture

AlphaFold's 2021 architecture combines evolutionary representations, geometric coordinate generation and iterative refinement.

## Representations and information flow

The network predicts protein heavy-atom coordinates from an amino-acid sequence, homologous aligned sequences and available structural templates. Its trunk has 48 Evoformer blocks with unshared weights; the structure module has 8 blocks with shared weights. Figure 1 shows recycling three times, producing four total passes; the interpretation experiment consequently probes 192 Evoformer outputs. [Source pp. 584-587, Figs. 1, 3-4.]

The MSA representation has sequence-by-residue dimensions (Nseq × Nres, plus channels); the pair representation has residue-by-residue dimensions (Nres × Nres, plus channels). An outer-product mean over MSA sequences updates the pair representation in every block. Pair-derived attention biases feed information back into row-wise MSA attention; column-wise attention exchanges information across sequences. [Source pp. 585-586, Fig. 3a.]

Triangle multiplicative updates use two edges to update a third, with incoming/outgoing variants. Triangle attention incorporates the otherwise missing edge of each residue triangle. These operations encourage consistency of relationships that must ultimately fit a single structure; they are not an explicit guarantee that every geometric constraint holds. Either update family can yield accurate structures, but the authors report better accuracy when combined. [Source p. 586, Fig. 3b-c.]

## Coordinate generation: residue frames and IPA

The structure module takes the pair representation and the target-sequence row of the MSA representation. It represents residues as independent rotations and translations describing N-Cα-C backbone frames, initialized at the origin with identity rotations. This 'residue gas' can temporarily break peptide-chain geometry, permitting local refinement without loop closure. [Source pp. 585-586.]

Invariant point attention adds learned query, key and value points in local residue frames to scalar and pair-derived attention. Points interact in global coordinates and are transformed back to local frames: activation updates are invariant to global rotation/translation, while subsequent local-frame coordinate updates are equivariant. Side-chain torsion angles and per-residue confidence are predicted from final single representations. [Source p. 587; Methods 'IPA', PDF p. 8.]

## FAPE, recycling and relaxation

Frame-aligned point error compares predicted and reference atom positions under each corresponding residue-frame alignment, penalizing frame-by-atom distances with a clamped L1 loss. It emphasizes local orientation and side-chain interactions and supplies the main source of chirality. Intermediate supervision and recycling reinforce iterative refinement. [Source p. 587.]

Fine-tuning adds a structure-violation loss. Final constrained Amber relaxation enforces peptide geometry and removes stereochemical violations; the authors report no improvement in GDT or lDDT-Cα and no loss of accuracy from this step. Thus geometric cleanup must not be described as an accuracy gain. [Source pp. 586-587.]

## Evidence from interventions and probes

Figure 4a compares ablations on 87 CASP14 domains (GDT) and 2,261 recent-PDB chains with template coverage ≤30% at 30% identity (lDDT-Cα). Results are relative to the average of three baseline seeds, with 95% bootstrap percentile intervals using 10,000 resamples. Self-distillation improves accuracy; removing both IPA and recycling has a particularly large loss. Exact plotted deltas are not transcribed as measurements because the supplied figure lacks numerical data labels. [Source p. 587.]

With the main network frozen, separately trained structure modules probe each Evoformer block. LmrP/T1024 domains settle early; SARS-CoV-2 ORF8/T1064 rearranges for many layers. These are decoded network trajectories, not measured physical folding pathways. [Source p. 587, Fig. 4b.]

## Source

All source-attributed claims refer to [Jumper et al. (2021)](AlphaFold-Protein-Structure-2021), [DOI](https://doi.org/10.1038/s41586-021-03819-2). Locators identify sections in the supplied PDF.

See also: [Highly accurate protein structure prediction with AlphaFold (2021)](AlphaFold-Protein-Structure-2021), [AlphaFold training and data](AlphaFold-Training-and-Data), [AlphaFold evaluation and confidence](AlphaFold-Evaluation-and-Confidence), [AlphaFold limitations and inference](AlphaFold-Limitations-and-Inference), [Index](index_codex-llm-wiki-test).
