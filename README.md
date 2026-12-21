# Microbial diversity analysis: bovine mastitis metatranscriptome (Front. Vet. Sci. 2025)

![status](https://img.shields.io/badge/status-published%20analysis%20code-green)
![R](https://img.shields.io/badge/R-vegan%20%7C%20ggplot2-276DC3?logo=r)
![python](https://img.shields.io/badge/Jupyter-correlation-F37626?logo=jupyter&logoColor=white)

This repository holds the R scripts and figures for the microbial diversity part of a published metatranscriptomic study of bovine mastitis. The scripts compute alpha diversity (richness, Shannon, evenness), beta diversity / ordination (PCA, PCoA) and phylum- and genus-level relative abundance from taxon abundance tables. A Jupyter notebook covers the correlation analysis.

> **Paper:** Naveenprasath T., Ummat B. H., Tarique F., Chawade A., Kushwaha S. (2025). Metatranscriptome analysis to unveil the molecular signatures of transcriptionally active pathogens associated with bovine mastitis. *Frontiers in Veterinary Science* 12:1642351. https://doi.org/10.3389/fvets.2025.1642351

My contribution: the microbial diversity analysis (this repository). `[TODO: one line on what the upstream taxonomic profiling was and who ran it]`

---

## 1. Workflow

```
taxon abundance table (CSV, from upstream metatranscriptome profiling: not in this repo)
  ├─ ok_diversity_plot.R  → alpha diversity (richness, Shannon, evenness), beta diversity box plots
  ├─ ok_pcoA_plot.R       → PCoA (vegan distance + ape::pcoa)
  ├─ ok_pca_plot.R        → PCA
  ├─ ok_phylum_plot.R     → phylum relative abundance bar plot
  ├─ ok_genus_plot.R      → genus relative abundance plot
  └─ ok_correlation_script.ipynb → correlation analysis
                                      → plots/ (PNG, PDF, TIFF)
```

| Script | Input expected | Output |
|---|---|---|
| `ok_diversity_plot.R` | `nor_diversity_plot_data_cleaned.csv` (samples × taxa abundance) | `Alpha_Diversity_by_Sample`, `Beta_Diversity_by_Sample`, `Evenness_by_Sample`, `Shannon_Diversity_by_Sample`, `Richness_vs_Shannon` |
| `ok_genus_plot.R` | `genus_only.csv` | `Genus_Relative_Abundance22` |
| `ok_phylum_plot.R` | `[TODO: input file name]` | `Relative_Abundance_Barplot23` |
| `ok_pca_plot.R`, `ok_pcoA_plot.R` | `[TODO: input file names, distance metric used]` | PCA / PCoA plots `[TODO: not in plots/]` |
| `ok_correlation_script.ipynb` | `[TODO]` | `[TODO]` |

---

## 2. Repository structure

```
paper1-Microbial_diversity_analysis/
├── ok_diversity_plot.R  ok_pcoA_plot.R  ok_pca_plot.R  ok_phylum_plot.R  ok_genus_plot.R
├── ok_correlation_script.ipynb
└── plots/        PNG / PDF / TIFF figures
```

---

## 3. Requirements and usage

R packages: vegan, ggplot2, dplyr, tidyr, RColorBrewer, gridExtra, cowplot, ggpubr, reshape2, scales, viridis, ggrepel, ape, readr (`ok_diversity_plot.R` installs missing ones via `pacman`). `[TODO: R and package versions (sessionInfo)]`

```r
# place the input CSV next to the script (or edit csv_file at the top), then:
source("ok_diversity_plot.R")
```

---

## 4. Known limitations

- **Input tables are not included.** The scripts cannot be rerun from this repository alone. `[TODO: add the abundance tables or a link to the paper's supplementary data / SRA BioProject]`
- Some scripts call `install.packages()` unconditionally, and file names use a generic `ok_` prefix. They are kept unchanged so they match the published analysis.
- Statistical tests behind the diversity comparisons: `[TODO: state which test (e.g. Wilcoxon / PERMANOVA via vegan::adonis2) and grouping]`

---

## 5. Citation and license

Please cite the paper above. `[Verify the author list, volume and DOI against the journal page]`
Tools: vegan (Oksanen et al., R package) `[Verify version and citation]`, ape (Paradis & Schliep 2019, Bioinformatics) `[Verify]`, ggplot2 (Wickham 2016).
License: `[TODO: add a LICENSE file]`

---

*The previous version of this README is preserved verbatim in [`docs/README_previous.md`](docs/README_previous.md).*
