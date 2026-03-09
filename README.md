# Healthcare Insurance Charges Analysis & Prediction

## Project Overview
This project analyzes 1,338 real patient records to understand what drives 
healthcare insurance costs and uses AI to predict insurance charges with 
86.43% accuracy. Built using Python, SQL and Machine Learning.

## Tools Used
- Python 3.12
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn (AI/Machine Learning)
- SQLite
- Jupyter Notebook
- GitHub

## Dataset
- 1,338 patient records
- 7 columns including age, sex, BMI, smoker status, region and charges
- Source: Kaggle Medical Cost Personal Dataset

## Key Analyses
1. Distribution of Insurance Charges
2. Smoker vs Non-Smoker Charges
3. BMI vs Insurance Charges
4. Age vs Insurance Charges
5. Insurance Charges by Region
6. Average Charges by Age Group
7. AI Feature Importance

## AI Model
- Algorithm: Random Forest Regressor
- R2 Score: 86.43%
- Mean Absolute Error: $2,533.67
- Predicts insurance charges based on patient demographics

## Key Findings
- Smokers pay dramatically higher insurance charges than non-smokers
- Smoking is the single most important factor in predicting insurance costs
- Age is the second most important factor
- High BMI combined with smoking leads to extremely high charges
- Older age groups pay significantly more in insurance charges

## Charts
![Charges Distribution](images/charges_distribution.png)
![Smoker vs Charges](images/smoker_vs_charges.png)
![BMI vs Charges](images/bmi_vs_charges.png)
![Age vs Charges](images/age_vs_charges.png)
![Charges by Region](images/charges_by_region.png)
![Charges by Age Group](images/charges_by_age_group.png)
![Feature Importance](images/feature_importance.png)
