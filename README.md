# 🧬 Chromosome‑Specific Read Extraction Pipeline  
This document describes how to extract reads mapping specifically to **R9 (Raphanus)** and **C09 (B. napus)** chromosomes, convert them to FASTQ, and prepare them for downstream assembly or primer design.

---

# 🌱 Part 1 — Extracting Reads Mapping to *Raphanus* Chromosome R9

## 📌 1. Extract R9 Chromosome FASTA

```bash
REF_RAPH=/home/mahmoudi/Bigdata/computing/Shima/shalom/raphanus_reference/GCF_000801105.2_ASM80110v3_genomic.fna

samtools faidx "$REF_RAPH" NC_079519.1 > R9.chromosome.fa

# Check
head R9.chromosome.fa
```

---

## 📌 2. Extract Reads Mapping to R9

### 2.1 Create an R9‑only BAM

```bash
samtools index -@ 20 results/uniq_aln_raphanus.bam

samtools view -b results/uniq_aln_raphanus.bam NC_079519.1 \
  > results/uniq_aln_raphanus_R9.bam

samtools index -@ 20 results/uniq_aln_raphanus_R9.bam
```

---

### 2.2 Convert R9 BAM → Paired FASTQ

```bash
samtools fastq -@ 20 \
  -1 R9_reads_R1.fastq.gz \
  -2 R9_reads_R2.fastq.gz \
  -0 /dev/null -s /dev/null -n \
  results/uniq_aln_raphanus_R9.bam
```

---

### 📌 Quick Read Count Check

```bash
zcat R9_reads_R1.fastq.gz | echo $((`wc -l`/4))
zcat R9_reads_R2.fastq.gz | echo $((`wc -l`/4))
```

---

### 📌 Downstream Step (External)

- Import **R9.chromosome.fa** as reference  
- Import **R9_reads_R1.fastq.gz / R9_reads_R2.fastq.gz**  
- Map or assemble in Geneious (or locally)  
- Design primers on contigs/consensus  

---

# 🌿 Part 2 — Extracting Reads Mapping to *B. napus* Chromosome C09

## 📌 1. Set Inputs

```bash
BNAPUS_BAM=result_bnapus_alignment/unique_Bnapus_aligned.bam
REF_BNAPUS=/home/mahmoudi/Bigdata/computing/Shima/shalom/b_napus_ref/BnapusDarmor-bzh_chromosomes.fasta
```

---

## 📌 2. Export C09 Chromosome FASTA

```bash
CONTIG_C09="C09"

samtools faidx "$REF_BNAPUS" "$CONTIG_C09" > C09.chromosome.fa

# Check
head C09.chromosome.fa
```

---

## 📌 3. Extract Reads Mapping to C09

### 3.1 Create a C09‑only BAM

```bash
samtools view -b "$BNAPUS_BAM" "$CONTIG_C09" > unique_Bnapus_C09.bam
samtools index -@ 20 unique_Bnapus_C09.bam
```

---

### 3.2 Convert C09 BAM → Paired FASTQ

```bash
samtools fastq -@ 20 \
  -1 C09_reads_R1.fastq.gz \
  -2 C09_reads_R2.fastq.gz \
  -0 /dev/null -s /dev/null -n \
  unique_Bnapus_C09.bam
```

---

### 📌 Quick Read Count Check

```bash
zcat C09_reads_R1.fastq.gz | wc -l
zcat C09_reads_R2.fastq.gz | wc -l
```

---
