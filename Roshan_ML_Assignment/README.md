# Heart Failure Prediction: ML Challenge

Binary classification of heart disease from 11 clinical features (`Dataset/heart.csv`, 918 rows).

## Folders
- `Dataset/`: heart.csv
- `Notebooks/`: 01 investigation, 02 EDA and preprocessing, 03 baseline models, 04 PCA, SMOTE, tuning and comparison
- `Reports/`: final report (PDF) and experiment log (Excel)
- `Visualizations/`: EDA and model comparison plots
- `Screenshots/`: key results (confusion matrix and ROC curve)

## How to run
    pip install -r requirements.txt
    jupyter notebook Notebooks/

Run the notebooks in order, 01 to 04.

In Google Colab, upload a notebook and `heart.csv`, then choose Run all.

## Result
Final model: SVM (chosen by CV F1). Test F1 0.886, recall 0.912, ROC-AUC 0.942.
