# CGSB Assignment Report 

## RNA-seq Differential Expression Analysis Using Snakemake

## 1. Running the Workflow on a Personal Device Instead of HPC

I could not remain on campus to use the university HPC cluster due to personal reasons. I therefore transferred the required files to my personal Mac using `scp` and ran the workflow locally in my Snakemake Conda environment. Since the analysis was run locally, I did not use SLURM.

To make the workflow work on my Mac, I updated the file paths in `config.yaml` to point to the locally stored FASTQ files and reference transcriptome.

## 2. Use of AI

I used AI to check my understanding of the assignment steps and workflow, help write complex terminal commands, and interpret and troubleshoot errors. Some issues arose because I was running the workflow on macOS rather than the university cluster, and I was unfamiliar with those platform-specific differences.

## 3. Initial Setup and Configuration

I first made the necessary formatting correction at the top of the `config.yaml` file and performed an initial Snakemake dry-run. I then updated the `reads_dir` and `transcriptome` paths in the configuration file to match the folders on my Mac. I checked that the FASTQ files were listed in `samples.tsv`.

## 4. Completing the Missing Snakefile Rules

I completed the three missing rules in the professor-provided `Snakefile`: - **BLANK-1:** fastp quality-control and trimming rule. - **BLANK-2:** Salmon quantification rule. - **BLANK-3:** DESeq2 differential-expression rule.

I retained the existing comments in the Snakefile and added the required code below them.

## 5. Adding MultiQC

I added the MultiQC rule to collect the fastp and Salmon quality-control reports. I also enabled the MultiQC report target in `rule all` so that the report would be generated as part of the workflow.

## 6. Dry-Run and Local System Check

After completing the Snakefile, I ran a Snakemake dry-run to check the workflow and its dependencies. I also checked whether my personal laptop could handle the analysis. To generate the workflow diagrams, I installed Graphviz using Conda:

``` bash
conda install -c conda-forge graphviz
```

## 7. Running the Pipeline and Resolving Errors

I started the full workflow locally. Although the dry-run was successful, the actual execution exposed issues related to differences between macOS and the Linux environment expected by the original workflow.

First, the `zcat` command used in the `tx2gene` rule was not suitable for my setup, so I changed it to `gzcat` and resumed the workflow using:

``` bash
snakemake --cores 4 --use-conda --rerun-incomplete
```

A further issue occurred because macOS `sed` did not handle the `\S` expression in the original command. This meant the FASTA headers were not being converted correctly into transcript-to-gene mappings. I replaced the `sed` command with an `awk` command that extracted the transcript and gene identifiers from each FASTA header and wrote them as two tab-separated columns.

After this correction, the pipeline completed successfully and generated the DESeq2 results, plots and MultiQC report.

## 8. Reproducibility Check Using `my_params.yaml`

I created a separate `my_params.yaml` file containing the default analysis parameters, without changing the professor-provided analysis settings in `config.yaml`.

The file contained: - fastp quality score: `20` - fastp minimum read length: `30` - Salmon k-mer: `31` - DESeq2 adjusted p-value cutoff: `0.05` - DESeq2 log2 fold-change threshold: `0`

```bash
snakemake -n --configfile config.yaml my_params.yaml
```

The parameter change affects the DESeq2 analysis. Therefore, Snakemake identifies the deseq2 rule as needing to rerun, while the upstream steps, including fastp and Salmon quantification, remain unchanged.

This demonstrates how Snakemake tracks parameter changes and reruns only the affected jobs rather than executing the entire pipeline again.

Snakemake reported that all requested files were already present and up to date. This confirmed that the workflow could be run with the separate parameter file without unnecessarily repeating completed jobs.

## 9. Parameter Exploration and Interpretation

For the parameter exploration, I modified two DESeq2 parameters in `my_params.yaml` to investigate how changing the statistical significance and fold-change thresholds affects the differential expression results.

The parameters were modified sequentially:

| Parameter | Original value | Modified value | Purpose |
|---|---:|---:|---|
| `padj` | 0.05 | 0.01 | Apply a stricter statistical significance threshold. |
| `lfc_threshold` | 0 | 1 | Require a larger expression change (greater than a twofold increase or decrease). |

First, I reduced the adjusted p-value threshold from 0.05 to 0.01 while keeping the log2 fold-change threshold at 0. I then increased the log2 fold-change threshold from 0 to 1 while keeping the adjusted p-value threshold at 0.01.

I reran the workflow using `my_params.yaml`. Snakemake detected the parameter changes and reran the DESeq2 rule, while the upstream results remained available.

## 10. Parameter Modification and Comparison of Results

### 10.1 Modified parameter runs

Two modified analyses were performed:

**Modified 1:**
- `padj`: 0.01
- `lfc_threshold`: 0

This analysis used a stricter adjusted p-value cutoff while keeping the fold-change threshold unchanged.

**Modified 2:**
- `padj`: 0.01
- `lfc_threshold`: 1

In this analysis, the fold-change threshold was increased to 1 while retaining the stricter adjusted p-value cutoff.

Only the DESeq2 rule needed to rerun because these parameter changes affect differential expression analysis rather than read trimming or Salmon quantification.

### 10.2 Comparison of results

| Result | Original | Modified 1 | Modified 2 |
|---|---:|---:|---:|
| Adjusted p-value (`padj`) | 0.05 | 0.01 | 0.01 |
| Log2 fold-change threshold | 0 | 0 | 1 |
| Significantly upregulated genes | 1,027 | 672 | 21 |
| Significantly downregulated genes | 1,226 | 976 | 81 |
| **Total significant genes** | **2,253** | **1,648** | **102** |

The original analysis, using the default parameters, identified 2,253 significantly differentially expressed genes, comprising 1,027 upregulated and 1,226 downregulated genes.

In Modified 1, reducing the adjusted p-value threshold from 0.05 to 0.01 decreased the number of significant genes to 1,648, including 672 upregulated and 976 downregulated genes. This demonstrates the effect of applying a stricter statistical significance threshold.

In Modified 2, increasing the log2 fold-change threshold from 0 to 1, while keeping `padj` at 0.01, further reduced the number of significant genes to 102, comprising 21 upregulated and 81 downregulated genes.

Overall, the results show that stricter statistical significance and fold-change criteria considerably reduce the number of genes identified as differentially expressed. Across all three analyses, more genes were downregulated than upregulated in the `snf2` mutant compared with the wild type.

## 11 Differential Expression Plots

The following plots were generated by the DESeq2 analysis using the modified parameter settings.

### 11.1 Volcano plot

[Open the volcano plot (PDF)](images/volcano.pdf)

The volcano plot displays log2 fold change against statistical significance. Positive log2 fold changes indicate higher expression in `snf2` compared with WT, while negative values indicate lower expression in `snf2`.

### 11.2 PCA plot

[Open the PCA plot (PDF)](images/pca.pdf)

The PCA plot summarises variation in gene expression across the 12 samples. It can be used to examine whether samples group according to their experimental condition and to identify samples that may differ from the others.

## 12 Workflow and Quality-Control Outputs

The workflow diagrams and MultiQC report are included with the project files:

- `images/dag.pdf` — directed acyclic graph of the workflow.
- `images/rulegraph.pdf` — rule-level workflow graph.
 

## 13. Conclusion

The Snakemake RNA-seq workflow was completed locally on macOS. The three missing rules were implemented, MultiQC was added, and the workflow was successfully executed after resolving platform-specific command issues. The reproducibility check and parameter exploration were also completed, showing how stricter DESeq2 settings affect the number of genes identified as differentially expressed.

## 14. How I would have ran the pipeline on the cluster using slurm
Since I could not use the university HPC cluster, I completed the pipeline locally. However, the pipeline could have been executed on the cluster using the provided run_snakemake.sbatch script.

The procedure would have been:
1. Log in to the cluster and navigate to the project directory. 
2. copy the files from the project directory(faculty account) onto a folder created on the student account 
3. follow the instructions and make the the completed Snakefile 
4. Submit the batch job using:
    sbatch run_snakemake.sbatch
5. Monitor the job status using:
squeue -u $USER
6. Check the execution log using:
tail -f slurm-<jobid>.out

The SLURM script requests 8 CPU cores, 16 GB of memory and a maximum runtime of 8 hours. It activates the cgsb Conda environment and runs Snakemake with Conda environments enabled.

For modified parameters, the script can also be submitted with:
    sbatch run_snakemake.sbatch my_params.yaml
This would execute the pipeline on the HPC cluster without requiring manual execution of individual workflow steps.
