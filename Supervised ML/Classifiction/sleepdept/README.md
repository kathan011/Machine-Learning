Sleep Debt Prediction Using Machine Learning

📌 Project Overview

Sleep Debt Prediction is a Machine Learning classification project that predicts a person's sleep debt category based on their sleeping habits, screen time, lifestyle, and other related factors.

The main objective of this project is to analyze sleep-related data and classify individuals into different sleep debt categories using Machine Learning techniques.

This project uses Python, Data Analysis, and Machine Learning to understand patterns in sleep behavior and predict sleep conditions.

🎯 Project Objectives

Understand and analyze the sleep debt dataset.

Perform data exploration and preprocessing.

Identify independent and dependent variables.

Analyze numerical and categorical features.

Convert categorical data into numerical format.

Split the dataset into training and testing sets.

Build Machine Learning classification models.

Evaluate model performance using classification metrics.

📂 Dataset Information

The dataset contains information about users' sleeping habits, screen time, lifestyle, and sleep quality.

Important Features

age – Age of the user.

gender – Gender of the user.

occupation_type – Type of occupation.

chronotype – Natural sleep and activity preference.

bedtime_phone_minutes – Phone usage before bedtime.

primary_bedtime_app – Main application used before sleeping.

screen_brightness_pct – Screen brightness percentage.

blue_light_filter_active – Blue-light filter status.

caffeine_post_5pm_mg – Evening caffeine consumption.

physical_activity_min – Physical activity duration.

sleep_latency_min – Time required to fall asleep.

total_sleep_hours – Total sleeping hours.

deep_sleep_pct – Percentage of deep sleep.

rem_sleep_pct – Percentage of REM sleep.

morning_alarm_snoozes – Number of alarm snoozes.

next_day_fatigue_score – Next-day fatigue score.

Target Variable

sleep_debt_category

The target variable contains four categories:

Optimal Recovery – Sufficient and restorative sleep.

Mild Deficit – A small amount of insufficient sleep.

Moderate Debt – Noticeable sleep shortage.

Severe Sleep Debt – High level of accumulated sleep shortage.

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook

⚙️ Project Workflow

Import required Python libraries.

Load the sleep debt dataset.

Perform data understanding using head(), tail(), info(), and describe().

Check missing values.

Identify unique values in categorical columns.

Separate independent variables (X) and dependent variable (y).

Identify numerical and categorical features.

Split the dataset into training and testing sets (80:20).

Apply categorical encoding using Pandas.

Train Machine Learning classification models.

Predict sleep debt categories.

Evaluate model performance.

🤖 Machine Learning Algorithms

1. Logistic Regression

Logistic Regression is a supervised Machine Learning classification algorithm used to predict categorical outcomes. In this project, it is used to classify users into different sleep debt categories.

2. Decision Tree Classifier

Decision Tree Classifier is a supervised Machine Learning algorithm that uses a tree-like structure to make classification decisions based on different input features.

📊 Model Evaluation

The model performance is evaluated using:

Accuracy Score

Confusion Matrix

Classification Report

Precision

Recall

F1-Score

These metrics help measure the classification performance of the Machine Learning model.

📁 Project Structure

Sleep-Debt-Prediction/
│
├── Sleep_Debt_Prediction.ipynb
├── bedtime_screentime_sleep_debt.csv
└── README.md

🚀 How to Run This Project

Step 1: Clone the repository.

git clone YOUR_GITHUB_REPOSITORY_URL

Step 2: Install the required libraries.

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

Step 3: Open Jupyter Notebook.

jupyter notebook

Step 4: Open the Sleep Debt Prediction notebook and execute the cells.

🔮 Future Improvements

Implement additional classification algorithms.

Perform hyperparameter tuning.

Improve model accuracy.

Create interactive sleep analysis dashboards.

Develop a web application for sleep debt prediction.

Deploy the trained Machine Learning model.

📝 Conclusion

This project demonstrates how Machine Learning can be applied to sleep-related data to classify different levels of sleep debt.

By analyzing sleeping habits, screen time, lifestyle factors, and other health-related parameters, the project provides practical experience in data preprocessing, classification, and model evaluation.

Note: This project is developed for educational purposes only and is not intended to provide medical diagnosis or treatment.

👨‍💻 Author

Kathan Upadhyay

Python | Data Analysis | Machine Learning
