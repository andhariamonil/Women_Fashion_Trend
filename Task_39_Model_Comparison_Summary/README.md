# Task 39 - Model Comparison Summary

Target: `recommended` (a product whose average rating is in the top 30% of products with >= 20 ratings; defined in Task 30). Features: the engineered product attributes saved by Task 30. **Run Task 30 first.**

Rebuilds the tuned models from Tasks 30-36 (and the RFE-reduced logistic model from Task 38 when present) and evaluates them with one protocol: same split, threshold from train out-of-fold scores, hold-out metrics.

## Metrics aggregated
Accuracy, balanced accuracy, precision, recall, F1, MCC, Kappa, ROC-AUC, PR-AUC, CV stability (SD over 2 x 5-fold), training time (median of 3 fits), inference time per 1,000 rows, model size, interpretability score (editable assumption).

## Ranking
Min-max normalisation (times on a log scale), weighted scenarios (balanced, accuracy-first, speed-first, interpretability-first), Pareto front (ROC-AUC vs training time), Kendall tau between scenarios, and a **bootstrap of the hold-out set** giving each model's probability of ranking first.

## Visuals
Summary table with colour scales, normalised heatmap, rank heatmap, radar charts, Pareto scatter, composite score bars, ROC overlay; interactive heatmap / radar / Pareto in HTML.

## Outputs
- `data/processed/womens_clothing_model_comparison_predictions.csv`
- `reports/task_39_model_summary.csv`, `task_39_model_ranking.csv`, `task_39_weight_sensitivity.csv`, `task_39_bootstrap_ranks.csv`, `task_39_model_comparison.html`, `task_39_analysis_status.csv`
