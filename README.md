# Loan Prediction Using Machine Learning

### Predicting Loan Approval Using Applicant Information and Logistic Regression

##  Project Overview

This project focuses on predicting whether a loan application is likely to be approved or rejected based on applicant information such as income, credit history, marital status, education, dependents, and property area.

The project follows an end-to-end machine learning workflow, including data preprocessing, exploratory data analysis, feature selection, model development, evaluation, and prediction.

##  Business Problem

Financial institutions receive numerous loan applications and need to evaluate applicants based on different financial and personal factors.

Manually assessing every application can be time-consuming. This project explores how machine learning can support the loan approval prediction process by identifying patterns in historical applicant data.

##  Project Objectives

- Analyze historical loan application data.
- Understand factors associated with loan approval.
- Perform data cleaning and exploratory analysis.
- Identify relevant features for prediction.
- Build a Logistic Regression classification model.
- Evaluate model performance using classification metrics.
- Demonstrate loan prediction using a saved model.

##  Dataset Information

- **Dataset Source:** Kaggle
- **Dataset File:** `loan_data_set.csv`
- **Original Records:** 614
- **Original Columns:** 13
- **Records After Missing-Value Removal:** 529

### Dataset Features

| Feature | Description |
|---|---|
| Loan_ID | Unique loan application identifier |
| Gender | Applicant gender |
| Married | Marital status |
| Dependents | Number of dependents |
| Education | Education level |
| Self_Employed | Employment status |
| ApplicantIncome | Applicant income |
| CoapplicantIncome | Co-applicant income |
| LoanAmount | Requested loan amount |
| Loan_Amount_Term | Loan repayment term |
| Credit_History | Credit history indicator |
| Property_Area | Property location category |
| Loan_Status | Loan approval status (target) |

##  Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Power BI
- Pickle

##  Project Workflow

### 1. Data Preprocessing

- Imported the dataset using Pandas.
- Inspected dataset structure and data types.
- Identified missing values.
- Removed records containing missing values using `dropna()`.
- Prepared the dataset for further analysis.

### 2. Exploratory Data Analysis (EDA)

**Univariate Analysis**
- Identified quantitative and qualitative variables.
- Calculated mean, median, mode and percentiles.
- Examined interquartile range (IQR).
- Investigated potential outliers.
- Analyzed skewness and kurtosis.

**Bivariate Analysis**

Explored relationships between loan approval status and:
- Applicant income
- Credit history
- Employment type
- Education level
- Loan amount
- Property area
- Marital status
- Total applicant income
- Number of dependents

Used Seaborn visualizations to understand patterns in the data.

### 3. Feature Selection

Applied feature selection techniques, including:
- Chi-Square test
- SelectKBest
- ANOVA F-test

The final Logistic Regression model used these five selected input features:

1. Credit_History
2. Married_Yes
3. Dependents_2
4. Education_Not Graduate
5. Property_Area_Semiurban

### 4. Model Development

**Algorithm:** Logistic Regression

- Separated independent and dependent variables.
- Applied an 80:20 train-test split.
- Used StandardScaler for feature scaling.
- Applied GridSearchCV for hyperparameter tuning.
- Used 5-fold cross-validation.
- Optimized using macro F1-score.

**Hyperparameter Search:**
- C: 0.1, 1, 10
- Class weights: None, Balanced
- Penalty: L2
- Solvers: lbfgs, liblinear, newton-cg

### 5. Model Evaluation

Evaluated the model using:
- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

**Model Performance:**

| Metric | Result |
|---|---:|
| Accuracy | 83.02% |
| Weighted F1-Score | 81.14% |
| ROC-AUC | 0.8553 |

**Confusion Matrix:**

| | Predicted Rejected | Predicted Approved |
|---|---:|---:|
| Actual Rejected | 16 | 17 |
| Actual Approved | 1 | 72 |

### 6. Model Deployment

- Saved the trained Logistic Regression model using Pickle.
- Loaded the saved model for prediction.
- Implemented an applicant input-based prediction interface.
- Demonstrated the loan approval prediction process.

##  Power BI Dashboard

Developed a Power BI dashboard to visualize loan application information and approval status.

Dashboard highlights:
- Total loan applications displayed: 41
- Approved loans displayed: 34
- Rejected loans displayed: 7
- Loan approval distribution
- Property-area analysis
- Applicant income and loan-term visualization

##  Key Findings

- Credit history was included as an important feature in the final prediction model.
- Applicant and co-applicant income were explored to understand income-related patterns.
- Loan approval patterns were analyzed across property areas and applicant characteristics.
- The final Logistic Regression model achieved 83.02% test accuracy on the selected features.

##  Business Recommendations

- Use applicant information as supporting input for loan assessment.
- Review credit history carefully as part of the evaluation process.
- Analyze income and repayment-related information before making lending decisions.
- Use historical application patterns to support better risk assessment.
- Combine model predictions with proper financial verification and human review.

##  Limitations

- The model uses a limited set of selected applicant features.
- Missing-value records were removed rather than imputed in the final modeling workflow.
- The model was trained on a historical dataset and may not represent current lending conditions.
- Predictions should be treated as decision-support outputs, not automatic loan approval decisions.

##  Project Structure

```text
Loan-Prediction-Using-Machine-Learning/
│
├── Dataset/
│   └── loan_data_set.csv
│
├── Notebooks/
│   ├── 1.Preprocessing.ipynb
│   ├── 2.univariate.ipynb
│   ├── 3.Bivariate.ipynb
│   ├── 4.FeatureSelection-Copy1.ipynb
│   ├── 5.Model Creation-Copy1.ipynb
│   └── 6.Deployment.ipynb
│
├── Dashboard/
│   └── Loan_Prediction_Dashboard.pbix
│
├── Images/
│   ├── loan_prediction_dashboard.png
│   └── loan_prediction_input.png
│
├── model_logistic_Classification.sav
│
└── README.md
```

##  Future Improvements

- Explore additional classification algorithms.
- Improve model performance through further experimentation.
- Evaluate feature importance and prediction reliability.
- Improve deployment preprocessing and input validation.
- Integrate a more robust prediction interface.

##  Conclusion

This project demonstrates an end-to-end loan prediction workflow using Python and Machine Learning.

Through data preprocessing, exploratory analysis, feature selection, and Logistic Regression, the project explores how historical applicant information can be used to predict loan approval outcomes.

The Power BI dashboard provides an additional visual overview of loan application patterns, while the saved model demonstrates a basic prediction workflow.
