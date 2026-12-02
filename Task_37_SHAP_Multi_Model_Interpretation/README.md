# Task 37 - SHAP Interpretation Across Models

Target: `recommended` (a product whose average rating is in the top 30% of products with >= 20 ratings; defined in Task 30). Features: the engineered product attributes saved by Task 30. **Run Task 30 first.**

Tuned settings from Tasks 32, 33, 35 and 36 are reused when their status files exist (defaults otherwise).

## What is explained
Logistic Regression (LinearExplainer), Random Forest, Gradient Boosting, HistGradientBoosting and XGBoost (TreeExplainer), and the best SVM (KernelExplainer on 80 hold-out rows). Units differ (RF = probability, others = log-odds / margin), so models are compared with normalised shares and ranks.

## Analyses
- **Global:** mean |SHAP| bars and beeswarms per model
- **Class-wise:** mean |SHAP| and mean signed SHAP for truly recommended vs not recommended products and for TP / FP / FN / TN groups; features pushing toward each class
- **Local:** waterfalls for a hit, a false alarm, a miss and a correct rejection; one product explained by every model side by side
- **Cross-model:** rank correlation, top-10 overlap, direction agreement, per-product agreement of explanations, dependence curves per model

## Outputs
- `data/processed/womens_clothing_shap_values.csv` (hold-out SHAP values per model)
- `reports/task_37_shap_global_importance.csv`, `task_37_shap_by_class.csv`, `task_37_shap_model_agreement.csv`, `task_37_local_explanations.csv`, `task_37_analysis_status.csv`

Needs `shap`. SHAP describes model behaviour, not causal effects.
