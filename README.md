# Task 2: Credit Risk Prediction (Loan Approval Prediction)

## Overview
This task aims to predict whether a loan applicant is likely to default on a loan based on historical loan application data. This is a binary classification problem that uses machine learning techniques to assess credit risk.

## Objective
The main objectives of this task are to:
- Load and preprocess loan application data
- Perform exploratory data analysis on loan features
- Clean and prepare data for model training
- Handle missing values and categorical variables
- Train multiple classification models
- Evaluate model performance using various metrics
- Analyze model predictions and accuracy

## Dataset Description
The dataset contains:
- **Training data**: Historical loan applications with outcomes
- **Test data**: New loan applications to predict
- **Features**: Various applicant characteristics (income, employment, credit history, etc.)
- **Target**: Loan approval/default status (binary classification)

## Data Files
- `X_train.csv` - Training features
- `Y_train.csv` - Training target labels
- `X_test.csv` - Test features
- `Y_test.csv` - Test target labels

## Key Libraries Used
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computations
- `matplotlib` & `seaborn` - Data visualization
- `scikit-learn` - Machine learning algorithms and evaluation metrics

## Code Structure

### 1. **Data Loading**
   - Import required libraries
   - Load training and test datasets from CSV files
   - Check dataset shapes and sizes

### 2. **Data Preprocessing**
   - Flatten target variables
   - Remove non-predictive columns (e.g., Loan_ID)
   - Handle categorical variables using one-hot encoding
   - Ensure feature alignment between train and test sets

### 3. **Exploratory Data Analysis**
   - Examine data types and structure
   - Analyze feature distributions
   - Identify missing values
   - Explore relationships between features and target

### 4. **Model Training**
   - Train Logistic Regression classifier
   - Train Decision Tree classifier
   - Compare different model architectures

### 5. **Model Evaluation**
   - Calculate accuracy scores
   - Generate confusion matrices
   - Visualize model performance
   - Compare predictions with actual labels

## Key Algorithms
- **Logistic Regression**: Fast, interpretable linear classifier
- **Decision Tree Classifier**: Non-linear classifier with feature importance

## Output
The notebook produces:
- Data statistics and distributions
- Model accuracy scores
- Confusion matrices for performance analysis
- Comparative evaluation of different models

## Files
- `loan_prediction.ipynb` - Main notebook with complete analysis and model training
- `X_train.csv`, `Y_train.csv` - Training dataset
- `X_test.csv`, `Y_test.csv` - Test dataset
