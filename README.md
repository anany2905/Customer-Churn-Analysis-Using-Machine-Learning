# 📊 Customer Churn Analysis Using Machine Learning

## 🚀 Overview

This project focuses on predicting customer churn using machine learning techniques. Customer churn refers to customers who stop using a company's services. Identifying such customers helps businesses take proactive measures to improve retention.

---

## 🎯 Objective

To build a predictive model that identifies customers likely to churn based on demographic, billing, and service-related features.

---

## 📂 Dataset

The dataset used is the **Telco Customer Churn Dataset**.

### 🔹 Features include:

* Customer demographics (Gender, Senior Citizen, Tenure)
* Account information (Contract type, Payment method)
* Service details (Internet service, Online security, Tech support)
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

* Handled missing values
* Converted data types
* Encoded categorical variables
* Scaled numerical features

---

### 2. Exploratory Data Analysis (EDA)

* Analyzed churn distribution
* Studied contract type vs churn
* Created correlation heatmaps
* Evaluated revenue impact

---

### 3. Model Building

Trained multiple classification models:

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

👉 **Best Model:** Random Forest (highest accuracy)

---

## ⭐ Key Findings

* Customers with **monthly contracts** have higher churn rates
* Higher **monthly charges** increase churn probability
* Customers with **short tenure** are more likely to churn
* Long-term customers show higher loyalty

---

## 💡 Business Insights

* Customer retention is highly influenced by contract type
* Pricing strategies play a major role in churn
* Early-stage customers require more engagement

---

## 🚀 Recommendations

* Offer discounts for long-term (yearly) subscriptions
* Improve onboarding experience for new customers
* Provide loyalty rewards for long-term users
* Target high-risk customers with personalized offers

---

## 🔮 Future Scope

* Hyperparameter tuning to improve model performance
* Use advanced models like XGBoost
* Deploy model using Streamlit for real-time predictions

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

This project successfully predicts customer churn using machine learning techniques. The insights derived can help businesses reduce churn and improve customer retention strategies.

---

## 🙌 Author

**Anany Kanjolia**
B.Tech ECE | Aspiring Data Analyst / Data Scientist

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
