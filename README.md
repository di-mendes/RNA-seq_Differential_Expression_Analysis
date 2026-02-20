# RNA-seq_Differential_Expression_Analysis
PROJECT: RNA-seq Differential Expression Analysis


## Overview

RNA sequencing (RNA-seq) is a high-throughput technique used to measure gene expression across the entire transcriptome. It captures and sequences RNA molecules from biological samples, allowing us to quantify how active each gene is under specific conditions.

This project performs a complete **RNA-seq differential expression analysis** to identify genes and biological pathways that change significantly between two experimental conditions (e.g., Control vs Treatment).

The analysis begins with raw sequencing reads and proceeds through quality control, alignment, quantification, statistical modeling, and functional interpretation.


## Biological Question

**Which genes are significantly upregulated or downregulated between Condition A and Condition B, and what biological processes are associated with these changes?**

Differential expression analysis statistically evaluates whether observed differences in gene expression represent true biological changes rather than random variation.


## What is Differential Expression?

For each gene, we evaluate:

- How much does its expression change between conditions?
- Is this change statistically significant?

Each gene receives:

- **log2 Fold Change (log2FC)** — magnitude and direction of change  
- **p-value** — statistical significance  
- **Adjusted p-value (FDR)** — corrected for multiple testing  

Genes with FDR < 0.05 are considered significantly differentially expressed.


## Data Types Used in This Project

### 1. Raw Sequencing Data
- **Format:** FASTQ  
- Contains millions of short RNA-derived sequence reads with quality scores.

### 2. Aligned Reads
- **Format:** BAM  
- Reads mapped to a reference genome (e.g., GRCh38).

### 3. Gene Count Matrix
- Tabular file with genes as rows and samples as columns  
- Contains raw read counts per gene

### 4. Differential Expression Results
- Table containing:
  - Gene ID
  - log2 Fold Change
  - p-value
  - Adjusted p-value (FDR)


## Workflow Summary

1. Quality Control (FastQC, MultiQC)  
2. Read Alignment to Reference Genome (STAR or HISAT2)  
3. Gene-Level Quantification (featureCounts)  
4. Differential Expression Analysis (DESeq2)  
5. Visualization (PCA, Volcano Plot, Heatmap)  
6. Functional Enrichment Analysis (GO / Pathway Analysis)  


## Methods

### Quality Control
Raw FASTQ files were assessed using FastQC. MultiQC aggregated reports across samples to ensure sequencing quality and consistency.

### Alignment
Reads were aligned to the human reference genome. Alignment statistics were evaluated to confirm high mapping rates.

### Quantification
featureCounts was used to generate a gene-level count matrix from aligned reads.

### Differential Expression
DESeq2 was used to:
- Normalize count data  
- Estimate dispersion  
- Fit negative binomial models  
- Perform hypothesis testing  
- Correct for multiple comparisons using Benjamini–Hochberg FDR  

### Visualization

- Principal Component Analysis (PCA) to assess clustering  
- Volcano plot to visualize significantly altered genes  
- Heatmap of top differentially expressed genes  

### Functional Enrichment

Significantly differentially expressed genes were analyzed for enrichment in Gene Ontology (GO) terms and biological pathways.


## Key Results

- Clear separation between experimental conditions observed in PCA.
- Multiple genes identified as significantly upregulated and downregulated (FDR < 0.05).
- Enrichment analysis revealed biologically relevant pathways associated with the experimental condition.


## Reproducibility

The pipeline is fully reproducible using Nextflow

Run the workflow with:

nextflow run main.nf -profile standard \
  -with-report report.html \
  -with-trace trace.txt \
  -with-timeline timeline.html \
  -with-dag flowchart.png
