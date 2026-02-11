# ProMeta-BC

ProMeta-BC is a multi-omics analysis framework for breast cancer, integrating proteomics, metabolomics, pathway enrichment, and machine-learning–based modeling.  
This repository contains analysis scripts, processed data, and figure-generation code used for systematic data analysis and visualization.

The directory is organized in a **figure-centric structure**, corresponding to main figures (Figure 1–7) and supplementary figures (Figure S1–S14).

---

## Repository Structure

```text
.
├── Figure1/ – Figure7/  # Main figures
├── FigureS1/ – FigureS14/  # Supplementary figures
├── Clinical*.csv  # Clinical metadata (by cohort)
├── pro_coh*.csv  # Proteomics data
├── Meta_coh*.csv  # Metabolomics data
├── pathway_*.csv  # Pathway enrichment results
├── *.R  # R scripts for analysis and plotting
├── *.py  # Python scripts for data processing
└── README.md

Each figure directory typically contains analysis scripts (`Fig*.R`, `Fig*.py`) and exported figure files (`Figure*.png`).
```

---

## Data Overview

- **Clinical data**  
  Anonymized clinical variables including molecular subtype and outcome information.

- **Proteomics data**  
  Processed protein expression matrices for multiple cohorts.

- **Metabolomics data**  
  Processed metabolite abundance matrices.

Raw omics data are not included.

---

## Figure Summary

- **Figure 1–7**  
  Cohort overview, differential analysis, pathway enrichment, and machine learning–based modeling.

- **Figure S1–S14**  
  Extended analyses and supplementary visualizations.

---

## Software Requirements

### R
- R ≥ 4.2  
- Commonly used packages: `tidyverse`, `ggplot2`, `ComplexHeatmap`, `limma`, `clusterProfiler`, `mfuzz`

### Python
- Python ≥ 3.9  
- Packages: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`

Use of a conda environment is recommended.

---

## Usage

Clone the repository and navigate to the relevant figure directory.  
Run the corresponding R or Python scripts to reproduce figures.

---

## Contact

**Yimeng Wang**  
GitHub: https://github.com/Yimeng-Wang


## Citation

If you use this code or repository structure, please cite:

> Zhang W. et al. Multi-omics integration reveals molecular signatures associated with breast cancer progression.


