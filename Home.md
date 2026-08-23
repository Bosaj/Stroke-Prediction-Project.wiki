# Stroke Prediction Project

A machine learning pipeline that predicts a patient's risk of stroke from clinical and demographic attributes, packaged with an interactive Streamlit demo.

Using the [Stroke Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset) (5,110 patient records), the project runs a full exploratory data analysis, cleans and rebalances the data — only ~4.9% of patients in the raw data had a stroke — and trains an XGBoost classifier that reaches **98.2% accuracy** and a **0.999 ROC-AUC** on the held-out test split. A Streamlit app lets you enter a patient profile and get a live prediction from the trained model.

## Quick Links

- [Getting Started](Getting-Started) — installation and how to run the notebook and the Streamlit demo
- [Methodology](Methodology) — dataset, preprocessing, model choice, and evaluation results
- [FAQ](FAQ) — common questions about the data, the model, and the demo
