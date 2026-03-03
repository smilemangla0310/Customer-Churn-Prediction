### **# Feature Engineering Documentation – Customer Churn**



\## Overview

New features were created to enhance model predictive power.



---



\## Engineered Features (5+)



\### 1. AvgCharges

TotalCharges / (Tenure + 1)



Purpose:

Measures average spending behavior.



---



\### 2. ChargeRatio

MonthlyCharges / (TotalCharges + 1)



Purpose:

Identifies customers with disproportionate billing patterns.



---



\### 3. TenureGroup

Tenure grouped into bins:

\- 0–12 months

\- 12–24 months

\- 24–48 months

\- 48–72 months



Purpose:

Segment customers by lifecycle stage.



---



\### 4. HighSpender

1 if MonthlyCharges above median

0 otherwise



Purpose:

Flag high revenue customers.



---



\### 5. LongTermCustomer

1 if Tenure > 24 months

0 otherwise



Purpose:

Identify stable long-term customers.



---



\## Feature Importance Insights



Top drivers of churn included:

\- Tenure

\- MonthlyCharges

\- Contract type

\- Payment method

\- HighSpender flag



---



\## Business Insight



Customers with:

\- Short tenure

\- High monthly charges

\- Month-to-month contracts



are more likely to churn.



Retention strategies should focus on these segments.

