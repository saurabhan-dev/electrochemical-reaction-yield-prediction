# Prior experiment provenance

The original `collab_work/Mother_dataset.csv` is byte-for-byte identical to `data/raw/Mother_dataset.csv`; the project keeps one raw copy. Relevant Colab notebooks have been preserved under [`archive/source_notebooks/`](../archive/source_notebooks/) and their roles are summarized in its README.

## Historical tuned regression

The root [README](../README.md#headline-historical-results) is the single published location for the saved historical metric table. It transcribes the initial and tuned comparison from `Final_Project01.ipynb`: initial model output is in cell 17, Random Forest tuning in cell 20, XGBoost tuning in cell 22, and the consolidated tuned comparison in cell 26. The curated reproduction is notebook 03.

Re-running a search can produce a different holdout score if the legacy notebook did not fix every source of randomness or if its environment differs. Notebook 03 records its own rerun artifacts separately from the transcribed saved outputs. Do not silently replace one with the other.

## Data and evaluation caveats

The historical `Optimized_dataset.csv` contains one-hot `Product_SMILES` predictors, which encode the product and therefore information unavailable before a reaction is run. It also maps 39 raw missing `Yield="none"` labels to zero. These choices can affect reported performance. Notebook 04 rebuilds the evaluation with reactant and experimental-condition predictors and excludes missing target labels; this is a different prediction setting.

`Project01.ipynb`, `Project02.ipynb`, and `Project2.ipynb` contain feature-selection, fingerprint, and modeling explorations with differing data and feature subsets. Other DFT/ORCA work in `collab_work` concerns separate quantum-chemistry tasks and is not included in this yield-prediction repository.
