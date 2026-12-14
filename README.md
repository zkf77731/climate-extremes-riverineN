# Source data and code for the riverine nitrogen extremes study

This repository contains the source data and plotting code for the four main figures on how heatwaves and extreme rainfall affect riverine total nitrogen (TN) in China.

## Reproduce the figures

The figures were verified with Python 3.12. From the repository root, install the plotting dependencies and run

```bash
python -m pip install numpy pandas scipy matplotlib seaborn geopandas pillow openpyxl
python plot_main_figures.py
```

Keep the four Excel workbooks and `Figure_1_Boundaries.geojson` next to the plotting script. The script writes `Figure_1.png` through `Figure_4.png` to `figures/`. Install Arial to match the typography of the original panels that use it.

## Source data

| Figure | Workbook | Contents |
| --- | --- | --- |
| 1 | `Source_Data_Fig1.xlsx` | Station coordinates, concentration–discharge slopes and *P* values for the maps and Sankey diagram |
| 2 | `Source_Data_Fig2.xlsx` | Slopes by region and cropland group, PCA loadings and variance explained, and correlations with changes in slope |
| 3 | `Source_Data_Fig3.xlsx` | Station-mean TN load amplification ratios and Spearman correlations with watershed attributes |
| 4 | `Source_Data_Fig4.xlsx` | Standardized piecewise structural equation model coefficients and fit statistics for the bar charts in panels b and d |

`Figure_1_Boundaries.geojson` contains the vector boundaries used in Figure 1. The station coordinates are stored in the Figure 1 workbook.

For Figure 3, the boxplots use station means from the revised amplification dataset. The heatmaps use the archived amplification dataset that generated the corresponding manuscript panels.
