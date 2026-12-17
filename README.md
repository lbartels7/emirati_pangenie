# Pangenome Graph Genotyping

This repository contains the workflows used to genotype individuals with [**PanGenie**](https://github.com/eblerjana/pangenie) and jupyter notebooks to reproduce the figures from the associated manuscript.

The primary repository for the Emirati Reference Genome Project can be found here <https://github.com/BTC-Lab/ERGP>.

> **Olbrich, M., Mousa, M., Wohlers, I. et al. The Emirati pangenome featuring a diploid chromosome-level reference. Nat Commun 17, 11806 (2026). https://doi.org/10.1038/s41467-026-78776-3**

## Workflows

The `workflow/` folder includes two Snakemake pipelines to genotype samples with [PanGenie](https://github.com/eblerjana/pangenie):

- **Emirati genotyping (ERGP)**
  - Location: `workflow/Snakemake`
  - Input: raw FASTQ files
  - Cohort: 119 Emirati individuals from the Emirates Reference Genome Project (ERGP; PMID: 33968136)

- **HGDP genotyping**
  - Location: `workflow/Snakefile_from_HGDP`
  - Input: CRAM files
  - Cohort: 828 individuals from 54 populations in the Human Genome Diversity Project (HGDP; PMID: 32193295)

Installation and configuration details for running the workflows are documented in `README_workflow.md`.

## Notebooks

The Jupyter notebooks in `notebooks/` reproduce the figures shown in Figure 7 of the manuscript, as well as related Supplementary Figures.

- `Notebook1.ipynb` – subfigures **a–e** of Figure 7, Supplementary Figures 27,28
- `Notebook2.ipynb` – subfigure **f** of Figure 7, Supplementary Figure 29
