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
1. **Quality Control Reads:** instrument-generated
    <u>Basic Knowledge:<u/> Read QC is the process of checking and filtering raw sequencing data to ensure that only accurate, error-free DNA reads are used for downstream                              analysis.
                            - **'Phred Quality Score'** - Min ≥ Q20 (99% accuracy) for long-read sequencing (PacBio/ONT), or ≥ Q30 (99.9% accuracy) for short-read (Illumina)
                            - **'Adapter Contamination'**- 0% (or < 1%, completely trimmed)
                            - **'GC Content'** - Organism-dependent
                            - **'Read Length'** - Depends on sequencing platform specifications (typically > 10,000 bp for long-read)
   
2. **Prepartion Data:** Samtools (via Bash Terminal)
   <u>Basic Knowledge:<u/> Convert files to compressed FASTQ.gz format to meet the input requirements of downstream de novo assembly tools while reducing file size for                                 faster upload and storage efficiency
   <u>Step by Step:<u/> 
3. **Genome Assembly & Annotation:** MitoHiFi via Galaxy
   <u>Basic Knowledge:<u/> Assemble the compressed FASTQ.gz reads de novo into a complete circular mitochondrial genome and automatically annotate its functional genes
   <u>Step by Step:<u/> 
   
4. **Quality Control Genome Assembly:** QUAST via Galaxy
   <u>Basic Knowledge:<u/> Assess the completeness, structural integrity, and accuracy of the assembled mitochondrial genome to confirm that it forms a clean, circular,                                contamination-free
   <u>Step by Step:<u/>
 
5. **D-loop Homology Search**
   <u>Basic Knowledge:<u/> Identify and confirm the boundaries of the non-coding D-loop (control region) within the assembled mitogenome by aligning it against closely                                 related reference sequences
   <u>Step by Step:<u/>
6. **Annotation Curation:** SnapGene
   <u>Basic Knowledge:<u/> Manually inspect, refine, and validate automated gene annotations
   <u>Step by Step:<u/>
7. **Visualization:** OGDRAW via CHLOROBOX
   <u>Basic Knowledge:<u/> Generate a circular map of the curated mitochondrial genome to visually represent gene organization, feature orientations, and key structural                                elements (such as the D-loop).
   <u>Step by Step:<u/>

## 📂 Repository Structure
- `scripts/` — R scripts, Bash/Zsh commands, and UseGalaxy workflow notes
- `results/figures/` — Generated plots and mitogenome visualization figures
- `results/tables/` — Summary tables (e.g., gene features, codon usage)
- `data/` — Data sources and metadata *(raw sequencing reads are excluded)*


- **Key Word:** *Hermetia illucens*, mitogenome, mtDNA, genome, assembly, pipeline, bioinformatics

Hope this helps you survive the bioinformatics rabbit hole. You've got this! 

