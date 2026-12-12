# Patterns Behind the Play: Mining Feature Bundles and Market Segments in the Steam Catalog

A data mining study that discovers which genre and feature tags co-occur in the Steam game catalog and whether those associations differ across numerically defined market segments.

## Overview

Game developers choosing which store features to ship (achievements, cloud saves, controller support, co-op modes) can only consult platform-wide statistics, which cannot distinguish whether a feature bundle marks one market segment or the whole catalog. This project answers that question using **association rule mining** and **clustering** on 143,003 Steam games.

### Pipeline

1. **Data Preparation** — Clean 239,664 Steam application records down to 143,003 game tag transactions (181 genre/category tags) and 107,937 numeric profiles (price, discount, achievements, RAM)
2. **Association Rule Mining** — Compare Apriori vs. FP-Growth at three support thresholds (0.01, 0.02, 0.05); prune taxonomy-driven rules from genuine cross-family design patterns
3. **Market Segmentation** — K-Means vs. Ward agglomerative clustering on log-transformed, z-scored numeric features; select k=6 via silhouette analysis
4. **Segment-Specific Mining** — Re-mine rules within each cluster and screen against the catalog baseline using four validity checks (threshold stability, triviality, falsifiability, actionability)

## Key Results

| Metric | Value |
|---|---|
| Games analyzed | 143,003 (transactions) / 107,937 (numeric) |
| Tags mined | 179 (after excluding 2 near-universal items) |
| Catalog rules (support 0.02) | 3,974 |
| K-Means clusters | 6 |
| Segment-specific candidate rules | 1,685 |
| Rules passing all validity checks | 17 |

- **Apriori vs. FP-Growth**: identical itemsets at every threshold; FP-Growth is ~6x faster at support=0.01, while Apriori is slightly faster at 0.05
- **46% of catalog rules** are taxonomy — they restate Steam's own tag definitions, not real design choices
- **678 strong cross-family rules** prove consistent across the whole catalog
- **16 of 17 segment-specific rules** lie in a heavily discounted, achievement-rich segment where Action + Adventure + RPG games cluster (segment lift 1.97 vs. catalog 0.95)

## Project Structure

```
├── steam_patterns_analysis.ipynb   # Full analysis notebook (runs on Google Colab)
├── report.pdf                      # IEEE-format research paper
├── presentation.pptx               # Project presentation slides
├── project_proposal.docx           # Original project proposal
├── references.bib                  # BibTeX references
└── README.md
```

## Tech Stack

- **Mining**: Python, mlxtend (Apriori, FP-Growth, TransactionEncoder), pandas
- **Clustering**: scikit-learn (K-Means, AgglomerativeClustering, StandardScaler, silhouette analysis)
- **Data**: Steam Dataset 2025 (Zenodo, CC BY 4.0) — 239,664 applications, 1.05M user reviews
- **Visualization**: matplotlib, seaborn
- **Environment**: Google Colab

## How to Run

1. Download the [Steam Dataset 2025](https://doi.org/10.5281/zenodo.17286923) (Accessibility CSV package)
2. Open `steam_patterns_analysis.ipynb` in Google Colab
3. Add the data folder shortcut to your Google Drive (see notebook Setup section for details)
4. Run all cells — full execution takes several minutes (Apriori at support=0.01 is the slowest step)

## Dataset

The [Steam Dataset 2025](https://doi.org/10.5281/zenodo.17286923) by D. Fountain (CC BY 4.0) covers 239,664 Steam applications released between 1997 and 2025. This project uses five tables: `applications.csv`, `genres.csv`, `categories.csv`, `application_genres.csv`, and `application_categories.csv`.

## Team

| Member | Contribution |
|---|---|
| Al-Anood Al-Yafeai | Data preparation and validity checks |
| Wahed Shaik | Association rule mining and catalog patterns |
| Mohammad Azar Niousheh | Clustering and algorithm comparison |
| Zahra Alwaili | Integration, segment-specific rule validation, and final results |

University of Doha for Science and Technology (UDST) — DSAI 4102: Applied Data Mining, Fall 2026
