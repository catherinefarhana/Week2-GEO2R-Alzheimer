# Week2-GEO2R-Alzheimer
Week 2 assignment: Differential Expression Analysis using GEO2R on GSE5281 (Alzheimer brain dataset).
# Differential Gene Expression Analysis of GSE5281 (Alzheimer vs Control)

## Overview

This project contains differential gene expression (DEG) analysis using the GEO dataset **GSE5281**, comparing brain samples from Alzheimer's disease patients and healthy controls.

The analysis was performed using GEO2R, which applies the limma statistical method with Benjamini-Hochberg correction.

This project is part of the Week 2 Bioinformatics assignment.

---

## Dataset Information

* Dataset ID: GSE5281
* Source: NCBI Gene Expression Omnibus (GEO)
* Platform: Microarray
* Organism: Homo sapiens
* Conditions:

  * Alzheimer’s disease samples
  * Healthy control samples

---

## Analysis Method

Differential expression analysis was performed using:

* Tool: GEO2R
* Statistical method: limma (Linear Models for Microarray Data)
* Multiple testing correction: Benjamini-Hochberg (FDR)
* Significance criteria:

  * Adjusted p-value < 0.05

---

## Results Summary

Total genes analyzed: 17,042

Significant genes identified:

* Up-regulated genes: 1,742
* Down-regulated genes: 1,499

These results indicate major transcriptomic differences between Alzheimer’s and control brain samples.

---

## Files in this Repository

* `Week2_GSE5281_Alzheimer_DEG_Report_FINAL.pdf`
  → Full analysis report

* `GSE5281.top.table.tsv`
  → Differential expression results from GEO2R

---

## Biological Interpretation

Up-regulated genes may reflect neuroinflammation and stress response.

Down-regulated genes may reflect neuronal dysfunction and synaptic loss, which are key features of Alzheimer's disease.

---

## Author

Name: [Your Name]
Course: Bioinformatics
Assignment: Week 2 DEG Analysis
Year: 2026

---

## Tools Used

* NCBI GEO
* GEO2R
* limma
* Microsoft Word / PDF

---

## License

This project is for educational purposes.
