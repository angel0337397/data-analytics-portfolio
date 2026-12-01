# Hospital 30-Day Readmission Analysis

ISOM 454 — Data Science for Business, Spring 2026. Team: Zixuan Li and Chrissy Wang.

## Research objectives
Identify factors associated with 30-day readmission among diabetic inpatient encounters and compare predictive models at discharge.

## Data and methods
Diabetes 130-US Hospitals (1999–2008): 101,766 encounters; approximately 99,340 retained after preprocessing. The R Markdown analysis covers missing-data exclusions, medication-change and HbA1c features, logistic regression, autoencoder profiling, ridge regression, XGBoost, neural networks, SMOTE and threshold analysis.

## Reported results

| Model | Test ROC AUC |
|---|---:|
| Tuned XGBoost | 0.665 |
| Original XGBoost | 0.663 |
| Three-layer DNN | 0.649 |
| Logistic regression | 0.645 |
| Ridge regression | 0.645 |
| One-layer DNN | 0.645 |
| Four-layer DNN | 0.645 |

Exploratory threshold analysis increased sensitivity from 1.1% at 0.50 to 44.2% at 0.14, with reduced specificity. The autoencoder flagged 30 unusual test encounters, seven of which were readmitted.

## Source
[Analysis (R Markdown)](analysis.Rmd). The original local mapping-file dependency was replaced with the six discharge disposition codes documented in the course report. Install the R packages imported in the notebook and configure a compatible Keras/TensorFlow environment. The script retrieves the course dataset from its original hosted URL; no patient-level records are stored here. The revised script has not been rerun.

## Limitations
This is retrospective coursework, not a clinically validated tool. The original split is encounter-level rather than patient-disjoint; the threshold was selected on the test set, so its reported operating-point metrics are exploratory rather than independent validation. Autoencoder scaling was fitted before splitting, and its anomaly cutoff was estimated from test reconstruction errors. Future evaluation should use training-only preprocessing, patient-disjoint splits, validation-set tuning, calibration and external validation. Associations do not establish causal treatment effects.
