# 📊 Customer Churn Analysis Using Machine Learning

## 🚀 Overview

Customer churn is a critical problem for businesses, as losing customers directly impacts revenue and growth. This project aims to analyze customer data and build a machine learning model to predict whether a customer is likely to churn.

---

## 🎯 Objective

To develop a predictive model that identifies customers at risk of churn using demographic, billing, and service-related features.

---

## 📂 Dataset

The dataset used is the **Telco Customer Churn Dataset**.

### 🔹 Features include:

* Customer demographics (Gender, Senior Citizen, Tenure)
* Account information (Contract type, Payment method)
* Service details (Internet service, Tech support, Online security)
* Billing details (Monthly Charges, Total Charges)

### 🎯 Target Variable:

* **Churn** (Yes = Customer left, No = Customer stayed)

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas & NumPy
* Matplotlib & Seaborn 📊
* Scikit-learn 🤖
* Google Colab

---

## 🔄 Project Workflow

### 1. Data Preprocessing

* Converted `TotalCharges` to numeric format
* Handled missing values using mean imputation
* Encoded categorical variables
* Scaled numerical features

---

### 2. Exploratory Data Analysis (EDA)

* Analyzed churn distribution
* Compared contract types with churn rate
* Visualized correlations using heatmaps
* Studied revenue impact

---

### 3. Model Building

The following classification models were trained:

* Logistic Regression
* Decision Tree
* Random Forest

---

### 4. Model Evaluation

Models were evaluated using:

* Accuracy
* Precision & Recall
* Confusion Matrix

---

## 📈 Model Performance

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 81.76%      |
| Decision Tree       | 72.32%      |
| Random Forest       | 79.98%      |

👉 **Best Model:** Logistic Regression (highest accuracy)

---

## 🔍 Model Insights

Although Random Forest is a more complex model, Logistic Regression performed slightly better in this case.

This suggests that:

* The dataset has relatively linear relationships
* Simpler models can perform better than complex ones
* Logistic Regression avoids overfitting in this scenario

Additionally, Logistic Regression is preferred due to:

* High interpretability
* Faster training time
* Competitive performance

---

## ⭐ Key Findings

* Customers with **monthly contracts** have the highest churn rate
* Higher **monthly charges** increase churn probability
* Customers with **short tenure** are more likely to churn
* Long-term customers are more loyal

---

## 💡 Business Insights

* Contract type is a major factor influencing churn
* Pricing strategy significantly impacts customer retention
* Early-stage customers require more engagement

---

## 🚀 Recommendations

* Offer discounts for long-term (yearly) subscriptions
* Improve onboarding experience for new customers
* Provide loyalty rewards for long-term customers
* Identify high-risk customers and target them with retention strategies

---

## 🔮 Future Scope

* Perform hyperparameter tuning for better accuracy
* Use advanced models like XGBoost
* Deploy the model using Streamlit for real-time predictions

---

## 📁 Project Structure

```
Customer-Churn-Analysis/
│
├── Customer_Churn_Analysis.ipynb
├── Telco_Customer_Churn.csv
└── README.md
```

---

## 📌 Conclusion

This project successfully predicts customer churn using machine learning techniques. Logistic Regression achieved the best performance with 81% accuracy.

The insights derived from this analysis can help businesses take proactive measures to reduce churn and improve customer retention.

---

## 🙌 Author

**Anany Kanjolia**
B.Tech ECE | Aspiring Data Analyst / Data Scientist

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
