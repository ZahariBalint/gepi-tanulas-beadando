# Yeast Protein Localization Classification 
A modular machine learning project predicting the cellular localization sites of yeast proteins using the **UCI Yeast dataset** (1,484 instances, 8 numerical attributes, 10 classes). 
## Project Overview 
This repository implements an end-to-end supervised classification workflow: 
- **Exploratory Data Analysis (EDA):** Dataset structure inspection, descriptive statistics, missing-value checks, class distribution plots, and Pearson correlation heatmaps.
- **Modeling:** Data preprocessing (label encoding, stratified train-test split, feature scaling) and training of two classifiers using `scikit-learn`:
  - **Logistic Regression**
  - **Random Forest Classifier** (with balanced class weights)
- **Evaluation &amp; Model Selection:** Performance comparison using Accuracy, Macro/Weighted Precision, Recall, and F1-score, alongside confusion matrices, learning curves, and feature importance visualizations.
## Project Structure 
```text
.
├── main.py # Main entry point orchestrating the pipeline
├── src/
│ ├── __init__.py
│ ├── data_loader.py # Dataset loading and fallback generation
│ ├── eda.py # Exploratory data analysis and EDA plots
│ ├── models.py # Preprocessing and model training
│ └── evaluation.py # Metrics, confusion matrices, learning curves, feature importance
└── output/ # Generated charts and visualizations
