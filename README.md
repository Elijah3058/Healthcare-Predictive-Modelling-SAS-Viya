# Healthcare Data Analytics and Predictive Modelling (SAS Viya)

Modelling blood glucose levels and segmenting patients by metabolic risk, using 100,000 patient records in SAS Viya (SAS Visual Analytics and SAS Visual Statistics).

Course: *Visual Statistics for Managers* (23BBH-252), BBA (Honours) Business Analytics, Chandigarh University, 2025.

---

## Overview

This project looks at how demographic, clinical and behavioural factors relate to blood glucose levels and diabetes risk. It has two parts:

1. **Patient segmentation:** K-means clustering to group patients by age, BMI, HbA1c and blood glucose.
2. **Blood glucose modelling:** linear regression, a generalized linear model (GLM) and a generalized additive model (GAM) to find which factors predict blood glucose level, and how well.

All analysis was done in the SAS Viya point-and-click interface, so this repository contains output figures rather than code.

## Dataset

- **Size:** 100,000 patient records, 16 variables (15 features + 1 target)
- **Source:** Provided through the SAS Viya platform as part of the course (the data itself is not included in this repository)

| Category | Variables |
|---|---|
| Demographic | gender, age, location, race (one-hot encoded: African American, Asian, Caucasian, Hispanic, Other) |
| Clinical history | hypertension, heart_disease |
| Behavioural | smoking_history |
| Clinical measurements | bmi, hbA1c_level, blood_glucose_level |
| Target | diabetes (1 = diabetic, 0 = non-diabetic) |

## Methods

### 1. Cluster analysis
- K-means with **4 clusters** (default was 5), Forgy initialisation, range standardisation
- Inputs: age, BMI, HbA1c level, blood glucose level

### 2. Linear regression (target: blood_glucose_level)
- Backward variable selection
- Missing values handled with SAS "informative missingness" (mean imputation plus a missingness indicator for continuous variables)
- Diagnostics: fit summary, Cook's D influence plot, residual plot, assessment plot

### 3. Generalized linear model
- Normal distribution, identity link

### 4. Generalized additive model
- Gamma distribution (positive, skewed response), identity link
- Spline effects to allow non-linear relationships

## Key results

**Patient segments**

| Cluster | Profile | Interpretation |
|---|---|---|
| 1 | Mostly 60+, BMI 30–40, HbA1c 5.5–6.5, glucose ~140–180 | Older, pre-diabetic; high risk |
| 2 | Age 20–40, low BMI, normal HbA1c and glucose | Generally healthy; low risk |
| 3 | Age 30–70, HbA1c 6.5–8+, glucose ~180–240+ | Most serious metabolic profile |
| 4 | Mostly under 30, HbA1c 5.5–6.5, glucose ~120–160 | Young with early risk signs; prevention group |

**Blood glucose models**

- **Significant predictors:** HbA1c level (strongest), age, BMI, hypertension and heart disease
- **Influence check:** no single record had a large effect on the regression (all Cook's D < 0.002)
- **Model comparison (in-sample average squared error):**

| Model | ASE |
|---|---|
| Linear regression / GLM | ≈ 1,600 |
| GAM | ≈ 1,700 |

The GLM gave the lowest error. All models were less accurate at the extremes of the glucose range.

## Limitations

Looking back at this project with what I've since learned about model evaluation, there are clear weaknesses:

- **No held-out test set.** Every model was trained and evaluated on all 100,000 records, so the errors above are in-sample and probably too optimistic.
- **Data leakage in preprocessing.** Mean imputation and backward variable selection were both done on the full dataset. In a proper setup they would be fitted on training data only.
- **No subgroup analysis.** I did not check whether prediction error differed across age, sex or other patient groups.
- **No uncertainty estimates.** The error figures have no confidence intervals.
- **Single dataset.** There was no external validation on data from another source.

## What I would do differently

- Split the data into training, validation and test sets **before** any imputation, variable selection or tuning
- Report test-set error with confidence intervals (e.g. by bootstrapping)
- Break down performance by age group, sex and other relevant subgroups
- Validate on an independent dataset if one is available

## Repository contents

```
├── README.md
└── figures/
    ├── 01_cluster_diagram.png
    ├── 02_cluster_frequency.png
    ├── 03_linear_regression_fit_summary.png
    ├── 04_linear_regression_residuals.png
    ├── 05_glm_fit_summary.png
    ├── 06_glm_assessment.png
    └── 07_gam_assessment.png
```

## Tools

SAS Viya · SAS Visual Analytics · SAS Visual Statistics

## Author

**Tadiwanashe Elijah Gandanzara**
BBA (Honours) Business Analytics, Chandigarh University
[LinkedIn](https://linkedin.com/in/tadiwanashegandanzara) · [GitHub](https://github.com/Elijah3058)
