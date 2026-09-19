# Bank Loan Default Prediction / Return Categorization
Machine Learning project focused on predicting return categories using financial ratios from a multi-year company dataset.

## Project Overview
This project applies multiple classification algorithms to predict the return category (`retcat`) of companies based on key financial indicators such as Price-to-Earnings, Price-to-Sales, Price-to-Book Value, and Price-to-Cash Flow ratios. The goal is to evaluate which models perform best in classifying positive and negative return outcomes.

### Objectives
- Clean and preprocess financial panel data
- Apply multiple classification models for return categorization
- Compare model performance using accuracy, classification reports, and confusion matrices
- Identify the most effective algorithm for this prediction task

## Tools & Technologies

- **Python** (Pandas, NumPy)
- **Scikit-learn** (Logistic Regression, Decision Tree, Random Forest, SVM, KNN, Naive Bayes)
- **Data Preprocessing**: StandardScaler, LabelEncoder, SimpleImputer

## Dataset

- **Source**: USA-RV Dataset
- **Features**:
  - PriceEarnings
  - PriceSales
  - PriceBV (Price-to-Book Value)
  - PriceCF (Price-to-Cash Flow)
  - Companycode
  - Year
- **Target Variable**: `retcat` (Return Category: -1 or 1)

## Project Workflow

1. **Data Preprocessing**
   - Handled missing values using median imputation
   - Encoded the target variable
   - Standardized features using StandardScaler
   - Split data into training and testing sets (70/30)

2. **Model Training & Evaluation**
   - Trained and evaluated the following models:
     - Logistic Regression
     - Decision Tree
     - Random Forest
     - Support Vector Machine (SVM)
     - K-Nearest Neighbors (KNN)
     - Naive Bayes
   - Used Stratified K-Fold Cross-Validation
   - Compared models using Accuracy, Classification Report, and Confusion Matrix

## Key Results

- Multiple classification models were tested to identify the best-performing algorithm for return categorization.
- Random Forest and other ensemble methods were evaluated for balancing precision and recall.
- Cross-validation was applied to ensure more reliable performance estimates.

## Skills Demonstrated

- Data Cleaning & Preprocessing
- Feature Scaling & Encoding
- Supervised Machine Learning (Classification)
- Model Evaluation & Comparison
- Cross-Validation Techniques

## How to Use

1. Clone this repository
2. Install the required libraries:
   ```bash
   pip install pandas numpy scikit-learn

Feel free to star this repository if you find it useful!   
