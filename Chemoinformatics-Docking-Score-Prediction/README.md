# Chemoinformatics Docking Score Prediction

## Project Overview

This project explores the application of machine learning to predict the docking scores of chemical compounds directly from their SMILES representations. Docking scores provide an estimate of ligand–protein binding affinity, with more negative scores generally indicating stronger predicted binding.

The objective was to develop and evaluate machine-learning models capable of learning relationships between molecular features and docking scores, providing a computational approach that can support compound prioritisation in early-stage drug discovery.

## 1. Dataset Loading and Preparation

The training dataset contained **960 chemical compounds** with their corresponding docking scores. The dataset was loaded and prepared for molecular feature extraction and model development.

A separate external dataset containing **286 compounds** was also used to generate additional docking score predictions.

- [Training Dataset](data/ML_challenge_training_dataset.csv)
- [External Dataset](data/ML_challenge_external_dataset.csv)

## 2. Molecular Feature Extraction

RDKit was used to convert the SMILES representations into numerical molecular features.

The molecular representations included:

- **Morgan fingerprints (ECFP):** 1024-bit fingerprints generated with a radius of 2 to capture molecular substructures.
- **Molecular descriptors:** Molecular weight, LogP, topological polar surface area (TPSA), hydrogen-bond donors, hydrogen-bond acceptors, rotatable bonds, ring count, and Gasteiger partial-charge information.

Bemis–Murcko scaffolds were also extracted to examine the structural frameworks of the compounds.

## 3. Feature Scaling and Dataset Splitting

The extracted molecular features were scaled using `StandardScaler`. The dataset was then divided into training and testing sets using an 80:20 split, with a random state of 42 to ensure reproducibility.

## 4. Machine Learning Model Development

Three regression algorithms were implemented and evaluated:

- Linear Regression
- Random Forest Regressor
- XGBoost Regressor

These models were trained to learn the relationship between the molecular features and the corresponding docking scores.

## 5. Model Evaluation

Model performance was assessed using three regression evaluation metrics:

- **Root Mean Squared Error (RMSE):** Measures the average magnitude of prediction errors, with greater penalties for larger errors.
- **Mean Absolute Error (MAE):** Measures the average absolute difference between predicted and actual docking scores.
- **Coefficient of Determination (R²):** Indicates how much variation in the target values is explained by the model.

### Model Performance

| Model | RMSE | MAE | R² |
|---|---:|---:|---:|
| Linear Regression | 3.7655 | 2.9486 | -2.2955 |
| Random Forest | 1.8896 | 1.4889 | 0.1701 |
| XGBoost | 1.9211 | 1.5004 | 0.1422 |

The Random Forest model achieved the best performance among the three models, with the lowest RMSE and MAE and the highest R². However, its R² value indicates that the model explained only a modest proportion of the variation in docking scores.

## 6. Prediction on an External Dataset

The trained model was subsequently applied to a separate dataset containing 286 compounds to generate predicted docking scores. This demonstrated how the developed workflow could be used to estimate docking scores for additional molecules.

## 7. Conclusion

This project demonstrates the use of molecular fingerprints, physicochemical descriptors, and machine-learning regression algorithms for docking score prediction.

Among the evaluated models, Random Forest provided the best predictive performance. The results also highlight the challenges of predicting docking scores from molecular representations alone and the need for further improvements in feature representation and model performance.

## Tools and Technologies

- Python
- RDKit
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

## Project Files

- [Jupyter Notebook](Chemoinformatics_Docking_Score_Prediction.ipynb)
- [Training Dataset](data/ML_challenge_training_dataset.csv)
- [External Dataset](data/ML_challenge_external_dataset.csv)
