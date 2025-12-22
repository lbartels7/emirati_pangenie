# Pangenie Snakemake Workflow

This repository provides a **Snakemake-based workflow** for running **Pangenie** genotyping using a prepared VCF, reference FASTA, and paired-end sequencing data.

## Prerequisites

Before running the workflow, ensure you have the following installed:

- [Snakemake](https://snakemake.readthedocs.io/)
- [Conda](https://docs.conda.io/en/latest/)
- [Apptainer (Singularity)](https://apptainer.org/)
- Access to the required Pangenie container (`.sif`)

## Setup Instructions

### 1. Prepare the Pangenie Container

Follow the instructions from the official Pangenie repository:

https://github.com/eblerjana/pangenie

In short:

1. Download the `pangenie.def` file from the Pangenie repository.
2. Build the Singularity container:

```
singularity build pangenie.sif pangenie.def
```

3. Place the resulting `.sif` file in the following directory so Snakemake can locate it:

```
workflow/container/
```

### 2. Generate a Pangenie-Ready VCF

If you do not already have a Pangenie-compatible VCF, prepare one from MC output using the pipeline provided here:

https://github.com/eblerjana/genotyping-pipelines/tree/main/prepare-vcf-MC

Remove variants on ChrX, ChrY, and ChrM:

```
bcftools view -e 'CHROM="chrX" || CHROM="chrY" || CHROM="chrM"' ERGP_0602_chm13.vcf.gz -Oz -o ERGP_0602_chm13_autosomes.vcf.gz
```

 This step makes the `correct_sex_chromosomes` step of the pipeline unnecessary. This step otherwise fails regulary. You can omit `sample_info` in `config.yaml` or provide a dummy `sample-info.tsv` (included in this repository). The dummy file will not be used if there are no ChrX or ChrY variants.

### 3. Obtain the Reference FASTA

Prepare the reference genome FASTA file that corresponds to your VCF.  

### 4. Prepare the Sample Sheet

Create a sample sheet with the following columns:

- `sample` — Sample names
- `sr1_path` — Path to R1 FASTQ file
- `sr2_path` — Path to R2 FASTQ file

Example:

```
sample       sr1_path               sr2_path
sample1      /path/to/R1.fastq.gz   /path/to/R2.fastq.gz
sample2      /path/to/R1.fastq.gz   /path/to/R2.fastq.gz
```

### 5. Configure the Workflow

Create a `config/config.yaml` file specifying:

- Path to the sample sheet
- Path to the reference FASTA
- Path to the Pangenie-ready VCF

All Pangenie inputs must not be compressed!

Example:

```
samples: /path/to/samples.tsv
reference_fasta: /path/to/reference.fasta
pangenie_vcf: /path/to/pangenie.vcf
```

## Running the Workflow

Run the workflow using Snakemake with Conda and Apptainer support:

```
snakemake --cores <cores> --use-conda --use-apptainer
```

Replace `<cores>` with the number of CPU cores you wish to use.
