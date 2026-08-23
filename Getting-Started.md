# Getting Started

## Prerequisites

- Python 3.10+

## Installation

```bash
pip install -r requirements.txt
```

Key dependencies: pandas, NumPy, scikit-learn, XGBoost, imbalanced-learn, Matplotlib/Seaborn, Streamlit.

## Running the project

Explore the full analysis and training pipeline:

```bash
jupyter notebook notebook/Equipe_NotebookV1.ipynb
```

Run the interactive prediction demo (loads the pre-trained `notebook/xgb_model.pkl`):

```bash
cd notebook
streamlit run app.py
```

## How CI validates the project

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs on every push:

- Validates that `Equipe_NotebookV1.ipynb` is structurally well-formed (via `nbformat`).
- Installs the full dependency set from `requirements.txt` to confirm it's resolvable.
- Lints `notebook/app.py` (the Streamlit demo) for critical errors.

CI does not retrain the model or launch the Streamlit app — it checks that the code and dependencies are sound, not that a full training run reproduces the reported metrics.
