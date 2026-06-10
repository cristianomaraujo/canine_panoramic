# Machine Learning Models for Maxillary Canine Impaction Prediction
## Overview

This repository contains the Python code used to develop and evaluate supervised machine learning models for predicting maxillary canine impaction based on measurements obtained from panoramic radiographs.

The repository was created to ensure transparency, reproducibility, and reuse of the analytical workflow adopted in the study.

## Dataset

The dataset consisted of individuals classified into two groups:

* Maxillary canine impaction
* No maxillary canine impaction

Individuals presenting unilateral or bilateral maxillary canine impaction were assigned to the impaction group.

### Predictor Variables

The following predictors were included:

* LI-PO
* PM1-PO
* LI-PM1
* LI-LM
* PM1-LM
* DLM
* Age
* Sex

Radiographic measurements were obtained from panoramic radiographs, and bilateral measurements were averaged to generate a single value for each participant.

## Machine Learning Models

The following supervised machine learning algorithms were evaluated:

* Logistic Regression
* Support Vector Machine (SVM)
* K-Nearest Neighbours (KNN)
* Decision Tree
* Random Forest
* Gradient Boosting
* AdaBoost
* Multilayer Perceptron (MLP)

## Data Processing

The dataset was divided into:

* Training set (80%)
* Test set (20%)

To improve class balance during model training, the Synthetic Minority Over-sampling Technique (SMOTE) was applied exclusively to the training data.

Hyperparameter optimization was performed using Grid Search combined with five-fold cross-validation.

## Model Evaluation

Model performance was assessed using:

* Area Under the ROC Curve (AUC)
* Accuracy
* Precision
* Recall
* F1-score

Confidence intervals (95% CI) were estimated using bootstrap resampling with 1,000 iterations.

Pairwise comparisons between AUC values were also performed using bootstrap methods.

## Software

Analyses were performed using:

* Python 3
* Scikit-learn
* Imbalanced-learn
* NumPy
* Pandas
* Matplotlib
* SHAP

## Reproducibility

All random procedures were conducted using fixed random seeds to improve reproducibility.

## License

This repository is provided for academic and research purposes.
