# Alzheimer's Biomarkers: Logistic Regression Case Study

**Question:** Which spinal fluid proteins, along with APOE genotype, age and sex, best predict clinical impairment, and does genotype still help once the proteins are known?

**Group project** for STAT 301 at the University of British Columbia, December 2026, by Adrian Santoso, Carlton Subrata, Kashish Joshipura and Tianhao Chu (Group 27).

**Tools:** R (tidyverse, glmnet, pROC, caret)

Read the full report: [Group27_Final_Report.ipynb](Group27_Final_Report.ipynb)

## The short answer

LASSO logistic regression kept 17 of 130 candidate predictors: 16 proteins and sex. On 101 participants the model had not seen, it reached an **AUC of 0.86** (95% CI 0.78 to 0.94).

Total tau was by far the strongest predictor. **Genotype and age were not selected**, so they added little once the proteins were in the model. That does not mean they are unrelated to impairment.

![Predictors selected by LASSO](figures/2_selected_predictors.png)

## Results on the test set

| | Actually control | Actually impaired |
|---|---|---|
| **Predicted control** | 66 | 9 |
| **Predicted impaired** | 7 | 19 |

| Metric | Value |
|---|---|
| AUC | 0.860 |
| Accuracy | 0.842 |
| Sensitivity | 0.679 |
| Specificity | 0.904 |

The confusion matrix uses a 0.5 cutoff. Always predicting "control" would already be about 73% accurate, which is why the report judges the model on AUC.

![ROC curve on the test set](figures/3_roc_curve.png)

## Method

1. Recoded APOE genotype as the number of E4 alleles, because some genotypes had as few as two people.
2. Split the 333 participants 70/30 into training and test sets, stratified by class.
3. Chose the LASSO penalty by 10-fold cross-validation on the training set, using the one-standard-error rule for a simpler model.
4. Evaluated the final model once on the test set.

## Limits

- The model is not ready for diagnosis. It missed 9 of the 28 impaired participants in the test set.
- With so few impaired participants, the AUC is not very precise.
- Participants were volunteers from one research centre, so the results may not carry over to other groups.
- The selected variables are predictors, not causes.

## Data

`AD_biomarkers_tbl_df.csv` has 333 participants and 131 variables, plus a row index. It comes from the R package NeuroDataSets, through [Rdatasets](https://vincentarelbundock.github.io/Rdatasets/). The notebook reads it from Rdatasets directly.

The original study is Craig-Schapiro et al. (2011), [*Multiplexed immunoassay panel identifies novel CSF biomarkers for Alzheimer's disease diagnosis and prognosis*](https://doi.org/10.1371/journal.pone.0018850), PLoS ONE 6(4), e18850.
