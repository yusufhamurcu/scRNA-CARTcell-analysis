# scRNA-seq Analysis of CAR-T Cell Therapy

[![R](https://img.shields.io/badge/R-4.x-blue)](https://www.r-project.org/)
[![Seurat](https://img.shields.io/badge/Seurat-5.x-green)](https://satijalab.org/seurat/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

End-to-end single-cell RNA-seq pipeline applied to a large-scale CAR-T cell therapy cohort. Starting from raw count matrices (~600,000 cells across 32 patients), the pipeline covers quality control, doublet removal, batch correction, clustering, cell type annotation, and CAR+ / CAR− cell discrimination.

**Dataset:** Haradhvala et al. (2022) — *Distinct cellular dynamics associated with response to CAR-T therapy*
**GEO:** [GSE197268](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE197268)
**Publication:** *Nature Medicine* — https://doi.org/10.1038/s41591-022-01959-0

---

## Dataset

- **32 patients** — axi-cel and tisa-cel, 600k+ cells at input
- **30 patients, +420k cells** retained after QC and doublet filtering
- **Responders vs non-responders** included
- **Multiple timepoints** — Baseline, Infusion, Day 7, Day 14

---

## Pipeline

```
Raw count matrices (GEO: GSE197268)
        │
        ▼
01  Data Loading & Preparation
    └─ BPCells on-disk matrix (handles 600k cells efficiently)
    └─ Sample metadata: product, response, pool
        │
        ▼
02  Quality Control & Doublet Removal
    └─ nFeature, nCount, mitochondrial gene filtering
    └─ scDblFinder (per-sample doublet detection)
    └─ ~420,000 cells retained
        │
        ▼
03  Normalization & Dimensionality Reduction
    └─ LogNormalize → FindVariableFeatures → ScaleData
    └─ PCA (30 dimensions)
        │
        ▼
04  Harmony Batch Correction & Clustering
    └─ Harmony integration (by sequencing pool)
    └─ UMAP embedding
    └─ FindClusters → 25 clusters
        │
        ▼
05  Cell Type Annotation
    └─ FindAllMarkers per cluster
    └─ CIPR-assisted annotation
    └─ 25 cell populations identified
        │
        ▼
06  CAR+ / CAR− Cell Analysis
    └─ Transgene detection (Yescarta, Kymriah)
    └─ CAR+ cell distribution across clusters and timepoints
```

---

## Cell Populations Identified

| Cluster | Label |
|---------|-------|
| 0 | Naive T |
| 1 | Monocyte |
| 2 | CD8+ Tem |
| 3 | T Active |
| 4 | NK T-like |
| 5 | Proliferating T |
| 6 | Proliferating T |
| 7 | CD16+ Monocyte |
| 8 | Treg |
| 9 | T Effector Memory |
| 10 | Monocyte |
| 11 | T Active |
| 12 | Monocyte |
| 13 | Monocyte |
| 14 | T Resting |
| 15 | Proliferating CAR-T |
| 16 | Monocyte |
| 17 | B Naive |
| 18 | Monocyte |
| 19 | Monocyte |
| 20 | Monocyte |
| 21 | T Central Memory |
| 22 | T Effector Memory |
| 23 | CD8+ Tem |
| 24 | CD4+ T Helper |

---

## Selected Results

### UMAP — Cell Type Annotation
![Cell type annotation](figures/clusters_anno.png)

### UMAP — Before Harmony Integration
![Before Harmony](figures/ID_before_harmony.png)

---

## Tools & Packages

| Tool | Purpose |
|------|---------|
| [Seurat v5](https://satijalab.org/seurat/) | Core scRNA-seq framework |
| [BPCells](https://bnprks.github.io/BPCells/) | On-disk matrix — memory-efficient processing |
| [Harmony](https://github.com/immunogenomics/harmony) | Batch correction by sequencing pool |
| [scDblFinder](https://bioconductor.org/packages/scDblFinder/) | Per-sample doublet detection |
| [CIPR](https://github.com/atakanekiz/CIPR-Package) | Cell type annotation reference |
| R 4.x | Analysis environment |

---

## Repository Structure

```
scRNA-CARTcell-analysis/
├── 01_preparation.rmd
├── 02_normalization_and_filtering.rmd
├── 03_harmony_integration.rmd
├── 04_cluster_annotiation.rmd
├── 05_t_cells.rmd
├── 06_trajectory_analysis.rmd
└── figures/
    ├── clusters.png
    ├── clusters_anno.png
    ├── dotplot.png
    └── ...
```

---

## Usage

```r
# Run notebooks sequentially in R/Positron:
# 1. 01_preparation.rmd         — data loading, metadata
# 2. 02_normalization...rmd     — QC, filtering, doublet removal
# 3. 03_harmony_integration.rmd — PCA, Harmony, UMAP
# 4. 04_cluster_annotiation.rmd — clustering, cell type annotation
# 5. 05_t_cells.rmd             — T cell subclustering
# 6. 06_trajectory_analysis.rmd — trajectory analysis
```

**Requirements:** R ≥ 4.3, Seurat ≥ 5.0, BPCells, harmony, scDblFinder, CIPR

---

## Reference

Haradhvala et al. (2022). Distinct cellular dynamics associated with response to CAR-T therapy for refractory B cell lymphoma. *Nature Medicine*. https://doi.org/10.1038/s41591-022-01959-0

---

## Author

Independent Bioinformatics Researcher
ORCID: [0009-0002-0088-2114](https://orcid.org/0009-0002-0088-2114)
Contact: [yusufhamurcu43@gmail.com]
