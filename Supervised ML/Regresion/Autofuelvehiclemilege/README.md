# 🚗 AutoFuel – Vehicle Mileage Prediction Using Machine Learning

## 📌 Project Overview

AutoFuel – Vehicle Mileage Prediction is a Machine Learning Regression project that predicts the fuel efficiency of vehicles based on different automobile features.

The main objective of this project is to predict vehicle mileage (MPG – Miles Per Gallon) using vehicle specifications such as weight, horsepower, displacement, cylinders, and other related features.

This project uses Python, Data Analysis, Exploratory Data Analysis (EDA), and Regression algorithms to understand the relationship between vehicle characteristics and fuel efficiency.

## 🎯 Project Objectives

- Understand and analyze the Auto MPG dataset.
- Perform data cleaning and preprocessing.
- Handle missing and incorrect values.
- Perform Exploratory Data Analysis (EDA).
- Analyze relationships between vehicle features and MPG.
- Identify independent and dependent variables.
- Split the dataset into training and testing sets.
- Apply feature scaling using StandardScaler.
- Build Machine Learning regression models.
- Evaluate and compare model performance.

## 📂 Dataset Information

The project uses the Auto MPG dataset, which contains automobile specifications and their fuel efficiency information.

### Important Features

- `mpg` – Miles Per Gallon; represents vehicle fuel efficiency.
- `cylinders` – Number of cylinders in the engine.
- `displacement` – Engine displacement or engine size.
- `horsepower` – Power produced by the vehicle engine.
- `weight` – Total weight of the vehicle.
- `acceleration` – Vehicle acceleration performance.
- `model year` – Manufacturing year of the vehicle.
- `origin` – Country or region of vehicle origin.

### Target Variable

`mpg`

MPG (Miles Per Gallon) represents how many miles a vehicle can travel using one gallon of fuel.

Higher MPG generally indicates better fuel efficiency.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load the Auto MPG dataset.
3. Perform initial data understanding using `head()`, `tail()`, `shape()`, and `info()`.
4. Understand dataset columns and their meanings.
5. Remove unnecessary columns.
6. Check missing values and incorrect data.
7. Convert horsepower values into numerical format.
8. Handle missing values using median.
9. Perform Exploratory Data Analysis (EDA).
10. Visualize MPG distribution using a histogram.
11. Analyze correlations using a heatmap.
12. Study relationships between vehicle features and MPG using scatter plots.
13. Separate independent variables (X) and dependent variable (y).
14. Split the dataset into training and testing sets (80:20).
15. Apply feature scaling using StandardScaler.
16. Train regression models.
17. Predict vehicle mileage.
18. Evaluate model performance using regression metrics.

## 📊 Exploratory Data Analysis (EDA)

Different visualizations are used to understand the dataset:

- **Bar Plot:** To understand the distribution of vehicle cylinders.
- **Histogram:** To analyze the distribution of MPG values.
- **Heatmap:** To understand correlations between numerical features.
- **Scatter Plot:** To analyze relationships between weight, horsepower, displacement, and MPG.

## 🤖 Machine Learning Algorithms

### 1. Linear Regression

Linear Regression is a supervised Machine Learning regression algorithm used to predict continuous numerical values.

In this project, it is used to predict vehicle mileage based on different automobile features.

### 2. Lasso Regression

Lasso Regression is a regularization technique that uses L1 regularization to reduce the impact of less important features and prevent overfitting.

### 3. Ridge Regression

Ridge Regression is a regularization technique that uses L2 regularization to reduce the effect of large coefficients and improve model stability.

## 📈 Model Evaluation

The following evaluation metrics are used:

- **R-squared (R²):** Measures how well the model explains the variation in the target variable.
- **Mean Squared Error (MSE):** Measures the average squared difference between actual and predicted values.

These metrics help evaluate and compare the performance of regression models.

## 📁 Project Structure

```text
AutoFuel-Vehicle-Mileage-Prediction/
│
├── AutoFuel_Vehicle_Mileage_Prediction.ipynb
├── auto-mpg.csv
└── README.md
```

## 🚀 How to Run This Project

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**Step 3:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open the AutoFuel notebook and execute the cells.

## 🔮 Future Improvements

- Implement additional regression algorithms.
- Apply advanced feature engineering.
- Perform hyperparameter tuning.
- Evaluate models using MAE, RMSE, and R².
- Improve prediction accuracy.
- Develop a web application for vehicle mileage prediction.

## 📝 Conclusion

This project demonstrates how Machine Learning regression algorithms can be used to predict vehicle fuel efficiency based on automobile specifications.

By implementing Linear Regression, Lasso Regression, and Ridge Regression, this project provides practical experience in data preprocessing, exploratory data analysis, feature scaling, model training, and regression evaluation.
