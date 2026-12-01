# Task 31 - Classification Model Evaluation

Target: `recommended` (a product whose average rating is in the top 30% of products with >= 20 ratings; defined in Task 30). Features: the engineered product attributes saved by Task 30. **Run Task 30 first.**

Evaluates the Task 30 logistic regression (same configuration, same train / hold-out split).

## Metrics
Accuracy, balanced accuracy, precision, recall, specificity, F1 / F2 / F0.5, **Cohen's Kappa**, **Matthews correlation coefficient (MCC)**, ROC-AUC, PR-AUC, Brier score, log loss, confusion counts; baselines (majority class, stratified random) and the no-information rate.

## Analyses
- Thresholds chosen on **train out-of-fold** predictions only (0.5, F1-optimal, MCC-optimal, recall target, cost-based with an editable FN:FP cost) and evaluated on the hold-out
- Bootstrap confidence intervals, permutation test for ROC-AUC, binomial test against the no-information rate
- Precision-recall curve with iso-F1 lines; precision / recall / F-beta / Kappa / MCC vs threshold; cost curve
- ROC with bootstrap band, operating points, Youden point, partial AUC, train-OOF vs hold-out overlay; confusion matrices

## Outputs
- `data/processed/womens_clothing_classification_predictions.csv`
- `reports/task_31_classification_metrics.csv`, `task_31_threshold_tradeoff.csv`, `task_31_bootstrap_ci.csv`, `task_31_analysis_status.csv`
