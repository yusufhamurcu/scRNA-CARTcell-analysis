# scRNAseq-CART-Analysis

Single-cell RNA sequencing analysis of CAR-T therapy dataset 
from Haradhvala et al. (Nature Medicine, 2022).

## Overview
Analysis of 600,000+ peripheral blood mononuclear cells (PBMCs) 
collected from 32 patients treated with CD19-targeting CAR-T therapy 
(axi-cel or tisa-cel) at multiple timepoints.

## Workflow
- Quality control and filtering (mitochondrial gene threshold)
- Normalization and feature selection
- Dimensionality reduction (PCA)
- Batch effect correction (Harmony)
- Clustering and UMAP visualization
- Cell type annotation (CIPR)

## Tools & Packages
- R / Seurat
- Harmony
- BPCells
- CIPR

## Data Source
Haradhvala et al. (2022). Distinct cellular dynamics associated 
with response to CAR-T therapy for refractory B cell lymphoma. 
Nature Medicine. https://doi.org/10.1038/s41591-022-01959-0