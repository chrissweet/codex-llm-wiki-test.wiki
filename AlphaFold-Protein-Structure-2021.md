---
type: source-summary
up: "[[Home_codex-llm-wiki-test]]"
source: "https://doi.org/10.1038/s41586-021-03819-2"
tags: [protein-structure, alphafold, jumper-2021]
---

# Highly accurate protein structure prediction with AlphaFold (2021)

Jumper and colleagues present the redesigned AlphaFold system, combining evolutionary information and geometric learning to predict protein structures at near-experimental accuracy in many evaluated cases.

## Source and coverage

- John Jumper, Richard Evans, Alexander Pritzel and colleagues; corresponding authors John Jumper and Demis Hassabis. Nature 596, 583-589 (2021), published online 15 July 2021. DOI: [10.1038/s41586-021-03819-2](https://doi.org/10.1038/s41586-021-03819-2).
- Supplied file: `../llm-wiki-test-harness/experiments/synopsis-vs-fulltext/papers/AlphaFold-Protein-Structure-2021.pdf` relative to the host project; from this wiki checkout, prepend another `../`.
- Coverage: all 12 PDF pages, including the main article, Methods, availability statements and reporting summary. Figures 1-5 visually inspected. Separate supplementary information and the companion human-proteome paper were not supplied or ingested; references to them are pointers, not independently checked evidence.
- Page locators below use printed article pages 583-589; PDF pages 8-10 contain unnumbered Methods and back matter.

## Contribution

The CASP14 entry called AlphaFold2 is a substantially redesigned system, distinct from the CASP13 AlphaFold model. On 87 CASP14 domains, median backbone Cα RMSD95 was 0.96 Å (95% CI 0.85-1.16 Å), versus 2.8 Å (2.7-4.0 Å) for the next-best method. Full-chain evaluation on a separately filtered recent-PDB subset gave 1.46 Å (1.40-1.56 Å), across 3,144 chains. These are different evaluation units and datasets, not a direct domain-to-chain performance comparison. [Article pp. 583-585, Figs. 1-2.]

## Methods and durable findings

- [Architecture](AlphaFold-Architecture): Evoformer exchanges information between multiple-sequence alignment (MSA) and residue-pair representations; invariant point attention (IPA) and frame-aligned point error (FAPE) support end-to-end coordinate prediction; recycling refines outputs.
- [Training and data](AlphaFold-Training-and-Data): PDB supervision, a jointly trained masked-MSA objective, and self-distillation on predicted structures. Training release cutoff and database download dates differ and are recorded separately.
- [Evaluation and confidence](AlphaFold-Evaluation-and-Confidence): benchmark populations, confidence intervals, metric definitions, pLDDT and pTM calibration, and individual structural examples.
- [Limitations and inference](AlphaFold-Limitations-and-Inference): dependence on effective MSA depth and cross-chain contacts, scope of physical-context inference, and runtime/memory conditions.

## Intersection with this project

This is the first scientific source ingested into this wiki. It establishes a protein-structure-prediction neighborhood; there are no earlier scientific claims here to corroborate or contradict. For future retrieval, architecture, exact quantitative evidence, data provenance and limitations are separate linked pages. No synopsis-versus-fulltext experiment has been run by this ingest; the source file's directory name is not evidence of an experimental result.

## Quote worth keeping

> “AlphaFold is trained to produce the protein structure most likely to appear as part of a PDB structure.”

Article p. 588, Discussion. This frames the learned target and qualifies interpretations of implicitly inferred ligands or stoichiometry.

## Availability and boundaries

The paper links model code, weights and inference scripts at [the original AlphaFold repository](https://github.com/deepmind/alphafold). It is open access under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Repository availability and software behavior were not independently rechecked; this ingest records the supplied 2021 source, not later AlphaFold releases.

See also: [AlphaFold architecture](AlphaFold-Architecture), [AlphaFold training and data](AlphaFold-Training-and-Data), [AlphaFold evaluation and confidence](AlphaFold-Evaluation-and-Confidence), [AlphaFold limitations and inference](AlphaFold-Limitations-and-Inference), [Chignolin AlphaFold prediction](Chignolin-AlphaFold-Prediction), [Index](index_codex-llm-wiki-test).
