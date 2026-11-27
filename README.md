# Smart Loan Approval & Risk Analysis System

## 📌 Project Overview

The Smart Loan Approval & Risk Analysis System is a machine learning-based project designed to predict loan default risk and support intelligent loan approval decisions.

The project uses mathematical concepts, statistical techniques and machine learning algorithms to analyse customer financial information, credit history and repayment behaviour.

The system generates a risk score and classifies loan applications into three categories: Approve, Manual Review and Reject.

## 🎯 Project Objectives

- Predict the probability of loan default.
- Identify high-risk and low-risk borrowers.
- Perform customer segmentation using K-Means clustering.
- Reduce data dimensionality using PCA.
- Handle class imbalance using SMOTE.
- Compare multiple machine learning models.
- Support data-driven loan approval decisions.

## 📊 Dataset

The project uses the Home Credit Default Risk dataset available on Kaggle.

- Total loan applications: 307,511
- Previous credit records: 1,716,428
- Engineered features: 11
- Default rate: 8.07%

Dataset Link: [Home Credit Default Risk](https://www.kaggle.com/c/home-credit-default-risk)

## 🛠️ Technologies & Tools Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Imbalanced-learn

## 🧠 Machine Learning Algorithms & Techniques

- Principal Component Analysis (PCA)
- K-Means Clustering
- Logistic Regression
- Random Forest
- XGBoost
- Synthetic Minority Over-sampling Technique (SMOTE)

## ⚙️ Project Methodology

1. Data Collection and Integration
2. Data Cleaning and Preprocessing
3. Feature Engineering
4. Data Standardization
5. Dimensionality Reduction using PCA
6. Customer Segmentation using K-Means
7. Handling Class Imbalance using SMOTE
8. Model Training and Evaluation
9. Risk Score Generation
10. Loan Approval Decision

## 📈 Model Performance

Machine Learning Model | Accuracy | Default Recall 
Logistic Regression (Balanced) | 55% | 61% 
Random Forest | 79% | 30% 
XGBoost | 83% | 22% 

Random Forest with SMOTE was selected as the final model to balance overall accuracy and default detection.

### Final Model Results

- Accuracy: 79%
- Recall: 30%
- Precision: 14%
- ROC-AUC Score: 0.619

## 💳 Loan Risk Classification

Score | Risk Category | Decision 
70–100 | Low Risk | Approve 
55 to below 70 | Medium Risk | Manual Review 
Below 55 | High Risk | Reject 

## 🔍 Key Findings

- PCA reduced 11 features to 7 principal components while retaining 89.9% of the variance.
- K-Means clustering was used to explore customer segments and identify extreme outliers.
- The number of previous loans was the most influential feature in the final model.
- SMOTE helped address the class imbalance problem.
- Random Forest provided a trade-off between accuracy and default detection.

## 🌍 Real-World Applications

- Banking and financial institutions
- Credit risk assessment
- Loan application screening
- FinTech platforms
- Credit card risk management
- Microfinance institutions

## 📊 Project Visualizations & Results

### 1. Loan Outcome Distribution

![Loan Outcome](images/loan%20outcome.png)

### 2. PCA and Customer Segmentation

![PCA and Customer Segmentation](images/PCS%20and%20Cutomer%20Segmentation.png)

### 3. Model Performance Comparison

![Model Comparison](images/Model%20Comparision.png)

### 4. Confusion Matrix

![Confusion Matrix](images/Confusion%20Matrix.png)

### 5. Risk Scoring and Decision Engine

![Risk Score](images/RIsk%20Score%20.png)

### 6. Final Loan Prediction Output

![Loan Prediction](images/Prediction.png)


## 📂 Project Files
Project Code and Output – HTML Loan_Risk_Analysis.html
Project Presentation – PPT Smart_Loan_Risk_Presentation.pptx

## ⚠️ Project Limitations

- The final model misses approximately 70% of actual defaulters.
- Limited precision and moderate ROC-AUC performance.
- Limited input features.
- Risk thresholds are heuristic and probabilities are not calibrated.
- Further validation and fairness assessment are required before real-world deployment.

## 🚀 Future Scope

- Improve model accuracy and default detection.
- Implement advanced feature engineering.
- Integrate explainable AI using SHAP.
- Improve probability calibration.
- Develop an interactive web application.
- Implement model drift and fairness monitoring.

## 📝 Conclusion

This project demonstrates the practical application of mathematics, statistics and machine learning in the financial sector. It provides an end-to-end academic prototype for loan default prediction, customer segmentation and credit risk assessment.

The project was developed for educational and academic purposes and is not intended for production lending decisions.
