# FairLens — Consumer Complaint NLP and Prioritization

FIN 499R: AI for Financial Modeling, Spring 2026. Team: Zixuan Li and Sylvie Hu.

## Objective
Compare structured and narrative-based models for predicting monetary relief in a 10,000-complaint CFPB course dataset, then explore review-cost assumptions and product-specific prioritization.

## Methods
- XGBoost structured baseline and regex-derived features.
- TF-IDF with 30-component PCA and pretrained sentence embeddings.
- SHAP interpretation, global and product-specific threshold optimization.
- Sensitivity analysis for hypothetical per-flag review costs.

## Mathematical approach
- Compare a 30-dimensional PCA-compressed TF-IDF representation with 384-dimensional pretrained sentence embeddings. PCA provides a low-dimensional linear representation; the course library performs the decomposition rather than a custom eigensolver.
- Evaluate feature representations using ROC AUC and explore decision thresholds under hypothetical review costs and intervention benefits. These operating points are exploratory and require independent validation.

## Reported results

| Feature representation | ROC AUC |
|---|---:|
| Structured baseline | 0.707 |
| Regex keywords | 0.724 |
| TF-IDF + PCA | 0.761 |
| Sentence embeddings | 0.762 |

Under the assignment's cost assumptions, adjusting the embeddings-model threshold from 0.50 to 0.37 increased simulated net value from $4,600 to $6,900. Product-specific strategies yielded a reported $15,100 across their evaluation subsets. Doubling the per-flag review cost reduced the global optimized value to approximately $100.

## Source and reproducibility
[Analysis notebook](analysis.ipynb). This notebook relies on the instructor-provided `finml` package and course dataset. Credentials, course prompts and cached outputs have been removed. Authorized access to the original dependencies is required to execute it. No complaint dataset is included.

## Limitations
The monetary values are scenario-based estimates, not realized savings. Differences in evaluation subsets complicate global versus segmented comparisons; threshold selection and text-feature preprocessing require independent validation. This is a course research prototype, not an operational CFPB system.
