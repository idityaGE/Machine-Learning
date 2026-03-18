# Assignment-I: Machine Learning Experiments

This project was initialized with uv and contains Jupyter notebooks for Questions 1 to 5 from your assignment.

## Setup

1. Install dependencies (already done in this workspace):

```bash
uv sync
```

2. Launch Jupyter Lab:

```bash
uv run jupyter lab
```

## Notebook List

- `notebooks/Q1_Logistic_Regression.ipynb`
	- Dataset: Breast Cancer Wisconsin Diagnostic
	- Tasks: data statistics, 80/20 split, logistic regression, confusion matrix

- `notebooks/Q2_KNN_and_Comparison.ipynb`
	- Dataset: Wine
	- Tasks: KNN for k=1..10, accuracy-vs-k plot, 5-fold CV, comparison with Decision Tree

- `notebooks/Q3_Linear_vs_Ridge_Regression.ipynb`
	- Dataset: California Housing
	- Tasks: linear regression, MSE/MAE/R2, predicted-vs-actual plot, Ridge comparison

- `notebooks/Q4_Naive_Bayes.ipynb`
	- Dataset: Iris
	- Tasks: Gaussian Naive Bayes implementation and evaluation

- `notebooks/Q5_Stochastic_Gradient_Descent.ipynb`
	- Dataset: Diabetes
	- Tasks: custom SGD implementation, sklearn SGDRegressor comparison, training-loss plot

## Notes

- Each notebook includes a one-page summary section covering:
	- dataset selection and motivation
	- model and hyperparameters
	- evaluation metrics and results
	- interpretation and possible improvements
