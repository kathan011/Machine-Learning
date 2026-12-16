# Electric Vehicle Energy Efficiency Analysis and Prediction Using Machine Learning

## Project Overview
This project focuses on analyzing and predicting the energy efficiency of electric vehicles using Python and Machine Learning regression algorithms.

The main objective is to understand how different electric vehicle features, such as motor power, recharge time, vehicle class, and model year, are related to energy efficiency.

Exploratory Data Analysis (EDA) and regression models are used to gain insights from the dataset and predict electric vehicle energy efficiency.

## Project Objectives
- Understand the Electric Vehicle Energy Efficiency dataset.
- Explore vehicle features and their relationships.
- Perform Exploratory Data Analysis using different visualizations.
- Analyze correlations between numerical variables.
- Apply Machine Learning regression algorithms.
- Evaluate and compare model performance.

## Dataset Information
The project uses an Electric Vehicle Energy Efficiency dataset.

### Important Features

| Feature | Description |
|---|---|
| Model year | Vehicle manufacturing or model year |
| Make | Vehicle manufacturer or company |
| Model | Vehicle model name |
| Vehicle class | Category of the vehicle |
| Motor (kW) | Motor power |
| Recharge time (h) | Charging time in hours |
| Energy Efficiency (km/kWh) | Energy efficiency of the vehicle |

### Target Variable
**Energy Efficiency (km/kWh)**

The target variable represents the energy efficiency of an electric vehicle.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Understanding
- Loaded the dataset using Pandas.
- Viewed the first and last records.
- Checked statistical information using `describe()`.
- Checked missing values using `isnull().sum()`.

### 2. Exploratory Data Analysis (EDA)

Different visualizations were used to understand the dataset:

- **Bar Chart:** Compared the number of vehicles across different vehicle classes.
- **Pie Chart:** Displayed the percentage distribution of vehicle classes.
- **Histogram:** Analyzed the distribution of electric vehicle energy efficiency.
- **Boxplot:** Examined data spread, median, and potential outliers.
- **Scatterplot:** Analyzed the relationship between motor power and energy efficiency.
- **Correlation Heatmap:** Identified relationships between numerical features.

### 3. Data Preprocessing
- Separated independent variables (X) and the target variable (y).
- Selected numerical features for model training using `select_dtypes()`.
- Used `train_test_split()` to divide the dataset into training and testing sets.
- Applied an 80:20 train-test split.

### 4. Machine Learning Models

Three regression algorithms were implemented:

1. **Linear Regression:** Used to predict energy efficiency based on numerical vehicle features.
2. **Lasso Regression:** Uses L1 regularization to reduce coefficient values and perform feature selection.
3. **Ridge Regression:** Uses L2 regularization to control large coefficient values and improve model stability.

### 5. Model Evaluation

The models were evaluated using:

- **R² Score:** Measures how well the model explains variations in the target variable.
- **Mean Squared Error (MSE):** Measures the average squared difference between actual and predicted values.

## Model Performance

| Model | R² Score | MSE |
|---|---:|---:|
| Linear Regression | 0.295 | 0.5023 |
| Lasso Regression | 0.171 | 0.590 |
| Ridge Regression | 0.295 | 0.5023 |

**Best Performing Models:** Linear Regression and Ridge Regression.

Both models achieved the same R² Score and MSE in this project. Lasso Regression showed comparatively lower performance.

## Project Structure

```text
EV-Energy-Efficiency-Analysis/
│
├── angine.ipynb
├── EV Energy Efficiency Dataset.csv
└── README.md
```

## How to Run the Project

1. Clone or download the repository.
2. Install the required Python libraries.
3. Open Jupyter Notebook.
4. Load the dataset.
5. Run the notebook cells step by step.

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Conclusion
This project demonstrates how Python-based data analysis and Machine Learning techniques can be used to understand and predict electric vehicle energy efficiency.

Exploratory Data Analysis helped identify patterns and relationships between different vehicle features. Three regression algorithms were implemented and evaluated using R² Score and Mean Squared Error.

Linear Regression and Ridge Regression achieved the same performance, with an R² Score of 0.295 and an MSE of 0.5023. Lasso Regression achieved an R² Score of 0.171 and an MSE of 0.590.

Overall, this project provided practical experience in data analysis, visualization, regression modeling, and model evaluation.
