# Customer Churn Analysis – Python Project

An in-depth data analysis project focused on understanding and predicting customer churn using Python. The project explores the patterns, behaviors, and key factors that influence customers to discontinue services.

# Project Overview

This project uses Python to analyze customer data, identify churn patterns, and uncover actionable insights to improve customer retention. It combines Exploratory Data Analysis (EDA), data visualization, and predictive analytics.

🛠 Tools & Technologies

Python

Pandas, NumPy – Data manipulation and cleaning

Matplotlib, Seaborn – Data visualization

Scikit-learn – Modeling and feature analysis (if applied)

Jupyter Notebook – For interactive analysis

# Dataset Overview

The dataset contains customer-level information such as:

Demographics (Gender, SeniorCitizen, Dependents)

Account details (Tenure, Contract type, Payment method)

Services used (Internet, Streaming, Security, Tech Support)

Target variable: Churn (Yes/No)

# Key Analysis Performed

Data Cleaning:

Removed missing values, formatted columns, and encoded categorical variables.

Exploratory Data Analysis (EDA):

Distribution of churn vs non-churn customers.

Churn by gender, contract type, internet service, and monthly charges.

Correlation heatmap for key numerical variables.

Feature Insights:

Customers with month-to-month contracts churn more frequently.

High monthly charges and low tenure strongly correlate with churn.

Customers with multiple add-on services (backup, tech support) show loyalty.

Predictive Modeling (optional if included):

Built a Logistic Regression / Decision Tree model to predict churn.

Evaluated model performance using accuracy, precision, recall, and confusion matrix.

<img width="646" height="285" alt="chart2" src="https://github.com/user-attachments/assets/c7f0d95d-859a-409d-8c6d-4569266f27e1" />

<img width="679" height="510" alt="chart1" src="https://github.com/user-attachments/assets/005e0380-ca42-4b59-b2cd-a29d0d0fef4c" />

# How to Run

Download the CustomerChurnAnalysis.ipynb file.

Open in Jupyter Notebook or VS Code (with Jupyter extension).

Run all cells sequentially to reproduce the results.

Modify the dataset or visualizations as desired.

# Key Learnings

Performing full EDA using Pandas and Seaborn

Identifying business insights from customer behavior

Building an interpretable churn prediction workflow

Visual storytelling with data

# Future Enhancements

Integrate predictive modeling with dashboards (Power BI / Streamlit)

Automate churn alerts using Python scripts

Experiment with Random Forest or XGBoost for better accuracy
