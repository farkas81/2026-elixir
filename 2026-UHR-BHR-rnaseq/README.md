# RNA-seq workflow Makefile

This directory contains a small RNA-seq analysis workflow driven by `make`.
The Makefile downloads the example data, builds a HISAT2 index, aligns reads,
counts features, and runs downstream R-based analyses.

## Requirements

Start in the core bioinformatics environment before installing or running the
workflow:

```bash
pixi shell -e bioinfo
```

Install the workflow tools with:

```bash
pixi add -c conda-forge -c bioconda curl tar hisat2 samtools subread r-base
```

The `featureCounts` executable is provided by `subread`, and the workflow also
expects standard shell utilities such as `bash`, `make`, and `awk` to be
available in the environment.

When you reach the `edger`, `pca`, or `heatmap` targets, switch to:

```bash
pixi shell -e stats
```

The default targets assume the repository layout already present in this folder,
including `refs/`, `reads/`, `bam/`, and `csv/`.

## Quick Start

Run `make help` to see the available targets and the default paths used by the
workflow.

Typical execution order:

1. `make download`
2. `make index`
3. `make align`
4. `make count`
5. `make to_csv` or `make add_names`
6. `make edger`
7. `make pca`
8. `make heatmap`

## Configuration

The most important variables are defined at the top of the Makefile:

- `DATA_URL`: archive containing the example data
- `REF`: reference genome FASTA used for alignment
- `GTF`: annotation file used by feature counting
- `SAMPLE`: sample name used by the alignment target
- `R1`: read file for the selected sample
- `BAM`: output alignment file for the selected sample
- `COUNT_TXT`: raw featureCounts output
- `COUNT_CSV`: CSV-formatted counts table
- `DE_CSV`: differential-expression results table
- `DESIGN`: sample design file
- `TX2GENE`: transcript-to-gene mapping file

You can override any of these on the command line. For example:

```bash
make SAMPLE=HBR_2 align
make REF=refs/chr22.genome.fa GTF=refs/chr22.gtf index
```

## Targets

### `download`
Download the example dataset from `DATA_URL` and unpack it into the project
directory.

### `index`
Build a HISAT2 index for `REF` by delegating to `src/run/hisat2.mk`.

### `align`
Align the selected sample reads to `REF` and write the sorted BAM file to
`bam/${SAMPLE}.bam`.

### `count`
Run `featureCounts` on the BAM files in `bam/` using the annotation in `GTF`.
The raw output is written to `csv/counts.txt`.

### `to_csv`
Convert the raw featureCounts output into `csv/counts.csv`.

### `add_names`
Create `csv/tx2gene.csv` if needed, then add gene names to the count table.

### `edger`
Run the edgeR differential-expression analysis using `design.csv` and the
count table in `csv/counts.csv`.

### `pca`
Generate a PCA plot at `csv/pca.pdf`.

### `heatmap`
Generate a heatmap at `csv/heatmap.pdf`.

### `design`
Show the current design file. If `design.csv` does not exist, the Makefile can
generate a default file with the six example samples.

## Notes

- `make` defaults to the first target, `help`.
- The alignment logic lives in `src/run/hisat2.mk`.
- The workflow is designed for the bundled example dataset, but the paths can
	be adapted by overriding the Makefile variables.

