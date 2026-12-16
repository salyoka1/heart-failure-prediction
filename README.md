# Heart Failure Outcome Prediction in R

**Sally Badr | UT Dallas | Original coursework: April 2024**

This project explores clinical features associated with observed mortality among 299 patients with heart failure, and compares logistic regression, decision tree, and random forest models.

## Project overview

- Audit missing values and numerical outliers; retain plausible observations.
- Summarize numerical and categorical variables and visualize clinical distributions.
- Explore Pearson correlations and fit logistic regression with coefficient confidence intervals.
- Compare models based on age, serum creatinine and ejection fraction.
- Evaluate with confusion matrices, ROC AUC, sensitivity, specificity and balanced accuracy.

## Repository structure

- `heart_failure_analysis.Rmd` – documented portfolio revision of the 2024 work.
- `archive/stat_project_2024.Rmd` – supplied historical source, only personal local data path changed. Contains the original R Markdown template text and errors; keep for provenance, not as the recommended execution entry point.
- `data/README.md` – instructions to obtain the data, without uploading patient records here.

## Data and setup

Retrieve Heart Failure Clinical Records (299 observations; 12 predictors plus a binary outcome) from the [UCI dataset ZIP](https://archive.ics.uci.edu/static/public/519/heart+failure+clinical+records.zip), as cited in the original project proposal. Extract `heart_failure_clinical_records_dataset.csv` into `data/`. No dataset is bundled.

In RStudio, open the repository and run:

```r
install.packages(c("rmarkdown", "knitr", "ggplot2", "caret", "pROC", "rpart",
                   "rpart.plot", "randomForest"))
rmarkdown::render("heart_failure_analysis.Rmd")
```

Or open the R Markdown file and select **Knit**. It creates an HTML report. Run from the repository root. PDF generation is optional and requires a TeX installation.

## Methods and limitations

The portfolio revision keeps the original project's three clinical predictors and methods. It separates a stratified 70/30 train/test split, uses only training observations to choose the optional logistic Youden threshold, and evaluates every model on the same test patients. The original 2024 analysis examined the whole dataset to choose these features, so the held-out analysis is a retrospective methodological illustration, not independent confirmation of feature selection. The follow-up duration is not used as a baseline predictor. The binary outcome was observed over variable follow-up, and censoring is not handled; this is not a fixed-horizon survival model. Data are small and from a specific cohort, so external validation and calibration are necessary. No clinical use is intended.

## Provenance

The archival original and PDF were supplied by Sally Badr. The revised notebook is AI-assisted refactoring and methodology improvement done in December 2026, not a claim that the improved workflow or new metrics were part of the April 2024 submission. No results from the revised notebook are claimed here: R was not available during preparation, and full execution is pending. The author should run the notebook, verify outputs, and confirm permission to share coursework before publishing.

## References from the original proposal

- Ahmad et al. (2017), *Survival analysis of heart failure patients: A case study*, PLOS ONE 12(7), e0181001. https://doi.org/10.1371/journal.pone.0181001
- UCI Machine Learning Repository, Heart Failure Clinical Records dataset (download link above).
