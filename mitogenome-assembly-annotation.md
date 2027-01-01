# Mitogenome Assembly & Annotation of *Hermetia illucens*
Workflow notes, scripts, and visualizations for *H. illucens* mitogenome annotation

**Status:** Manuscript in preparation  

## Overview
This repository documents the computational workflow used to assemble, annotate, and analyze the mitochondrial genome of *H. illucens*, focusing on comparative mitogenomics.

## 🛠️ Tools Pipeline Bioinformatics
1. **Quality Control Reads:** instrument-generated
2. **Prepartion Data:** Samtools
3. **Genome Assembly & Annotation:** MitoHiFi via Galaxy
4. **Quality Control Genome Assembly:** QUAST via Galaxy
5. **Annotation Curation:** SnapGene
6. **Visualization:** OGDRAW via CHLOROBOX

## 📊 Workflow Mitogenome
<p align="center">
  <img src="./workflow-mitogenome.png" alt="Mitogenome Analysis Workflow" width="800">
</p>

## 📂 Repository Structure
- `scripts/` — R scripts, Bash/Zsh commands, and UseGalaxy workflow notes
- `results/figures/` — Generated plots and mitogenome visualization figures
- `results/tables/` — Summary tables (e.g., gene features, codon usage)
- `data/` — Data sources and metadata *(raw sequencing reads are excluded)*

## 🧬 Key Results
<!-- Hapus tanda komentar ini setelah kamu upload gambar ke results/figures/ -->
![Mitogenome Map](results/figures/nama-file-gambar-1.png)
*Figure 1: Circular map / structural overview of the H. illucens mitochondrial genome.*

![Summary Plot](results/figures/nama-file-gambar-2.png)
*Figure 2: [Deskripsi singkat gambar kedua, misal: Phylogenetic placement / RSCU / codon usage].*

- **Key finding 1:** [Ringkasan singkat temuan biologis]
- **Key finding 2:** [Ringkasan singkat temuan biologis]
