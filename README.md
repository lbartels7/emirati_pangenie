# Pangenie Snakemake Workflow

This repository provides a Snakemake-based workflow for running **Pangenie** genotyping using a prepared VCF, reference FASTA, and paired-end sequencing data.

## Prerequisites

- Snakemake
- Conda
- Apptainer (Singularity)
- Access to the required Pangenie container (`.sif`)

## Setup Instructions

### 1. Prepare the Pangenie Container

Follow the instructions from the official Pangenie repository:

https://github.com/eblerjana/pangenie

Place the resulting `.sif` container file in the following directory:

```
workflow/container/
```

### 2. Generate a Pangenie-Ready VCF

Prepare a Pangenie-compatible VCF file from MC output using the pipeline provided here:

https://github.com/eblerjana/genotyping-pipelines/tree/main/prepare-vcf-MC

Remove variants of ChrX, ChrY, and ChrM. 

```
bcftools view -e 'CHROM="chrX" || CHROM="chrY" || CHROM="chrM"' ERGP_0602_chm13.vcf.gz -Oz -o ERGP_0602_chm13_autosomes.vcf.gz
```
This should make the step orrect_sex_chromosomes. Just provide a dummy sample-info.tsv (see Repo)

Ensure the final VCF file is indexed and accessible.

### 3. Obtain the Reference FASTA

Prepare the reference genome FASTA file that corresponds to the VCF.  
Make sure the FASTA file is indexed (e.g., `.fai` present).

### 4. Prepare the Sample Sheet

Create a sample sheet containing:

- Sample names
- Paths to paired-end (PE) FASTQ files

Example format:

```
sample_id    fastq_1                fastq_2
sample1      /path/to/R1.fastq.gz   /path/to/R2.fastq.gz
sample2      /path/to/R1.fastq.gz   /path/to/R2.fastq.gz
```

### 5. Configure the Workflow

Prepare a configuration file specifying:

- Path to the sample sheet
- Path to the reference FASTA file
- Path to the Pangenie-ready VCF file

Example:

```yaml
samples: /path/to/samples.tsv
reference: /path/to/reference.fasta
vcf: /path/to/pangenie.vcf.gz
```

## Running the Workflow

Execute the workflow using Snakemake with Conda and Apptainer support:

```bash
snakemake --cores <cores> --sdm conda apptainer
```

Replace `<cores>` with the number of CPU cores you wish to use.

## Notes

- Ensure all input paths are absolute or correctly resolved relative paths.
- Containers, reference files, and VCF files must be compatible with the Pangenie version used.
