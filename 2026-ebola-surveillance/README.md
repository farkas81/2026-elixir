# 2026 Ebola (Mayinga) surveillance workflow

This folder contains a Makefile-driven workflow for the Ebola Mayinga example
dataset. The pipeline downloads the reference genome and annotation, fetches
paired-end reads from SRA, aligns them with `bwa`, calls variants with
`bcftools`, and computes simple CNV-style depth summaries.

## Requirements

Activate the course environment before installing or running the workflow:

```bash
pixi shell -e bioinfo
```

Install the workflow tools with:

```bash
pixi add -c conda-forge -c bioconda make wget gzip bwa samtools bedtools bcftools sra-tools
```

The `fastq-dump` command is provided by `sra-tools`, and the workflow also
expects standard shell utilities such as `bash` and `awk` to be available in
the environment.

Running inside WSL or another POSIX-like shell is recommended.

## Quick Start

The Makefile prints its configurable variables with `make help`.

Typical execution order:

1. `make get_genome`
2. `make get_fastq`
3. `make do_align`
4. `make do_vcf`
5. `make do_cnv`
6. `make do_clean` when you want to remove intermediate files

## Configuration

The main variables are defined near the top of the Makefile:

- `FASTA_URL`: reference genome download URL
- `GFF_URL`: annotation download URL
- `GENOME`: base name used for reference and output files
- `FASTA`: reference FASTA path in `01_refs/`
- `GFF`: annotation GFF path in `01_refs/`
- `SRR`: SRA run accession for the sample to fetch
- `LIMIT`: number of reads to download with `fastq-dump`
- `R1`, `R2`: paired FASTQ files in `02_fastq/`
- `BAM_UNSORTED`, `BAM`, `SAM`: alignment outputs in `03_bam/`
- `WINDOW_SIZE`: window size used for CNV summarization
- `WINDOWS`, `CNV_DEPTH`, `CNV_NORM`: CNV outputs in `04_cnv/`
- `PLOIDY`: ploidy used by the `bcftools` caller

You can override any of these on the command line. For example:

```bash
make SRR=SRR1972976 get_fastq
make SRR=SRR1972976 do_align
make WINDOW_SIZE=500 do_cnv
```

## Targets

### `help`
Print the current values of the main Makefile variables.

### `get_genome`
Download the Mayinga genome FASTA and annotation from NCBI, unpack them into
`01_refs/`, and build a `bwa` index for the reference FASTA.

### `get_fastq`
Download paired-end reads for the selected `SRR` accession with `fastq-dump`
and write them to `02_fastq/`.

### `do_align`
Align the paired reads against the reference, write the SAM file, convert it to
unsorted and sorted BAM files, index the sorted BAM, and report alignment
statistics with `samtools flagstat`.

### `do_vcf`
Call variants with the helper Makefile in `00_src/run/bcftools.mk` and write a
compressed VCF under `vcf/`.

### `do_cnv`
Create fixed-size genome windows, compute mean depth for each window, and write
both raw and normalized depth tables in `04_cnv/`.

### `do_clean`
Remove the downloaded reads, alignment outputs, and downloaded reference files.

## Outputs

After a successful run, the most important outputs are:

- `01_refs/ebola-mayinga.fasta` and its `bwa` index files
- `01_refs/ebola-mayinga_annotations.gff`
- `02_fastq/<SRR>_1.fastq` and `02_fastq/<SRR>_2.fastq`
- `03_bam/<SRR>-ebola-mayinga.sam`
- `03_bam/<SRR>-ebola-mayinga.bam`
- `03_bam/<SRR>-ebola-mayinga.bam.bai`
- `vcf/<SRR>-ebola-mayinga.vcf.gz` and `.tbi`
- `04_cnv/ebola-mayinga_1000bp_windows.bed`
- `04_cnv/<SRR>-ebola-mayinga_1000bp_depth.tsv`
- `04_cnv/<SRR>-ebola-mayinga_1000bp_normalized.tsv`

## Notes

- `make help` is the first target, so plain `make` prints the variable summary.
- `do_align` expects the reference and FASTQ files to exist first.
- The bundled `samples.csv` file lists the available SRR accessions and sample
  metadata for the dataset.