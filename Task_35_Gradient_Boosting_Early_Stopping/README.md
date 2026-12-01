# Task 35 - Gradient Boosting with Early Stopping

Target: `recommended` (a product whose average rating is in the top 30% of products with >= 20 ratings; defined in Task 30). Features: the engineered product attributes saved by Task 30. **Run Task 30 first.**

## Method
- `GradientBoostingClassifier` with `n_iter_no_change` / `validation_fraction` early stopping (the hold-out is never used)
- Learning curves without early stopping, learning-rate study (0.3 / 0.1 / 0.03 / 0.01), depth x subsample grid, **GridSearchCV** over learning rate, depth, subsample, `min_samples_leaf`, `max_features` with early stopping inside every fit
- Efficiency summary (trees used, fit time, time saved) incl. `HistGradientBoostingClassifier`; hold-out ROC / calibration / importances

## Outputs
- `data/processed/womens_clothing_gb_predictions.csv`
- `reports/task_35_gb_search_results.csv`, `task_35_early_stopping_summary.csv`, `task_35_learning_curves.csv`, `task_35_analysis_status.csv`
