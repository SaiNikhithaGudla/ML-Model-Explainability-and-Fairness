# Responsible AI & Model Interpretation

## Overview

This project focuses on Responsible AI practices by analyzing a Heart Disease Prediction model using Explainable AI (XAI) techniques and fairness analysis.

The model was trained using a Random Forest Classifier and evaluated using SHAP, LIME, Feature Importance, and Bias Analysis.

---

## Objectives

* Train a machine learning model for heart disease prediction.
* Identify important features affecting predictions.
* Explain model decisions using SHAP.
* Interpret individual predictions using LIME.
* Analyze fairness and bias across sensitive groups.
* Propose mitigation strategies for responsible AI deployment.

---

## Dataset

The dataset contains the following features:

* Age
* Sex
* Chest Pain Type
* BP
* Cholesterol
* FBS over 120
* EKG Results
* Max HR
* Exercise Angina
* ST Depression
* Slope of ST
* Number of Vessels Fluro
* Thallium

**Target Variable:** Heart Disease

---

## Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* SHAP
* LIME

---

## Project Workflow

1. Load and preprocess the dataset.
2. Split data into training and testing sets.
3. Train a Random Forest Classifier.
4. Evaluate model performance.
5. Analyze feature importance.
6. Generate SHAP explanations.
7. Generate LIME explanations.
8. Perform fairness and bias analysis.
9. Propose mitigation recommendations.

---

## Results

### Feature Importance

The most influential features identified by the model include:

* ST Depression
* Chest Pain Type
* Thallium
* Max HR
* Age

### SHAP Analysis

SHAP was used to understand how features contribute to model predictions and overall model behavior.

### LIME Analysis

LIME was used to explain individual predictions and highlight the features that influenced each decision.

### Fairness Analysis

Model performance was compared across gender groups to identify potential bias and fairness concerns.

---

## Mitigation Recommendations

* Collect balanced data from all groups.
* Monitor fairness metrics regularly.
* Use stratified sampling techniques.
* Conduct periodic bias audits.
* Retrain models with balanced datasets.

---

## Repository Structure

```text
Responsible-AI-Model-Interpretation/
│
├── Responsible_AI.ipynb
├── heart.csv
├── README.md
├── screenshots/
│   ├── feature_importance.png
│   ├── shap_summary.png
│   ├── shap_waterfall.png
│   ├── lime_explanation.png
│   └── fairness_analysis.png
│
└── Final_Responsible_AI_Report_With_Results.pdf
```

---

## Conclusion

This project demonstrates the importance of Responsible AI by combining machine learning, explainability, and fairness evaluation. The use of SHAP and LIME improves model transparency, while bias analysis helps ensure fair and trustworthy AI systems.
