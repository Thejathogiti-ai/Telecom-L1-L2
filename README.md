# Telecom-L1-L2
Based on your notebook, this project is much stronger than just "Ridge vs Lasso". You performed data cleaning, handled missing values, treated outliers, engineered features with one-hot encoding, and compared two regularized linear models. The README should emphasize why Ridge performed better and what that means for a telecom business.
📞 Telecom Customer Churn Prediction using Ridge & Lasso Classification
📌 Project Overview
Customer churn is one of the biggest challenges for telecom companies because acquiring a new customer is significantly more expensive than retaining an existing one. The objective of this project is to predict whether a customer is likely to churn based on their demographics, service usage, account details, and subscription information.
To understand the impact of regularization on churn prediction, two linear models were implemented and compared:
Ridge Classification (L2 Regularization)
Lasso Classification (L1 Regularization)
The comparison demonstrates how different regularization techniques affect prediction performance and business usability.
🎯 Business Problem
Telecom companies lose revenue whenever customers discontinue their services. If customers who are likely to churn can be identified in advance, the company can proactively offer discounts, loyalty programs, or personalized retention campaigns.
An accurate churn prediction model helps businesses:
Reduce customer attrition.
Improve customer lifetime value.
Lower acquisition costs.
Focus retention efforts on high-risk customers.
Increase long-term profitability.
📂 Dataset
The dataset contains customer demographic information, subscription details, internet usage, billing information, and service-related attributes along with the customer status indicating whether the customer stayed, joined, or churned.
🛠 Data Preprocessing
Several preprocessing steps were performed before model building to improve data quality.
Removed outliers from numerical features using the IQR method.
Imputed missing values in Average Monthly Long Distance Charges using the mean.
Filled missing values in multiple categorical variables with their respective mode.
Removed unnecessary columns such as Customer ID, Zip Code, Latitude, Longitude, Churn Reason, Total Refunds, Total Extra Data Charges, and Number of Dependents.
Converted the target variable into binary format by mapping:
Stayed → 0
Joined → 0
Churned → 1
Applied One-Hot Encoding to categorical variables.
Combined numerical and encoded categorical features into a final modeling dataset.
Split the dataset into 70% training and 30% testing.
🤖 Models Implemented
Ridge Classification (L2 Regularization)
Ridge Classification penalizes large coefficients while keeping all important features in the model. This helps reduce overfitting without eliminating variables completely.
Lasso Classification (L1 Regularization)
Lasso applies stronger regularization by shrinking some coefficients to zero, effectively performing feature selection. In this project, predicted probabilities were converted into class labels using a threshold of 0.70.
📊 Model Performance Comparison
Metric
Ridge Classification
Lasso Classification
Test Accuracy
91%
74%
Churn Recall
68%
100% (only one predicted churn case)
Overall Performance
Balanced
Poor
Business Suitability
✅ Recommended
❌ Not Recommended
Ridge Classification Results
Test Accuracy: 91%
Precision (Churn): 95%
Recall (Churn): 68%
F1-Score (Churn): 0.79
The Ridge model produced balanced predictions and generalized well on unseen data, making it suitable for identifying churn risk while maintaining overall prediction quality.
Lasso Classification Results
Test Accuracy: 74%
The model predicted almost every customer as non-churn after thresholding, resulting in extremely poor practical performance.
Although regularization reduced model complexity, it also removed too much predictive information, leading to weak classification capability.
🏆 Final Outcome
Among the two models, Ridge Classification significantly outperformed Lasso Classification.
While Lasso simplified the model through aggressive regularization, it failed to classify churn customers effectively after probability thresholding. Ridge preserved important customer information and delivered much stronger predictive performance with 91% testing accuracy, making it the preferred model for this business problem.
💼 Business Implications
Implementing the Ridge Classification model can help telecom companies:
Identify customers with a high probability of leaving.
Launch targeted retention campaigns before customers churn.
Optimize marketing budgets by focusing on high-risk customers.
Improve customer satisfaction through personalized offers.
Reduce revenue loss caused by customer attrition.
Support data-driven customer relationship management strategies.
🧰 Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Ridge Classifier
LassoCV
One-Hot Encoding
📌 Conclusion
This project demonstrates how regularization techniques influence churn prediction performance. Although both Ridge and Lasso are designed to reduce overfitting, their effectiveness depends on the nature of the data. In this case, Ridge Classification retained important predictive information and achieved substantially better performance, making it the most suitable model for supporting customer retention strategies in the telecom industry.
