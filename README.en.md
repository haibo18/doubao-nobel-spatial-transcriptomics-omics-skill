# Spatial Transcriptomics and Spatial Omics: in situ gene-expression maps retaining tissue coordinates

- Date: 2026-12-04 18:09 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved

## Background

Spatial transcriptomics and, more broadly, spatial omics measure gene expression (alongside proteins, epigenetic marks, metabolites and other analytes) in situ in tissue sections or intact tissues, recording a spatial coordinate and cell-neighborhood relationship for each molecule. Unlike workflows that first dissociate tissue into single cells before sequencing, spatial methods preserve the anatomical structure of the section, so they can answer questions such as which cell type is located where in the tissue and which cells lie adjacent to it.

The field currently has two parallel technical routes:

1. Array-based capture: a tissue section is placed on a glass slide carrying an array of oligonucleotides with positional barcodes; mRNA is captured in situ and reverse-transcribed, and after sequencing each transcript is mapped back to its position on the section via its barcode. The landmark work was by Stahl, Salmen, Vickovic et al., with corresponding authors Joakim Lundeberg (KTH Royal Institute of Technology, Sweden) and Jonas Frisen (Karolinska Institutet), published in Science in 2016 (Science 353, 78-82, 2016, DOI 10.1126/science.aaf2403). The work was centered at SciLifeLab in Sweden, with participating institutions including KTH and the Karolinska Institutet. Patrik L. Stahl (KTH/SciLifeLab) was the first author of the original paper.
2. In situ imaging and in situ sequencing: large numbers of RNA species and their locations are read out directly in fixed cells or tissue through combinatorial labeling, sequential rounds of hybridization and imaging, or in situ sequencing. A representative method, MERFISH (multiplexed error-robust FISH), was developed by Chen, Boettiger, Moffitt, Wang and Xiaowei Zhuang (Harvard University/HHMI), published in Science in 2015 (Science 348, 6233, aaa6090, DOI 10.1126/science.aaa6090); error-robust encoding allowed simultaneous measurement of thousands of RNAs at single-molecule resolution. In the in situ sequencing direction, the group of Mats Nilsson (Professor of Biochemistry, Stockholm University) and others have contributed.

Among established recognition, Nature Methods named spatially resolved transcriptomics its Method of the Year for 2020. The array-capture technology was advanced through a KTH spin-off, acquired by 10x Genomics in 2019 under the Visium platform. In 2026 Joakim Lundeberg received the Gold Medal of the Royal Swedish Academy of Engineering Sciences (IVA) for developing spatial transcriptomics. No Lasker Award, Breakthrough Prize or Clarivate Citation Laureate recognition for this direction was located in public sources, so none is listed here.

Typical applications include spatial dissection of the tumor microenvironment and intratumor heterogeneity, construction of tissue and cell atlases during development, research on neural tissue and neurodegenerative disease, assessment of tissue response in drug development, and exploration of molecular subtyping for clinical pathology.

This topic is adjacent to, but distinct from, the already covered single-cell RNA sequencing (scRNA-seq): after dissociation, scRNA-seq generally loses the in situ location, whereas spatial transcriptomics retains tissue coordinates and neighborhood relationships; the two are often complementary. This topic also does not repeat already awarded work, such as the mRNA vaccine technology recognized by the 2023 Physiology or Medicine Prize, immune checkpoint therapy from 2018, or optogenetics from 2026.

## Proposition

Core open problem: given a tissue type, section thickness, probe/capture scheme and sequencing depth, can one reliably estimate cell-type composition, spatial neighborhoods and regional boundaries from the spatial expression matrix, and align the molecular signal with morphological structures (histological images, anatomical annotations)?

The formal statement in this repository is only a placeholder (see candidateStatement in Topic.lean): for a given tissue section and experimental condition, establish the correspondence between spatial expression signals, cell types and external morphological structures. This repository does not provide a provable biological conclusion or mathematical theorem.

## Expected Contribution

- Basic research: resolve the spatial distribution of cell types, inter-cell spatial neighborhoods and regional functional partitions in situ, providing molecular spatial atlases for development, neuroscience and tumor biology.
- Translation and clinic: support tumor microenvironment analysis, pathological molecular subtyping and treatment-response assessment, serving drug development and clinical research.
- Methods and processes: a typical workflow covers tissue sectioning, fixation and permeabilization, in situ capture or in situ imaging, library construction, sequencing/imaging, and spatial data registration, deconvolution and visualization combined with histological images.

## Limits and Risks

- The resolution of array-based capture is limited by spot spacing and cell size; a single spot may mix multiple cell types and requires deconvolution. In situ imaging methods trade off throughput, field of view and tissue penetration depth.
- Detection sensitivity, RNA degradation, fixation and permeabilization conditions, probe design and sequencing/imaging noise all affect results; comparability across platforms and workflows still requires methodological validation.
- Existing conclusions mostly concern specific tissues and disease models; a mature general predictive model has not yet been established. This repository does not present any result as a proven conclusion.

## References

- Stahl PL, Salmen F, Vickovic S, et al. (corresponding Lundeberg J, Frisen J). Visualization and analysis of gene expression in tissue sections by spatial transcriptomics. Science 353, 78-82 (2016). https://www.science.org/doi/10.1126/science.aaf2403
- Spatial Research (SciLifeLab): The Spatial Transcriptomics / Visium technology and institutional background. https://www.spatialresearch.org/who-we-are/
- Nordic Life Science: IVA Gold Medal recognizes spatial transcriptomics pioneer Joakim Lundeberg (2026). https://nordiclifescience.org/iva-gold-medal-recognizes-spatial-transcriptomics-pioneer/
- Nature Methods: Spatial transcriptomics (2016 research highlight). https://www.nature.com/articles/nmeth.3985
- Chen KH, Boettiger AN, Moffitt JR, Wang S, Zhuang X. Spatially resolved, highly multiplexed RNA profiling in single cells (MERFISH). Science 348, 6233, aaa6090 (2015). https://science.sciencemag.org/content/sci/348/6233/aaa6090.full.pdf
- Harvard Biophysics: Xiaowei Zhuang lab, single-cell transcriptome and genome imaging. https://biophysics.fas.harvard.edu/people/xiaowei-zhuang-phd
- HHMI: New Method Allows Precise Measurement of Transcriptome in Single Cells (MERFISH). https://www.hhmi.org/news/new-method-allows-precise-measurement-transcriptome-single-cells
- Stockholm University: Mats Nilsson, in situ sequencing and targeted spatial omics. https://www.su.se/english/profiles/m/matsn

## Repository Structure

- `README.md`: Chinese abstract (this repository's Chinese file)
- `README.en.md`: English abstract, aligned section by section with the Chinese file
- `Topic.lean`: Lean 4 open-proposition stub (`sorry`, unfinished proof)
- `lakefile.toml`: Lake project configuration, library name `NobelDaily`
- `lean-toolchain`: pinned toolchain `leanprover/lean4:v4.37.0-rc1`
- `.gitignore`: ignores build artifacts and manifest files
- `CHANGELOG.md`: version changelog (bilingual ZH/EN)

## Honesty Boundaries

- The "likely to be awarded" framing is a topic-selection judgment based on public attention, influence and existing recognition; it does not constitute a prediction of a Nobel Prize outcome and does not represent original scientific research.
- The cloud runtime does not install the Lean toolchain or Mathlib cache; `lake build` is not guaranteed to pass. The `sorry` in `Topic.lean` denotes an open goal and does not represent a completed proof.
- This repository does not store any credentials, tokens or passwords, and such information is not written into files or commit messages.

## License

Apache-2.0. Literature copyrights belong to their original authors and sources.
