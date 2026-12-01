# Task 34 - Cross-Validation Strategies

Uses the full Task 30 dataset (train + hold-out rows) because CV is the evaluation. **Run Task 30 first.**

## Experiments
1. Plain 5-fold vs **stratified** 3 / 5 / 10-fold vs repeated stratified 5 x 10: mean, SD, coefficient of variation, share of positives per fold (Logistic, Random Forest, SVM-RBF)
2. **LOOCV** with pooled predictions (full data for the fast models, 200-row subsample for Random Forest)
3. **Small-data study:** sizes 50-400; 10-fold and LOOCV estimates vs the true AUC on unused rows (bias and variance)
4. **Seed stability:** the same scheme with 20 different random splits
5. Paired fold-wise model comparison with Nadeau-Bengio corrected t-tests

## Outputs
- `data/processed/womens_clothing_cv_fold_assignments.csv` (stratified 5- and 10-fold ids for reuse)
- `reports/task_34_cv_scheme_comparison.csv`, `task_34_fold_metrics.csv`, `task_34_loocv_results.csv`, `task_34_stability_summary.csv`, `task_34_analysis_status.csv`

Runtime: roughly 5 minutes on one CPU core, less on a multi-core machine.
