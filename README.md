# ❤️ Heart Disease Data Analysis & Preprocessing

## Project Overview
This project performs Exploratory Data Analysis (EDA) and data preprocessing on a heart disease dataset to understand patterns related to cardiovascular disease. The dataset is cleaned, visualized, and transformed to prepare it for machine learning models that can predict the likelihood of heart disease.

## Objectives
- Understand patterns in heart disease data
- Perform data cleaning and preprocessing
- Handle incorrect or missing values
- Perform data visualization and analysis
- Convert categorical features into numerical format
- Apply feature scaling for machine learning readiness

## Dataset Features
The dataset contains medical attributes of patients such as:

- Age: Age of the patient
- Sex: Gender of the patient
- ChestPainType: Type of chest pain
- RestingBP: Resting blood pressure
- Cholesterol: Serum cholesterol level
- FastingBS: Fasting blood sugar
- MaxHR: Maximum heart rate achieved
- ExerciseAngina: Exercise induced angina
- Oldpeak: ST depression induced by exercise
- ST_Slope: Slope of peak exercise ST segment
- HeartDisease: Target variable (0 = No disease, 1 = Disease)

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading
The dataset is loaded using Pandas.

### 2. Data Exploration
Initial exploration includes:
- Viewing dataset structure
- Checking data types
- Statistical summaries

### 3. Data Cleaning
- Checked for duplicate records
- Handled invalid values such as 0 cholesterol and 0 blood pressure
- Replaced incorrect values using mean imputation

### 4. Exploratory Data Analysis
Visualization techniques used:
- Histograms
- Count plots
- Box plots
- Violin plots
- Correlation heatmap

These visualizations help understand relationships between features and heart disease.

### 5. Feature Engineering
Categorical variables were converted using One-Hot Encoding to make them usable for machine learning models.

### 6. Feature Scaling
Numerical features were standardized using StandardScaler to bring all features to the same scale.
