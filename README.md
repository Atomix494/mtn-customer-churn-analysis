# Customer Churn Analysis in MTN Nigeria

## Project Overview
This project analyzes **customer churn behavior** in **MTN Nigeria** using data analytics and machine learning. The main goal is to understand factors that contribute to customer churn and to develop a predictive model capable of identifying customers likely to stop using MTN services.  

A **logistic regression model** was implemented, achieving an initial accuracy of **72.82%**. However, deeper evaluation through a **classification report** and **confusion matrix** revealed challenges with class imbalance — the model struggled to predict the minority churn class effectively.  

This study provides insights into customer behavior, satisfaction, and service usage, offering data-driven recommendations to improve retention strategies.

---

## Objectives
- Explore and analyze customer data using **Exploratory Data Analysis (EDA)**
- Identify key factors that influence churn among MTN customers
- Build a **predictive model** using **Logistic Regression**
- Evaluate model performance using **accuracy, precision, recall, F1-score**, and **confusion matrix**
- Recommend actionable business strategies to reduce churn and increase customer loyalty

---

## Methodology
1. **Data Preprocessing**  
   - Cleaned and prepared the dataset for analysis  
   - Key features: `Total Revenue`, `Satisfaction Rate`, `Unit Price`, `Data Usage`, `Age`, `Gender`, `Device Type`, and `Churn Status`  

2. **Exploratory Data Analysis (EDA)**  
   - Used visualizations to explore relationships between features  
   - Discovered trends in **device type**, **plan preference**, and **demographics**

3. **Modeling**  
   - Split dataset into **training (80%)** and **testing (20%)** sets  
   - Trained a **Logistic Regression model** to predict churn  

4. **Evaluation**  
   - Initial Accuracy: **72.82%**  
   - Classification Report and Confusion Matrix revealed that model performance suffered due to dataset imbalance (majority class dominance)

---

## Key Insights
- **Churn Rate:** Around **30%** of customers stopped using MTN services in Q1 2025  
- **Device Type:** Mobile SIM Cards showed the highest churn rate but also had the largest base of loyal customers  
- **Popular Plan:** The **60GB Monthly Broadband Plan** was the most subscribed plan among active users  
- **Demographics:** Younger customers (under 50) and **female customers** showed higher churn tendencies  
- **Model Limitation:** Logistic Regression predicted the majority class better, highlighting a need for **data balancing** or alternative models like **Random Forest** or **SMOTE-based resampling**

---

## Results Summary
| Metric | Value |
|:--------|:------:|
| **Model Used** | Logistic Regression |
| **Accuracy** | 72.82% |
| **Precision (No Churn)** | 0.73 |
| **Recall (No Churn)** | 1.00 |
| **F1-Score (No Churn)** | 0.84 |
| **Precision (Churn)** | 0.00 |
| **Recall (Churn)** | 0.00 |
| **F1-Score (Churn)** | 0.00 |


