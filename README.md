# Census Income Machine Learning Capstone

## Project Overview

This project uses the Census Income dataset to predict whether an
individual earns more than $50,000 per year.

## Models

- Logistic Regression
- Feedforward Neural Network

## Data Preparation

- Converted the target into binary values
- Removed the redundant education column
- One-hot encoded categorical features
- Replaced missing numeric values with training-set medians
- Standardized the features
- Used a stratified train/test split

## Results

| Model | Accuracy | F1 Score |
|---|---:|---:|
| Logistic Regression | 0.8099 | 0.6824 |
| Neural Network | 0.8385 | 0.6456 |

The neural network achieved higher accuracy, but Logistic Regression
achieved the better F1 score. Logistic Regression was recommended
because the dataset was imbalanced and the model was easier to
interpret.

## Ethical Considerations

The dataset contains demographic information that may reflect
historical bias. This model should not be used as the only factor in
decisions involving employment, lending, insurance, or access to
services.

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow/Keras
