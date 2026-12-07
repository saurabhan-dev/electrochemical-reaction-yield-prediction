# Results and generated artifacts

The root [README](../README.md#headline-historical-results) contains the one published headline metric table. This page is an inventory of supporting files, without duplicating metric values.

- `historical_tuned_model_scores.csv`, `historical_tuned_model_r2.png`: transcription and figure from the saved output of the original [`Final_Project01.ipynb`](../archive/source_notebooks/Final_Project01.ipynb).
- `historical_rf_cv_search.csv`, `historical_xgb_cv_search.csv`, `historical_reproduced_scores.csv`: search details and scores from running notebook 03 in the current environment. These are a reproduction and remain separate from the original saved results.
- `feature_overview.png`, `descriptor_yield_correlations.png`, `descriptor_pca.png`, `feature_selection_comparison.csv`: analyses from notebook 02.
- `model_metrics.csv`, `xgboost_cv_search.csv`, `best_model_test_predictions.csv`, `best_model_actual_vs_predicted.png`, `best_model.joblib`, `run_summary.json`: leakage-aware regression evaluation from notebook 04.
- `classification_metrics.csv`: supplementary classification results from notebook 05.

Run notebooks 01–05 in order to regenerate the workflow outputs. Historical and leakage-aware evaluations use different datasets and predictor definitions; see the root README and [experiment provenance](../docs/prior_experiments.md) before interpreting them.
