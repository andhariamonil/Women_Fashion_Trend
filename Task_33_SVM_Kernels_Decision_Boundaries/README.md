# Task 33 - SVM Kernels and Decision Boundaries

Target: `recommended` (a product whose average rating is in the top 30% of products with >= 20 ratings; defined in Task 30). Features: the engineered product attributes saved by Task 30. **Run Task 30 first.**

## Method
- `StandardScaler -> SVC` for the **linear, polynomial and RBF** kernels, each tuned with **GridSearchCV** (5-fold, PR-AUC; class weights in the grid)
- Score threshold from train OOF decision scores; hold-out metrics vs the Task 30 logistic regression; support-vector share and fit time
- **Decision boundaries** (an SVM on ~40 features cannot be drawn directly, so two honest 2-D refits are shown): first two principal components, and the two most predictive features; plus an RBF C x gamma gallery for under / overfitting. The AUC lost in 2-D is reported.

## Outputs
- `data/processed/womens_clothing_svm_predictions.csv`
- `reports/task_33_kernel_search_results.csv`, `task_33_kernel_comparison.csv`, `task_33_decision_boundary_models.csv`, `task_33_analysis_status.csv`
