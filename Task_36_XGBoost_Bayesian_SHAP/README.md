# Task 36 - XGBoost with Bayesian Optimization and SHAP

Target: `recommended` (a product whose average rating is in the top 30% of products with >= 20 ratings; defined in Task 30). Features: the engineered product attributes saved by Task 30. **Run Task 30 first.**

## Method
- XGBoost with early stopping; **Bayesian optimization (Optuna TPE, 40 trials)** over learning rate, depth, min_child_weight, subsample, colsample, gamma, L1/L2 regularization and scale_pos_weight; each trial = 5-fold CV PR-AUC with early stopping on an inner split (no leakage)
- Optimization history, hyperparameter importance, slice plot; tuned vs default XGBoost on the hold-out; learning curve, ROC, calibration
- **SHAP summary plots** (beeswarm, bar, dependence)
- **Feature interactions** two ways: SHAP interaction values and tree-structure (parent-child gain) pairs, compared by rank correlation
- Leaderboard against Tasks 30-35 on the same hold-out rows

## Outputs
- `data/processed/womens_clothing_xgb_predictions.csv`
- `reports/task_36_optuna_trials.csv`, `task_36_model_comparison.csv`, `task_36_feature_interactions.csv`, `task_36_shap_importance.csv`, `task_36_analysis_status.csv`

Needs `xgboost`, `optuna`, `shap`.
