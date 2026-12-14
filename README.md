# CGSB Assignment — Track A: RNA-seq Differential Expression

## Overview

This project implements a Snakemake workflow for RNA-seq differential expression analysis in *Saccharomyces cerevisiae*. It compares six wild-type (WT) samples with six `snf2` samples to identify genes whose expression changes following deletion of **SNF2**.

The workflow uses:

- **fastp** — read quality control and trimming.
- **Salmon** — transcript quantification.
- **tximport** — import and summarise transcript-level estimates at gene level.
- **DESeq2** — differential expression analysis.
- **MultiQC** — combine quality-control reports.

## Project structure

```text
files/
├── Snakefile
├── config.yaml
├── my_params.yaml
├── samples.tsv
├── run_snakemake.sbatch
├── envs/
│   ├── qc.yaml
│   ├── salmon.yaml
│   └── deseq2.yaml
├── scripts/
│   └── deseq2.R
├── images/
│   ├── dag.pdf
│   ├── rulegraph.pdf
│   ├── pca.pdf
│   └── volcano.pdf
├── results/
│   ├── deseq2/
│   ├── multiqc/
│   └── task6/
└── logs/
```

The raw FASTQ files are stored in `../rnaseq/`, and the yeast transcriptome reference is stored in `../ref/`. These input datasets and large intermediate files are not included in the repository.

## Requirements

- Conda
- Snakemake (version 8 or later)
- The input FASTQ files and reference transcriptome at the locations specified in `config.yaml`

The workflow uses the Conda environment files in `envs/` to create the software environments required by individual rules.

## Configuration

`config.yaml` contains the input paths and default workflow parameters. `samples.tsv` lists the sample IDs, experimental conditions and corresponding FASTQ filenames.

For the local run, the paths in `config.yaml` were adapted to the local project layout:

```yaml
reads_dir: "../rnaseq"
transcriptome: "../ref/Saccharomyces_cerevisiae.Ensembl.R64-1-1.cdna.all.fa.gz"
```

`my_params.yaml` is used to override parameters without changing the main configuration file.

## Running the workflow locally

Activate the Conda environment containing Snakemake, then move into the project directory:

```bash
conda activate snakemake
cd files
```

First, check the workflow without executing jobs:

```bash
snakemake -n
```

Run the complete pipeline using four CPU cores:

```bash
snakemake --cores 4 --use-conda
```

To run the workflow with the modified parameters:

```bash
snakemake --cores 4 --use-conda --rerun-incomplete --configfile config.yaml my_params.yaml
```

Snakemake determines which jobs need to run based on their inputs, outputs, code and parameters. Jobs whose outputs are already up to date are not rerun.

> **Execution note:** This project was executed locally on macOS rather than on the university HPC cluster. The supplied `run_snakemake.sbatch` file documents the SLURM batch-job setup for an HPC environment; it was not used for the local execution.

## Workflow outputs

| Output | Description |
|---|---|
| `results/trimmed/` | Trimmed FASTQ files and fastp JSON/HTML quality reports for each sample. |
| `results/salmon/` | Salmon transcript quantification results (`quant.sf`) for each sample. |
| `results/tx2gene.tsv` | Transcript-to-gene mapping table used by tximport. |
| `results/deseq2/de_results.tsv` | Gene-level differential expression results. |
| `results/deseq2/volcano.pdf` | Volcano plot of differential expression results. |
| `results/deseq2/pca.pdf` | PCA plot showing variation among samples. |
| `results/multiqc/multiqc_report.html` | Combined quality-control report from fastp and Salmon. |
| `images/dag.pdf` | Workflow directed acyclic graph. |
| `images/rulegraph.pdf` | Snakemake rule dependency graph. |
| `results/task6/` | Copies of the DESeq2 result table and plots from the parameter experiment. |

## Parameter experiment

The default DESeq2 settings were `padj = 0.05` and `lfc_threshold = 0`.

For the modified run, `my_params.yaml` used:

```yaml
deseq2:
  padj: 0.01
  lfc_threshold: 1
```

The default analysis identified **2,253 significant genes** (1,027 upregulated and 1,226 downregulated). With the modified settings, **102 significant genes** were identified (21 upregulated and 81 downregulated).

The parameter comparison and interpretation are documented in [`REPORT.md`](REPORT.md).

## Additional documentation

- [`REPORT.md`](REPORT.md) — analysis results, plots and parameter experiment.
- [`AI_USE.md`](AI_USE.md) — declaration of AI assistance used during the assignment.
