# Mitogenome Assembly & Annotation of *Hermetia illucens*
Workflow notes, scripts, and visualizations only for *H. illucens* mitogenome annotation

**Status:** Manuscript in preparation  

## Overview
This repository documents the computational workflow used to assemble, annotate, and analyze the mitochondrial genome of *H. illucens*, focusing on comparative mitogenomics.

## 🗒️ Description Workflow

## 📊 Workflow Mitogenome
<p align="center">
  <img src="./workflow-mitogenome.png" alt="Mitogenome Analysis Workflow" width="800">
</p>

## 🛠️ Tools Bioinformatics
1. **Quality Control Reads:** instrument-generated -- Read QC is the process of checking and filtering raw sequencing data to ensure that only accurate, error-free DNA reads are used for downstream analysis.
- **Phred Quality Score** : Min ≥ Q20 (99% accuracy) for long-read sequencing (PacBio/ONT), or ≥ Q30 (99.9% accuracy) for short-read (Illumina)
- **Adapter Contamination** : 0% (or < 1%, completely trimmed)
- **GC Content** : Organism-dependent (%)
- **Read Length** : Depends on sequencing platform specifications (typically > 10,000 bp for long-read)
   
2. **Prepartion Data:** Samtools (via Bash Terminal) -- Convert files to compressed FASTQ.gz format to meet the input requirements of downstream de novo assembly tools while reducing file size for faster upload and storage efficiency


**Bash**
Convert BAM to compressed FASTQ.gz (replace [file name] with your own)
```
samtools fastq -@ 4 [file name input].bam | gzip > [file name output].fastq.gz
```

3. **Genome Assembly & Annotation:** MitoHiFi via Galaxy -- Assemble the compressed FASTQ.gz reads de novo into a complete circular mitochondrial genome and automatically annotate its functional genes

**MitoHiFi**
'''
Input File
1. Reads sample format (fastq.gz)
2. sequence reference genome assembly format (.fasta) 
3. annotationreference genome assembly format (.gb)

Adjust
- Input mode : assembled contigs & scaffold/reads
- Choose between animal or plant
- Genetic code
```

4. **Quality Control Genome Assembly:** QUAST via Galaxy -- Assess the completeness, structural integrity, and accuracy of the assembled mitochondrial genome to confirm that it forms a clean, circular, contamination-free

 ```
 ### QUAST
 Input File : complete assembly sequence format (.fasta) from MitoHiFi
 
5. **D-loop Homology Search** : BLASTn -- Identify and confirm the boundaries of the non-coding D-loop (control region) within the assembled mitogenome by aligning it against closely related reference sequences

```
### Steps BLASTn
1. Combine the closely related reference D-loop sequence with the complete assembled mitogenome sequence (our sample) into a single `.fasta` file.
2. Run **BLASTn** to align the sequences.
3. Record the D-loop coordinates based on the overlapping alignment region.
```

6. **Annotation Curation:** SnapGene -- Manually inspect, refine, and validate automated gene annotations

```
### SnapGene 
Block coordinate sequence D-loop -> Righ Click --> Add Feature --> Fill Name, Type & Range --> Save
```

8. **Visualization:** OGDRAW via CHLOROBOX -- Generate a circular map of the curated mitochondrial genome to visually represent gene organization, feature orientations, and key structural elements (such as the D-loop).

## 📂 Repository Structure
- `scripts/` — R scripts, Bash/Zsh commands, and UseGalaxy workflow notes
- `results/figures/` — Generated plots and mitogenome visualization figures
- `results/tables/` — Summary tables (e.g., gene features, codon usage)
- `data/` — Data sources and metadata *(raw sequencing reads are excluded)*

- **Key Word:** *Hermetia illucens*, mitogenome, mtDNA, genome, assembly, pipeline, bioinformatics

Hope this helps you survive the bioinformatics rabbit hole. You've got this! 
:)
