# Pangenie Snakemake Workflow

This repository provides a **Snakemake-based workflow** for running **Pangenie** genotyping using a prepared VCF, reference FASTA, and paired-end sequencing data.

## Prerequisites

Before running the workflow, ensure you have the following installed:

- [Snakemake](https://snakemake.readthedocs.io/)
- [Conda](https://docs.conda.io/en/latest/)
- [Apptainer (Singularity)](https://apptainer.org/)
- Access to the required Pangenie container (`.sif`) (see next step)

## Setup Instructions

### 1. Prepare the Pangenie Container

It is recommended to build PanGenie within a Singularity image.
Refer to the installation section of the README in the official PanGenie repository for instructions:

https://github.com/eblerjana/pangenie?tab=readme-ov-file#building-from-source-using-singularity-recommended

In short:

1. Download the `pangenie.def` file from the Pangenie repository.
2. Build the Singularity container:

```
singularity build pangenie.sif pangenie.def
```

3. Place the resulting `.sif` file in the following directory of this workflow so Snakemake can locate it:

```
workflow/container/pangenie.sif
```

> **Note:** Later, ensure that the pipeline is run with the --use-apptainer option.

### 2. Generate a Pangenie-Ready VCF

If you do not already have a PanGenie-compatible VCF, you can prepare one from MC output
using the pipeline provided here:

https://github.com/eblerjana/genotyping-pipelines/tree/main/prepare-vcf-MC


Here is what I did to prepare the normal VCF file from the Minigraph-Cactus output for the prepare-vcf-MC pipeline.

Remove variants on ChrX, ChrY, and ChrM:

```
bcftools view -e 'CHROM="chrX" || CHROM="chrY" || CHROM="chrM"' <vcf-name>.vcf.gz -Oz -o <vcf-name>_autosomes.vcf.gz
```

 This omits critical lines in the script of the `correct_sex_chromosomes` step. This step otherwise fails regulary. But you must provide at least a dummy `sample-info.tsv` (example is included in this repository); it will not be used if there are no ChrX or ChrY variants.

The autosomal VCF files, along with sample-info.tsv and the MC GFA file, can then be used to prepare a PanGenie-ready VCF using the workflow above. For further details, refer to the repository of `prepare-vcf-MC`.




> **Note:** The obtained VCF file must be uncompressed to work with PanGenie.

### 3. Obtain the Reference FASTA

Prepare the reference genome FASTA matching your VCF—the same reference used for your MC graph.

> **Note:** For PanGenie to use the reference, the FASTA file must be uncompressed.

### 4. Prepare the Sample Sheet


To specify the samples to be genotyped by PanGenie, create a sample sheet with the following columns:

- `sample` — Sample names
- `sr1_path` — Path to R1 FASTQ file
- `sr2_path` — Path to R2 FASTQ file

Minimal example:

```
sample       sr1_path               sr2_path
sample1      /path/to/R1.fastq.gz   /path/to/R2.fastq.gz
sample2      /path/to/R1.fastq.gz   /path/to/R2.fastq.gz
```

### 5. Configure the Workflow

Create a config/config.yaml file to configure the workflow with the files from the previous three steps, specifying:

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


## Running the Workflow for HGDP

The subworkflow to genotype the samples of HGDP is implemented in the file `workflow/Snakefile_from_HGDP`.

Prepare a sample sheet in with the following format (tab separated):

```
sample	population
HGDP01181	Yi
HGDP00134	Makrani
HGDP00817	Han
HGDP00828	Japanese
HGDP00201	Sindhi
HGDP00627	Bedouin
HGDP00797	Orcadian
HGDP01375	Basque
HGDP01202	Mandenka
HGDP00683	Palestinian
```
Given that the combination of sample and population is correct, the workflow downloads the corresponding cram files from <https://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGDP/data/>.

Next prepare a `config_hgdp.yaml` like above and refer to the sample file.



The conversion step (rule samtools_view) needs the reference to which the reads were mapped to decompress the cram file. This should be
GRCh38_full_analysis_set_plus_decoy_hla.fa. Place the fasta inside the reference directory which should be located next to the workflow
directory.

```
mkdir reference
wget -O reference/GRCh38_full_analysis_set_plus_decoy_hla.fa https://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/GRCh38_reference_genome/GRCh38_full_analysis_set_plus_decoy_hla.fa
```


```
snakemake --cores <cores> --use-conda --use-apptainer -s workflow/Snakefile_from_HGDP
```
