# Rainfall Prediction Using Machine Learning

## Project Overview

In this project, we aim to build a Machine Learning model that can predict if it will rain or not based on different weather conditions. We use weather data and apply two classification algorithms to make predictions and compare their performance.

## Dataset

The dataset used in this project contains 2190 records and 13 columns. It includes different weather information such as pressure, temperature, humidity, cloud cover, sunshine, and wind speed.

The target column is called `rainfall`, and it has two possible values:

- 1: Rain
- 0: No Rain

## Machine Learning Algorithms

In this project, we use two Machine Learning algorithms:

1. **Logistic Regression:** Used to predict whether rainfall will happen or not.
2. **Random Forest Classifier:** Used to make predictions based on multiple decision trees.

## Project Steps

The project is completed through the following steps:

- Exploring the dataset and understanding its features.
- Creating visualizations to better understand the data.
- Preparing the data before training the models.
- Dividing the dataset into training and testing sets.
- Training both Machine Learning models.
- Using GridSearchCV to find the best model parameters.
- Evaluating the models and comparing their results.

## Evaluation Metrics

To check how well the models perform, we use the following evaluation metrics:

- **Accuracy:** Measures the overall correctness of the predictions.
- **Precision:** Measures how many predicted rainy cases were actually rainy.
- **Recall:** Measures how many actual rainy cases were correctly predicted.
- **F1-score:** Combines precision and recall into one score.
- **ROC-AUC:** Measures how well the model can distinguish between rainy and non-rainy cases.
- **Confusion Matrix:** Shows the correct and incorrect predictions made by the model.

## Tools and Libraries

The project is implemented using Python and Google Colab, with the following libraries:

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Files

The project contains the following files:

- `Rainfall_Prediction_Project.ipynb`: The notebook that includes the code, steps, and results of the project.
- `requirements.txt`: Contains the libraries needed to run the project.
- `results/`: A folder that contains the results and visualizations generated during the project.
