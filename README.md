# Exploratory Data Analysis in R

Graphical and statistical analysis of four datasets, written in **R** and **Quarto**
as part of STAT3102 (Graphics, Multivariate Methods and Data Mining) at
Macquarie University.

📄 **[View the full report](https://YOUR-USERNAME.github.io/stat3102-week4-eda/analysis.html)**

## What's inside

| Dataset | Methods | Key finding |
|---|---|---|
| Brain & body weight of 62 mammals | Log transformation, linear regression, residual diagnostics | Log model fits far better (R² = 0.92); primates have ~3× the expected brain size |
| Palmer penguins | Univariate & pairwise EDA, missing-data checks, grouped regression | Species drives most variation; bill measurements show Simpson's paradox |
| Anorexia treatments | Boxplots, parallel line & mean profile plots, one-way ANOVA, Tukey HSD | Family therapy led to significantly more weight gain than control (p = 0.005) |
| Titanic passengers | Mosaic (marimekko) plots | Sex and class strongly predicted survival (73% of women vs 21% of men) |

## Tools
R · Quarto · tidyverse · ggplot2 · GGally · marimekko · palmerpenguins

## How to run
1. Clone this repository and open `stat3102-week4-eda.Rproj` in RStudio.
2. Install packages:
   `install.packages(c("tidyverse", "palmerpenguins", "GGally", "marimekko"))`
3. Open `analysis.qmd` and click **Render**.

## Project structure
    ├── analysis.qmd      # Quarto source code
    ├── analysis.html     # Rendered report
    ├── data/             # brains.csv, ANOREXIA.csv, titanic.csv
    └── README.md

## Data sources
Daly et al. (1995) *Elements of Statistics*; Hand et al. (1994) *A Handbook of
Small Data Sets*; Horst et al. (2020) *palmerpenguins*; Titanic passenger data.
