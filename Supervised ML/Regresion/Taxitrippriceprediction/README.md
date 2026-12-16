# Taxi Trip Price Prediction Using Machine Learning

## Project Overview
The Taxi Trip Price Prediction project uses Machine Learning regression algorithms to predict taxi trip prices based on trip details such as distance, duration, passenger count, fare rates, weather, traffic conditions, and time of day.

The main objective is to analyze taxi trip data, understand the relationship between different features, and build regression models to predict the total trip price.

## Project Objectives
- Understand and analyze taxi trip data.
- Perform data cleaning and handle missing values.
- Explore relationships between different variables using visualizations.
- Convert categorical data into numerical format.
- Train multiple Machine Learning regression models.
- Compare model performance using evaluation metrics.
- Identify the best-performing model for taxi price prediction.

## Dataset Information
The dataset contains information about taxi trips.

### Features Used

| Column Name | Description |
|---|---|
| Trip_Distance_km | Total distance travelled by the taxi in kilometers |
| Time_of_Day | Time when the trip took place |
| Day_of_Week | Day on which the trip occurred |
| Passenger_Count | Number of passengers |
| Traffic_Conditions | Traffic condition during the trip |
| Weather | Weather condition during the trip |
| Base_Fare | Starting charge of the taxi |
| Per_Km_Rate | Charge per kilometer |
| Per_Minute_Rate | Charge per minute |
| Trip_Duration_Minutes | Total trip duration in minutes |

### Target Variable
- **Trip_Price:** Total price charged for the taxi trip.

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
- Checked dataset shape and statistical information.
- Understood numerical and categorical features.

### 2. Data Cleaning
- Removed duplicate records using `drop_duplicates()`.
- Checked missing values using `isnull().sum()`.
- Selected numerical and categorical columns using `select_dtypes()`.
- Handled missing numerical values using the median.
- Handled missing categorical values using the mode.

### 3. Exploratory Data Analysis (EDA)
Different visualizations were used to understand the dataset:

- **Histogram:** Analyzed the distribution of taxi trip prices.
- **Count Plot:** Displayed the number of rides according to weather conditions.
- **Pie Chart:** Showed the percentage distribution of trips by time of day.
- **Pair Plot:** Analyzed relationships between multiple numerical features.
- **Heatmap:** Visualized correlations between numerical variables.
- **Scatter Plot:** Explored the relationship between trip distance and trip price.

### 4. Data Preprocessing
- Separated independent variables (X) and target variable (y).
- Converted categorical variables into numerical format using `pd.get_dummies()`.
- Split the dataset into training and testing sets using an 80:20 ratio.

### 5. Machine Learning Models
The following regression algorithms were implemented:

1. Linear Regression
2. Lasso Regression
3. Ridge Regression
4. Decision Tree Regressor

### 6. Model Evaluation
The models were evaluated using regression performance metrics:

- R² Score
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)

## Model Performance

| Model | R² Score |
|---|---:|
| Linear Regression | 0.76 |
| Lasso Regression | 0.70 |
| Ridge Regression | 0.76 |
| Decision Tree Regressor | 0.83 |

**Best Performing Model:** Decision Tree Regressor

The Decision Tree Regressor achieved the highest R² score of 0.83 among the four models on the test dataset.

## Project Structure

```text
Taxi-Trip-Price-Prediction/
│
├── Taxitrip.ipynb
├── taxi_trip_pricing.csv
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
This project demonstrates how Machine Learning regression algorithms can be used to predict taxi trip prices using trip-related information.

After performing data cleaning, exploratory data analysis, and model training, four regression algorithms were evaluated. The Decision Tree Regressor achieved the highest R² score of 0.83, making it the best-performing model among the tested algorithms on this dataset.

The project provides practical experience in data preprocessing, data visualization, regression modeling, and model evaluation.
