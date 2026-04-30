# 👨‍💼 Employee Turnover Analytics using Machine Learning

## 📌 Project Overview
Employee turnover is a major challenge for organizations due to high hiring costs and loss of skilled talent.  
This project aims to **predict employee attrition** using machine learning by analyzing employee behavior, satisfaction, workload, and performance metrics. It also identifies high-risk employee segments and suggests targeted retention strategies.

---

## 📂 Dataset
- Contains employee-level features such as:
  - Satisfaction level
  - Evaluation score
  - Number of projects
  - Average monthly hours
  - Tenure and other HR attributes

---

## 🔍 Exploratory Data Analysis (EDA)
- Moderate correlation found between:
  - Average monthly hours and number of projects (0.42)
- Key insights:
  - Employees with **3–4 projects show lower attrition**
  - Employees with **2 or >6 projects show higher turnover risk**
  - Most employees have satisfaction and evaluation scores between 0.5–1.0

---

##  Clustering Analysis (K-Means)
Employees were grouped into behavioral clusters:

- 🔵 **High Performance – Low Satisfaction**
  - High evaluation but high attrition risk due to dissatisfaction

- 🟠 **High Performance – High Satisfaction**
  - Valuable employees but may leave for career growth opportunities

- 🟢 **Moderate Performance Group**
  - Stable employees with medium satisfaction and evaluation levels

---

## 📊 Model Training & Evaluation

Three classification models were evaluated using 5-fold cross-validation:

| Model | Accuracy |
|------|----------|
| Logistic Regression | 69% |
| Gradient Boosting | 94% |
| Random Forest | **97% (Best Model)** |

- Best model: **Random Forest Classifier**
- Evaluation metrics: Precision, Recall, and F1-score
- Key insight: **Recall is the most important metric for attrition prediction**

---

## 📉 Employee Risk Segmentation
Employees were categorized into risk zones:

- 🟢 Safe Zone: 2100 employees  
- 🟡 Low Risk Zone: 170 employees  
- 🟠 Medium Risk Zone: 117 employees  
- 🔴 High Risk Zone: 603 employees  

---

## 🎯 Retention Strategies
Based on model insights:
- Conduct regular employee engagement surveys  
- Provide career growth and upskilling opportunities  
- Improve manager-employee communication  
- Define clear performance and promotion paths  

---

## 🧰 Tech Stack
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Machine Learning (Classification & Clustering)

---

## 📌 Conclusion
The model effectively identifies employees at risk of attrition. While most employees fall under the safe zone, a significant portion requires targeted retention strategies to reduce turnover and improve workforce stability.

---

## 🚀 Future Improvements
- Deploy model using Flask or Streamlit  
- Integrate real-time HR dashboard  
- Use advanced models like XGBoost or Neural Networks  
- Add explainable AI (SHAP) for better interpretability
