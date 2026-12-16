# 🚀 Spaceship Passenger Transport Prediction Using Machine Learning

## 📌 Project Overview

Spaceship Passenger Transport Prediction is a Machine Learning classification project based on passenger information from a spaceship journey.

The main objective of this project is to predict whether a passenger was transported to another dimension based on different passenger details, travel information, and spending behavior.

This project uses Python, Data Analysis, Exploratory Data Analysis (EDA), and Machine Learning classification algorithms to understand passenger patterns and make predictions.

## 🎯 Project Objectives

- Understand and analyze the spaceship passenger dataset.
- Perform data cleaning and preprocessing.
- Handle missing values in numerical and categorical columns.
- Perform Exploratory Data Analysis (EDA).
- Visualize passenger information using different charts.
- Encode categorical variables using Pandas.
- Split the dataset into training and testing sets.
- Apply Machine Learning classification algorithms.
- Evaluate and compare model performance.

## 📂 Dataset Information

The dataset contains passenger information related to spaceship travel.

### Important Features

- `PassengerId` – Unique identification number of each passenger.
- `HomePlanet` – Planet where the passenger lives.
- `CryoSleep` – Indicates whether the passenger was in suspended sleep.
- `Cabin` – Passenger's cabin details.
- `Destination` – Destination planet of the passenger.
- `Age` – Age of the passenger.
- `VIP` – Indicates whether the passenger has VIP status.
- `RoomService` – Amount spent on room service.
- `FoodCourt` – Amount spent on food court.
- `ShoppingMall` – Amount spent on shopping mall.
- `Spa` – Amount spent on spa services.
- `VRDeck` – Amount spent on virtual reality services.
- `Name` – Name of the passenger.

### Target Variable

`Transported`

- `True` – Passenger was transported.
- `False` – Passenger was not transported.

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
2. Load training and testing datasets.
3. Perform data understanding using `head()`, `tail()`, `info()`, and `describe()`.
4. Check duplicate records and missing values.
5. Handle numerical missing values using Median.
6. Handle categorical missing values using Mode.
7. Perform Exploratory Data Analysis (EDA).
8. Create different visualizations to understand the dataset.
9. Separate independent variables (X) and dependent variable (y).
10. Remove unnecessary columns such as PassengerId and Name.
11. Convert categorical variables into numerical format using `pd.get_dummies()`.
12. Split the data into training and testing sets.
13. Apply feature scaling using StandardScaler.
14. Train Machine Learning classification models.
15. Make predictions and evaluate model performance.

## 📊 Exploratory Data Analysis (EDA)

Different visualizations are used to understand the dataset:

- **Count Plot:** To understand the number of transported and non-transported passengers.
- **Histogram:** To understand the distribution of passenger ages.
- **Bar Plot:** To analyze average passenger age by HomePlanet.
- **Scatter Plot:** To understand the relationship between Age and RoomService.
- **Box Plot:** To identify outliers in passenger age.
- **Pie Chart:** To visualize the percentage of passengers from different HomePlanets.
- **Heatmap:** To understand correlations between numerical features.

## 🤖 Machine Learning Algorithms

### 1. Logistic Regression

Logistic Regression is a supervised Machine Learning classification algorithm used to predict categorical outcomes. In this project, it is used to predict whether a passenger was transported or not.

### 2. Decision Tree Classifier

Decision Tree is a supervised Machine Learning algorithm that uses a tree-like structure to make predictions based on different conditions and features.

### 3. Random Forest Classifier

Random Forest is an ensemble Machine Learning algorithm that combines multiple decision trees to improve prediction performance and classification accuracy.

## 📈 Model Evaluation

The following evaluation metrics are used:

- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

These metrics help evaluate and understand the performance of the classification models.

## 📁 Project Structure

```text
Spaceship-Passenger-Prediction/
│
├── space.ipynb
├── train11.csv
├── test11.csv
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

**Step 4:** Open the project notebook and execute the cells.

## 🔮 Future Improvements

- Improve model performance through hyperparameter tuning.
- Implement additional classification algorithms.
- Compare different model performances.
- Perform advanced feature engineering.
- Generate final predictions for the test dataset.
- Develop a web-based passenger prediction application.

## 📝 Conclusion

This project demonstrates how Machine Learning classification algorithms can be used to predict passenger transportation outcomes based on spaceship passenger information.

By performing data cleaning, Exploratory Data Analysis, feature encoding, and model training, this project provides practical experience in data analysis and Machine Learning.


