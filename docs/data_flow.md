# Data flow and field policy

The project is organized as five ordered notebooks. Notebooks 01 and 02 prepare and inspect the feature table; notebook 03 examines the historical tuning experiment; notebook 04 performs a leakage-aware regression evaluation; notebook 05 evaluates low/high yield classification.

```text
data/raw/Mother_dataset.csv
        ↓
01: clean numeric yields and required Reactant1 SMILES
        ↓
01: RDKit descriptors + Morgan fingerprints for reactants
    + reaction conditions and additive identities
        ↓
data/processed/reaction_features.csv
        ↓
02: yield/feature analysis and training-only feature selection
        ↓
03: historical RF/XGBoost tuning on archived Optimized_dataset.csv
        ↓
04: train-only imputation/encoding → 80/20 train/test evaluation
        ↓
results/model_metrics.csv, predictions, plot, model, summary
```

| Source field | Handling |
| --- | --- |
| `Reactant1_SMILES`, `Reactant2_SMILES` | RDKit descriptors and 2048-bit radius-2 Morgan fingerprints. A missing second reactant is represented by zero-valued molecular features and a presence indicator. |
| Reaction type, additives, leaving group, solvents, anode, cathode | Categorical model inputs, one-hot encoded inside each training pipeline. |
| Stoichiometry, solvent ratios, volume, current, time, temperature | Numeric model inputs; missing values are imputed from training rows. |
| `Yield` | Prediction target only. |
| `Product_SMILES`, `Product_FPS` | Excluded from notebook 04 predictors to avoid using product information when predicting yield. |
| `source_row` | Traceability only; excluded from model inputs. |

Notebook 04 reports a random row split. Related reactions may appear in both partitions, so grouped evaluation is needed to estimate performance on unseen reaction families. Its scores are a separate evaluation from notebook 03's historical product-containing dataset.
