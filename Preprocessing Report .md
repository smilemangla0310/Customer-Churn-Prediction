### **# Preprocessing Report – Customer Churn Prediction**



\## 1. Data Overview

The dataset contains customer demographic and subscription information used to predict churn.



Target Variable:

\- Churn (0 = No, 1 = Yes)



---



\## 2. Data Cleaning



\- Removed duplicate rows

\- Handled missing values using:

&nbsp; - fillna(0) for numeric columns

\- Converted Churn column into binary format (Yes=1, No=0)



---



\## 3. Encoding Methods (3 Implemented)



1\. Label Encoding

&nbsp;  - Applied to binary categorical columns



2\. One-Hot Encoding

&nbsp;  - Applied to multi-category columns

&nbsp;  - Used drop='first' to avoid dummy variable trap

&nbsp;  - Used handle\_unknown='ignore' to prevent test-time errors



3\. Target Mapping (Binary conversion)

&nbsp;  - Churn converted into numeric values



---



\## 4. Scaling Techniques (2 Applied)



1\. StandardScaler

&nbsp;  - Standardized numerical columns

&nbsp;  - Mean-centered with unit variance



2\. MinMaxScaler (Experimented)

&nbsp;  - Scaled values between 0 and 1

&nbsp;  - Used for compatibility with chi-square feature selection



---



\## 5. Outlier Detection



Used IQR method:



Q1 = 25th percentile  

Q3 = 75th percentile  

IQR = Q3 - Q1  



Filtered values outside:

(Q1 - 1.5\*IQR) to (Q3 + 1.5\*IQR)



---



\## 6. Feature Selection



Used:

\- SelectKBest with f\_classif

\- Selected top 10 predictive features



---



\## 7. Data Splitting



Train-Test Split:

\- 80% Training

\- 20% Testing

\- random\_state=42 for reproducibility



---



\## 8. Final Pipeline



Complete Scikit-Learn Pipeline including:

\- Preprocessing

\- Feature Selection

\- Logistic Regression Classifier



Model saved using joblib.

