# Task 38 - Feature Selection and Retraining

Target: `recommended` (a product whose average rating is in the top 30% of products with >= 20 ratings; defined in Task 30). Features: the engineered product attributes saved by Task 30. **Run Task 30 first.**

## Methods (always fitted on training rows only)
RFE with logistic regression, RFE with random forest, permutation importance (random forest, scored on a held-back part of the training fold) and PCA, against an all-features baseline. Rankings are recomputed inside every CV fold; `RFE(n_features_to_select=1)` yields the full elimination order so every subset size k comes from one ranking.

## Retraining
Logistic Regression, Random Forest and HistGradientBoosting on every subset (k = 3-24 features or components). Rule: the smallest k whose CV ROC-AUC is within 1 SE of the all-features model; the choices are refit on the full training set and judged on the hold-out (AUC, PR-AUC, features, training time).

## Extras
Selection frequency across folds and overlap between methods, PCA variance curve and loadings.

## Outputs
- `data/processed/womens_clothing_recommendation_selected.csv` (selected original features `sel_*` and first 8 principal components `pc_*`)
- `reports/task_38_selection_results.csv`, `task_38_final_comparison.csv`, `task_38_selected_features.csv`, `task_38_pca_variance.csv`, `task_38_analysis_status.csv`

Runtime about 3-5 minutes on one core.
