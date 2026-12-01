# Task 32 - Random Forest vs Logistic Regression

Target: `recommended` (a product whose average rating is in the top 30% of products with >= 20 ratings; defined in Task 30). Features: the engineered product attributes saved by Task 30. **Run Task 30 first.**

## Method
- Random Forest tuned with **RandomizedSearchCV** (30 draws; n_estimators, depth, leaf size, max_features, class weight, max_samples, criterion; scoring PR-AUC)
- Logistic Regression keeps its Task 30 configuration
- Thresholds from train OOF; hold-out comparison, paired bootstrap of the AUC / PR-AUC difference, McNemar test, ROC / PR / calibration curves
- Importance rankings: RF impurity, RF permutation, RF mean |SHAP|, LR coefficient, LR permutation, LR mean |SHAP|; rank-correlation heatmap, top-10 overlap, consensus rank
- SHAP: beeswarm, bar, dependence plots, waterfall plots (best correct call, worst false alarm)

## Outputs
- `data/processed/womens_clothing_rf_lr_predictions.csv`
- `reports/task_32_rf_search_results.csv`, `task_32_model_comparison.csv`, `task_32_feature_importance_rankings.csv`, `task_32_shap_importance.csv`, `task_32_analysis_status.csv`

Needs `shap`. Runtime about 2-5 minutes.
