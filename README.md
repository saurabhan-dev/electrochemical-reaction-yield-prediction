# Electrochemical Reaction Yield Prediction

This repository documents the complete workflow, from extracting a usable reaction dataset and generating molecular features to model analysis, hyperparameter tuning, and final regression evaluation.

## Start here

Run the notebooks in order. Each notebook explains its inputs, work, and saved outputs.

1. [`01_data_preparation_and_features.ipynb`](notebooks/01_data_preparation_and_features.ipynb) — inspect and clean the source reactions; calculate molecular descriptors and assemble the feature dataset.
2. [`02_feature_analysis.ipynb`](notebooks/02_feature_analysis.ipynb) — inspect yield and feature distributions, visualize descriptor structure, and compare training-only feature selection.
3. [`03_historical_model_tuning.ipynb`](notebooks/03_historical_model_tuning.ipynb) — reproduce the historical Random Forest and XGBoost grid searches and document the saved Gaussian Process comparison using the archived legacy table.
4. [`04_leakage_aware_evaluation.ipynb`](notebooks/04_leakage_aware_evaluation.ipynb) — compare regressors using reactants and experimental conditions, excluding missing labels and product-derived predictors.
5. [`05_yield_classification.ipynb`](notebooks/05_yield_classification.ipynb) — compare Random Forest and Logistic Regression for low/high yield classification.

The original related Colab notebooks are preserved in [`archive/source_notebooks/`](archive/source_notebooks/). They provide source provenance; the numbered notebooks are the curated, readable workflow. See the [data-flow guide](docs/data_flow.md), [experiment provenance](docs/prior_experiments.md), and [results inventory](results/README.md).

## Headline historical results

The values below are transcribed from saved output in [`Final_Project01.ipynb`](archive/source_notebooks/Final_Project01.ipynb) (initial comparison in cell 17; tuned comparison in cell 26). Each grid search used five-fold cross-validation over 81 parameter combinations and reported the selected model's score on that notebook's 20% holdout split.

| Model | Initial test R² | Tuned test R² | Tuned MAE | Tuned RMSE |
| --- | ---: | ---: | ---: | ---: |
| **XGBoost** | 0.4301 | **0.5373** | **15.2990** | **19.0959** |
| **Random Forest** | 0.3993 | **0.5289** | 15.6035 | 19.2692 |
| Gaussian Process | -0.1215 | -0.1215 | 18.3310 | 29.7291 |

![Initial and tuned R² from the saved historical notebook](results/historical_tuned_model_r2.png)

These are historical reported results, not a clean prospective benchmark. The legacy predictors include one-hot `Product_SMILES` columns, which describe the reaction product, and 39 missing `Yield="none"` labels were encoded as zero. The separate leakage-aware evaluation in notebook 04 addresses these issues, answers a stricter prediction question, and should be interpreted independently. Its metrics are in [`results/model_metrics.csv`](results/model_metrics.csv); do not compare the two evaluations as if they used the same data and features.

## Run locally

Requires Python 3.10 or newer. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

On Windows PowerShell, activate the environment with `.\.venv\Scripts\Activate.ps1` instead of the `source` command.

Run the five notebooks in sequence. Notebook 03 uses `archive/legacy_data/Optimized_dataset.csv`; the other workflow notebooks read or produce files within this repository. Generated tables and figures are saved under `data/` and `results/`.

## Repository layout

```text
data/
  raw/             Original reaction dataset
  interim/         Cleaned reactions and processing reports
  processed/       Molecular and condition feature table
notebooks/         Five ordered, curated workflow notebooks
results/           Canonical result tables, figures, and model artifacts
docs/              Workflow and provenance guides
archive/
  source_notebooks/ Relevant original notebooks, preserved for reference
  legacy_data/      Historical derived tables used in prior experiments
  reports/          Original project report and presentation
```
