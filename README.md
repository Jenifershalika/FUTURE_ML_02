# FUTURE_ML_02

# 🎫 Support Ticket Classification System

## 📌 Project Overview

This project focuses on building a machine learning model to automatically classify customer support tickets into predefined categories such as **Technical Issues, Billing, Refund, and Account-related queries**.

The system helps organizations reduce manual effort, improve response time, and enhance customer satisfaction.

---

## 🎯 Objectives

* Automate ticket classification using NLP
* Reduce manual workload for support teams
* Improve response time and efficiency
* Generate insights from customer issues

---

## 📂 Dataset Description

The dataset contains customer support ticket information with the following key columns:

* Ticket Subject
* Ticket Description
* Ticket Type (Target Variable)
* Ticket Priority
* Ticket Status
* Customer Satisfaction Rating

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib & Seaborn
* Joblib

---

## 🔄 Project Workflow

1. Data Collection
2. Data Cleaning & Preprocessing
3. Text Processing (Lowercase, Regex Cleaning)
4. Feature Extraction using TF-IDF
5. Model Training (Naive Bayes)
6. Model Evaluation
7. Prediction System
8. Visualization & Insights

---

## 🧹 Data Preprocessing

* Removed special characters
* Converted text to lowercase
* Combined **Ticket Subject + Ticket Description**
* Handled missing values

---

## 🔤 Feature Engineering

* Used **TF-IDF Vectorization** to convert text into numerical features

---

## 🤖 Model Used

* Multinomial Naive Bayes

---

## 📊 Model Evaluation

* Accuracy Score
* Confusion Matrix
* Classification Report

---

## 📈 Visualizations

* Confusion Matrix Heatmap
* Ticket Category Distribution
* Insights on response time and satisfaction

---

## 💾 Model Saving

The trained model and vectorizer are saved using Joblib:

* `ticket_model.pkl`
* `vectorizer.pkl`

---

## 🧪 Sample Prediction

Input:
"Payment failed but amount deducted"

Output:
Billing Issue

---

## 💼 Business Impact

* Faster ticket routing
* Reduced operational cost
* Improved customer satisfaction
* Better resource allocation

---

## 🔍 Key Insights

* Technical issues are the most frequent tickets
* Faster response leads to higher satisfaction
* High-priority tickets are mostly billing-related

---

## 🚀 Future Improvements

* Use advanced models (Logistic Regression, Random Forest)
* Deploy using Flask API
* Integrate with real-time ticketing systems
* Add chatbot for automated responses

---

## 📁 Project Structure

```
├── tickets.csv
├── ticket_model.pkl
├── vectorizer.pkl
├── notebook.ipynb
├── visuals/
│   ├── confusion_matrix.png
│   └── charts.png
└── README.md
```

---

## 📌 Conclusion

This project demonstrates how machine learning and NLP can be applied to automate support systems, improving efficiency and delivering better customer experiences.

---

## 🙌 Acknowledgements

This project is created as part of a data analytics / machine learning learning initiative.

---
JENIFER SHALIKA S
TRAINEE
