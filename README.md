# FA8 — Regression Diagnostics and Multicollinearity

This repository contains the reproducible analysis for **APM1205 Formative Assessment 8**.

## Files

- `FA8_Regression_Diagnostics.Rmd` — complete R Markdown analysis, code, plots, tables, and interpretation prompts.
- `data/` — place the UCI Excel dataset here if you prefer not to download it during knitting. The expected filename is `Concrete_Data.xls`.
- `README.md` — project and reproduction instructions.
- `.gitignore` — excludes temporary R and rendered files.

## Model carried over from FA7

The FA7 report identifies the minimum-BIC model as:

`strength ~ cement + blast_furnace_slag + fly_ash + water + age`

FA8 refits this exact five-predictor specification using the complete Concrete Compressive Strength dataset. It does not repeat all-subsets regression or Bayesian Model Averaging.

## Dataset

Concrete Compressive Strength dataset, UCI Machine Learning Repository, dataset 165:

https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

The R Markdown file automatically downloads the original Excel dataset if `data/Concrete_Data.xls` is not present. If you download it manually, save it at that exact path.

## Requirements

R and RStudio are recommended. Install the required packages once:

```r
install.packages(c(
  "rmarkdown", "knitr", "readxl", "ggplot2", "dplyr",
  "car", "lmtest", "sandwich", "tidyr"
))
```

`tidyr` is used for reshaping the DFBETAS diagnostic table.

## Run the analysis

Open `FA8_Regression_Diagnostics.Rmd` in RStudio, then select **Knit** to render HTML or PDF.

You can also render HTML from the R console:

```r
rmarkdown::render("FA8_Regression_Diagnostics.Rmd", output_format = "html_document")
```

To render PDF, a LaTeX distribution must be installed:

```r
rmarkdown::render("FA8_Regression_Diagnostics.Rmd", output_format = "pdf_document")
```

The report downloads the dataset if it is not already in `data/`. Internet access is therefore needed on the first run unless the Excel file is supplied locally.

## Important interpretation reminder

Diagnostic cutoffs are screening guidelines, not automatic deletion rules. Investigate flagged observations and retain them unless a defensible data-quality or subject-matter reason supports exclusion. Fill in the final discussion using the actual plots and statistical output produced when the R Markdown file is run.
