# Car Fuel Efficiency Prediction using Linear Regression

## Project Overview
This project implements a Machine Learning model using **Simple Linear Regression** to predict the fuel efficiency of cars based on their horsepower.

The project uses the Auto MPG dataset from Kaggle to understand the relationship between a car's horsepower and its fuel efficiency, measured in Miles Per Gallon (MPG).

## Dataset
- **Dataset:** Auto MPG Dataset
- **Source:** [Kaggle – Auto MPG Dataset](https://www.kaggle.com/datasets/uciml/autompg-dataset)
- **Total Records:** 398 (before cleaning)
- **Input Feature (X):** Horsepower
- **Target Variable (Y):** MPG

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Importing required libraries
2. Loading the dataset
3. Exploring the dataset
4. Handling missing values
5. Data visualization
6. Splitting independent and dependent variables
7. Splitting training and testing data
8. Building the Linear Regression model
9. Making predictions
10. Visualizing the regression line
11. Evaluating model performance

## Machine Learning Algorithm
**Simple Linear Regression**

The model learns the relationship between horsepower and MPG using the equation:

`MPG = Intercept + (Coefficient × Horsepower)`

## Model Evaluation
The model is evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Project Files
- `Auto_MPG_Linear_Regression.ipynb` – Complete Python implementation.
- `auto-mpg.csv` – Dataset used for training and testing.

## How to Run
1. Clone this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Upload the Auto MPG dataset if required.
4. Run all cells sequentially.
5. View the predictions and evaluation results.

## Objective
To understand and implement Simple Linear Regression and explore how horsepower affects the fuel efficiency of automobiles.

---
**Project Type:** Machine Learning – Supervised Learning  
**Algorithm:** Simple Linear Regression
