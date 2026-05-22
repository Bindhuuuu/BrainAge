# Brain Age Prediction using Explainable AI

## Overview

This project predicts brain age using machine learning models and brain morphometric MRI data. The system analyzes features such as cortical thickness, surface area, and subcortical brain volumes to estimate an individual’s brain age.

The project is based on brain atlas data and machine learning regression techniques for brain age prediction and feature analysis.

---

## Features
- Brain age prediction using MRI-derived features
- Machine learning based regression models
- Feature importance analysis
- Brain atlas integration using AAL3 atlas
- Data preprocessing and visualization

---

## Dataset
The project uses brain morphometric data stored in:

```text
data/dataset_extended.csv
```

---

## Atlas Files
Atlas files used:

```text
atlas/AAL3v1.nii
atlas/AAL3v1.xml
```

---

## Main File
Run the project using:

```text
predict.ipynb
```

---

## Technologies Used
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Nilearn
- SHAP
