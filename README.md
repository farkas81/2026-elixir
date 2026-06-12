# 2026 ELIXIR Bioinformatics Course

This repository collects course exercises and workflow examples for a 2026
ELIXIR bioinformatics class. The projects are organized as small, Makefile-
driven analysis pipelines that demonstrate common genomics and transcriptomics
tasks such as reference preparation, alignment, variant calling, coverage
summaries, and differential expression analysis.

## Repository Layout

- [2026-ebola-surveillance/](2026-ebola-surveillance/) - Ebola Mayinga
	surveillance workflow using `bwa`, `samtools`, `bcftools`, and `bedtools`.
- [2026-UHR-BHR-rnaseq/](2026-UHR-BHR-rnaseq/) - RNA-seq workflow for the UHR
	versus BHR example dataset using `hisat2`, `featureCounts`, and R scripts.
- [2026-staph-antibio/](2026-staph-antibio/) - placeholder folder for a future
	staphylococcal antibiotic resistance exercise.

## What To Expect

The repository is designed around reproducible command-line workflows rather
than a single application. Each populated module includes a `Makefile` with a
`help` target and a recommended execution order.

Typical tasks covered across the repo include:

- downloading example reference data and reads
- building alignment indexes
- aligning sequencing reads to a reference genome
- calling variants or computing depth summaries
- generating count tables and downstream expression analyses

## Getting Started

Work inside WSL or another POSIX-like environment. The examples assume the tool
chain for each exercise is already installed on `PATH`.

## Environments

The course uses two Pixi environments:

- `bioinfo` for the core genomics workflows
- `stats` for the downstream statistical and R-based analysis steps

Use `bioinfo` first for the workflow setup and the bioinformatics targets:

```bash
pixi shell -e bioinfo
```

For the RNA-seq workflow, switch to `stats` when you reach the downstream
analysis targets such as `edger`, `pca`, and `heatmap`:

```bash
pixi shell -e stats
```

## Requirements

If you want a reproducible local environment with Pixi, you can install the
workflow dependencies with commands like these:

### Ebola surveillance workflow

```bash
pixi add -c conda-forge -c bioconda make wget gzip bwa samtools bedtools bcftools sra-tools
```

### RNA-seq workflow

```bash
pixi add -c conda-forge -c bioconda curl tar hisat2 samtools subread r-base
```

The workflows also expect standard Unix shell utilities such as `bash`,
`make`, and `awk` to be available in the environment.

For a quick overview of a workflow, open the module folder and run:

```bash
make help
```

From there, follow the target order described in that module's README. The two
main workflows are documented in:

- [2026-ebola-surveillance/README.md](2026-ebola-surveillance/README.md)
- [2026-UHR-BHR-rnaseq/README.md](2026-UHR-BHR-rnaseq/README.md)

## Course Notes

- The Ebola workflow starts from a Mayinga reference genome and SRA reads, then
	produces alignment, VCF, and CNV-style outputs.
- The RNA-seq workflow uses the UHR/BHR example dataset and demonstrates
	alignment, feature counting, gene-expression analysis, PCA, and heatmap
	generation.
- The top-level repository currently contains no shared source package; each
	subdirectory is a self-contained exercise.

If you are extending the course, add new exercises as sibling folders with their
own README and `Makefile` so the repository stays easy to navigate.

