# The URL to the genome.
FASTA_URL=https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/848/505/GCF_000848505.1_ViralProj14703/GCF_000848505.1_ViralProj14703_genomic.fna.gz

# The URL to the annotation.
GFF_URL=https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/848/505/GCF_000848505.1_ViralProj14703/GCF_000848505.1_ViralProj14703_genomic.gff.gz

# The name of the genome
GENOME=ebola-mayinga
# The path to the genome fasta file	
FASTA=01_refs/$(GENOME).fasta
# the path to the genome annotation file
GFF=01_refs/$(GENOME)_annotations.gff
# The SRR ID of the sample to download
SRR=SRR1553425
# The name of the alignment BAM file and SAM file
BAM_UNSORTED=03_bam/$(SRR)-$(GENOME).unsorted.bam
BAM=03_bam/$(SRR)-$(GENOME).bam
SAM=03_bam/$(SRR)-$(GENOME).sam
# The number of reads to download from SRA
LIMIT=1000
# The path of the read files R1 and R2
R1=02_fastq/$(SRR)_1.fastq
R2=02_fastq/$(SRR)_2.fastq
# ploidy for bcftools call
PLOIDY=1

# Define CNV windows and depth files
WINDOW_SIZE=1000
GENOME_SIZES=01_refs/$(GENOME).sizes
WINDOWS=04_cnv/$(GENOME)_$(WINDOW_SIZE)bp_windows.bed
CNV_DEPTH=04_cnv/$(SRR)-$(GENOME)_$(WINDOW_SIZE)bp_depth.tsv
CNV_NORM=04_cnv/$(SRR)-$(GENOME)_$(WINDOW_SIZE)bp_normalized.tsv

# --------------------------------------
# ----- no change below this line ------
# --------------------------------------

help:
	@echo "GENOME=$(GENOME)"
	@echo "FASTA=$(FASTA)"
	@echo "GFF=$(GFF)"
	@echo "SRR=$(SRR)"
	@echo "R1=$(R1)"
	@echo "R2=$(R2)"
	@echo "BAM_UNSORTED=$(BAM_UNSORTED)"
	@echo "BAM=$(BAM)"
	@echo "LIMIT=$(LIMIT)"
	@echo "PLOIDY=$(PLOIDY)"
	@echo "WINDOW_SIZE=$(WINDOW_SIZE)"
	@echo "GENOME_SIZES=$(GENOME_SIZES)"
	
# make the refs directory that will hold the genome fasta and gff files, then download and unzip the genome fasta and gff files and index the genome fasta file with bwa index. The genome fasta and gff files will be saved in the refs directory.
get_genome: 
	mkdir -p 01_refs
	wget -O $(FASTA).gz $(FASTA_URL)
	wget -O $(GFF).gz $(GFF_URL)
	gunzip -f $(FASTA).gz
	gunzip -f $(GFF).gz
	bwa index $(FASTA)

# Download the reads from SRA, limit to LIMIT_reads, and split into R1 and R2 files and use the fastq-dump tool from the SRA toolkit to do this. The reads will be saved in the fastq directory.
get_fastq: 
	mkdir -p 02_fastq
	fastq-dump -X $(LIMIT) --outdir 02_fastq --split-files $(SRR)
#	fastq-dump -O 02_fastq -I --split-3 $(SRR) -X $(LIMIT)


# General notes about the alignment step:
# Logic: FASTQ → unsorted BAM → sorted BAM → BAM index
# The pipe | sends the SAM output from bwa mem directly into samtools view, so no .sam file is written.
# Advantages: cleaner and saves disk space.
# Disadvantage: slightly harder to inspect the raw SAM if something goes wrong.

# AI:
#align:
#	mkdir -p bam
#	bwa mem -t 4 ${GENOME_FASTA} ${R1_READS} ${R2_READS} | samtools view -bS - > ${BAM_UNSORTED}
#	samtools sort ${BAM_UNSORTED} -o ${BAM}.bam
#	samtools index ${BAM_UNSORTED}.bam

# AI_mod
 #align:
#	mkdir -p 03_bam
#	bwa mem -t 4 $(GENOME_FASTA) $(R1_READS) $(R2_READS) | samtools view -bS - > $(BAM_UNSORTED)
#	samtools sort -o $(BAM) $(BAM_UNSORTED)
#	samtools index $(BAM)

# Logic: FASTQ → SAM → unsorted BAM → sorted BAM → BAM index
# Advantages: easier to debug, keeps the SAM and unsorted BAM.
# Disadvantage: uses more disk space.

# Align the reads to the genome and generate SAM, BAM and sorted BAM
do_align: 02_fastq
	mkdir -p 03_bam
	bwa mem -t 4 $(FASTA) $(R1) $(R2) > $(SAM)
	samtools view -bS $(SAM) > $(BAM_UNSORTED)
	samtools sort -o $(BAM) $(BAM_UNSORTED)
	samtools index $(BAM)
	samtools flagstat $(BAM)


# Build the genome sizes file used by bedtools makewindows.
$(GENOME_SIZES): $(FASTA)
	samtools faidx $(FASTA)
	cut -f1,2 $(FASTA).fai > $(GENOME_SIZES)


# Genrate CNV windows and depth files. This will generate a BED file with windows of size WINDOW_SIZE across the genome, then calculate the mean depth in each window and save it to TSV files. The normalized depth will also be calculated and saved to another TSV file.
do_cnv: $(GENOME_SIZES)
	mkdir -p 04_cnv
	# Generate windows
	bedtools makewindows -g $(GENOME_SIZES) -w $(WINDOW_SIZE) > $(WINDOWS)
	# Calculate mean depth in each window and normalize across windows.
	bedtools coverage -a $(WINDOWS) -b $(BAM) -mean | awk -v depth="$(CNV_DEPTH)" -v norm="$(CNV_NORM)" 'BEGIN{OFS="\t"} {rows[NR]=$$0; mean_sum += $$NF} END {mean = mean_sum / NR; print "chrom", "start", "end", "mean_depth" > depth; print "chrom", "start", "end", "mean_depth", "normalized_depth" > norm; for (i = 1; i <= NR; i++) {split(rows[i], f, "\t"); print f[1], f[2], f[3], f[4] >> depth; print f[1], f[2], f[3], f[4], f[4] / mean >> norm}}'

# Generate a VCF file with bcftools call. This will call variants and generate a VCF file with the variants. The VCF file will be saved in the current directory.
do_vcf: 
	make -f 00_src/run/bcftools.mk \
    REF=$(FASTA) \
    BAM=$(BAM) \
    PLOIDY=$(PLOIDY) \
	run
# This would overwrite the vcf file if it exists
# run! run

# Remove intermediate files to save disk space. This is optional, but can be useful if you want to keep the final sorted BAM and its index, but don't need the unsorted BAM and SAM files.
do_clean:
	rm -rf 02_fastq 03_bam 01_refs

# Declare the phony targets, these are targets that do not correspond to actual files, but are just commands to run. This is important to avoid conflicts with files that may have the same name as the targets.
.PHONY: get_genome get_fastq do_align do_cnv do_vcf do_clean help