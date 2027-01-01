# Mitogenome Assembly & Annotation of *Hermetia illucens*
Workflow notes, scripts, and visualizations for *H. illucens* mitogenome annotation.

**Status:** Manuscript in preparation  

## Overview
This repository documents the computational workflow used to assemble, annotate, and analyze the mitochondrial genome of *H. illucens*, focusing on comparative mitogenomics.

## 📊 Workflow Mitogenome
<p align="center">
  <img src="./workflow-mitogenome.png" alt="Mitogenome Analysis Workflow" width="800">
</p>

## 🛠️ Bioinformatics Tools

1. **Quality Control Reads:** Instrument-generated — Read QC is the process of checking and filtering raw sequencing data to ensure that only accurate, high-quality DNA reads are used for downstream analysis.
   - **Phred Quality Score:** Min ≥ Q20 (99% accuracy) for long-read sequencing (PacBio/ONT), or ≥ Q30 (99.9% accuracy) for short-read (Illumina)
   - **Adapter Contamination:** 0% (or < 1%, completely trimmed)
   - **GC Content:** Organism-dependent (%)
   - **Read Length:** Depends on sequencing platform specifications (typically > 10,000 bp for long-read)

2. **Data Preparation:** SAMtools (via Bash Terminal) — Convert files to compressed `FASTQ.gz` format to meet the input requirements of downstream *de novo* assembly tools while reducing file size for faster upload and storage efficiency.

```bash
# Convert BAM to compressed FASTQ.gz (replace filenames with your own)
samtools fastq -@ 4 input.bam | gzip > output.fastq.gz
```

3. **Genome Assembly & Annotation:** MitoHiFi via UseGalaxy — Assemble the compressed `FASTQ.gz` reads *de novo* into a complete circular mitochondrial genome and automatically annotate its functional genes.

```text
~ MitoHiFi
Input Files:
1. Sample reads (.fastq.gz)
2. Reference genome assembly sequence (.fasta)
3. Annotation reference genome assembly (.gb)

Adjust:
- Input mode: assembled contigs & scaffolds / reads
- Choose between animal or plant
- Genetic code
```

4. **Quality Control Genome Assembly:** QUAST via UseGalaxy — Assess the completeness, structural integrity, and accuracy of the assembled mitochondrial genome to confirm that it forms a clean, circular, contamination-free mitogenome.

```text
~ QUAST
Input File: Complete assembly sequence (.fasta) from MitoHiFi
```

5. **D-loop Homology Search:** BLASTn — Identify and confirm the boundaries of the non-coding D-loop (control region) within the assembled mitogenome by aligning it against closely related reference sequences.

```text
~ Steps BLASTn
1. Combine the closely related reference D-loop sequence with the complete assembled mitogenome sequence (our sample) into a single .fasta file.
2. Run BLASTn to align the sequences.
3. Record the D-loop coordinates based on the overlapping alignment region.
```

6. **Annotation Curation:** SnapGene — Manually inspect, refine, and validate automated gene annotations.

```text
~ SnapGene
Select D-loop sequence coordinates -> Right Click -> Add Feature -> Fill Name, Type & Range -> Save full annotation as GenBank (.gb)
```

7. **Visualization:** OGDRAW via CHLOROBOX — Generate a circular map of the curated mitochondrial genome to visually represent gene organization, feature orientations, and key structural elements (such as the D-loop).

```text
~ OGDRAW
Input File: Full annotation file (.gb)
```

- **Keywords:** *Hermetia illucens*, mitogenome, mtDNA, genome, assembly, pipeline, bioinformatics

---

Hope this helps you survive the bioinformatics rabbit hole. You've got this!  
:)
