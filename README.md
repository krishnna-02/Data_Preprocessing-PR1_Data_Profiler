# 📊 Data Profiler: Customer Churn Analysis

> **Raw data → Clean data → Insights.**
> A complete data preprocessing, EDA and profiling project on customer purchase behaviour, built to answer one question: *why do customers leave?*

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

A consumer insights company has collected customer purchase data from multiple sources (CSV, JSON, SQL and API). As a **Junior Data Analyst**, my job is to make this data **machine-learning ready** and to frame a **customer churn prediction** problem.

This project covers the full early stage of a data science workflow:

| Stage | What was done |
|---|---|
| 📚 Fundamentals | Data analysis, project planning, ML problem framing, tensors |
| 📥 Data Acquisition | Loading data from different formats |
| 🧹 Data Cleaning | Duplicates, missing values, wrong data types, inconsistent text |
| 🔍 EDA | Univariate, bivariate and multivariate analysis with charts |
| 🧾 Profiling | Automated profiling report with data quality warnings |

---

## 🎯 Problem Statement

> **Predict whether a customer will churn (leave the company) based on purchase behaviour.**

- **Type:** Supervised Learning, Binary Classification
- **Target variable:** `Churn` (1 = customer left, 0 = customer stayed)
- **Key metrics to use later:** Accuracy, Precision, **Recall**, F1-score

---

## 🗂️ Dataset

A realistic customer dataset created for this project, with real-world problems added on purpose (missing values, duplicates, wrong data types) so that the cleaning steps are meaningful.

| Property | Value |
|---|---|
| Raw size | 1015 rows × 18 columns |
| Size after cleaning | 1000 rows × 16 columns |
| Target | `Churn` (about **34%** customers churned) |
| Formats available | `.csv` and `.json` |

<details>
<summary><b>📖 Column description (click to open)</b></summary>

| Column | Description |
|---|---|
| `CustomerID` | Unique ID of the customer |
| `Customer_Name` | Name of the customer *(dropped, not useful)* |
| `Age` | Age in years |
| `Gender` | Male / Female |
| `City` | City of the customer |
| `Membership` | Basic / Silver / Gold / Platinum |
| `Signup_Date` | Date when the customer joined |
| `Tenure_Months` | Months since signup |
| `Income` | Yearly income in ₹ |
| `Purchases` | Total number of purchases |
| `Avg_Order_Value` | Average value of one order |
| `Last_Purchase_Days_Ago` | Days since the last purchase |
| `Payment_Method` | UPI, Credit Card, Debit Card, Net Banking, Cash on Delivery |
| `Discount_Used` | 1 if discount was used, else 0 |
| `Complaints` | Number of complaints made |
| `Satisfaction_Score` | Rating from 1 to 5 |
| `Referral_Code` | Random code *(dropped, not useful)* |
| `Churn` | **Target:** 1 = left, 0 = stayed |

</details>

---

## 🧹 Data Cleaning Summary

| Problem found | Solution used |
|---|---|
| 15 duplicate rows | `drop_duplicates()` |
| Missing values in Age, Income, Gender, City, Avg_Order_Value, Satisfaction_Score | Median for numbers, mode for text |
| Gender written in different ways (`Male`, `male`, `F`...) | Converted to only `Male` / `Female` |
| Income stored as text (e.g. `"450,000"`) | Removed commas and converted to number |
| `Signup_Date` stored as text | Converted to `datetime` |
| `Age` stored as float | Converted to `int` |
| Irrelevant columns | Dropped `Referral_Code` and `Customer_Name` |

**Result:** 0 missing values, 0 duplicates, correct data types ✅

---

## 🔍 Key Findings from EDA

1. **Purchases is the strongest signal.** Customers who stayed made about **13.2** purchases on average, while customers who left made only about **9.7**. (Correlation with churn: **-0.36**)
2. **Inactive customers leave more.** More days since the last purchase means higher churn (**+0.28**).
3. **Complaints hurt.** More complaints means more churn (**+0.25**), and complaints also reduce satisfaction score (**-0.30**).
4. **Income does not decide churn.** Average income of churned and non-churned customers is almost the same (about ₹5.1 lakh).
5. **Gender has no effect on buying.** Males average 12.09 purchases and females 11.99.
6. **Income is right-skewed.** Most customers earn below ₹6.3 lakh, and a few high earners create outliers.
7. **Higher income means bigger orders.** Income and Avg_Order_Value have a correlation of **0.44**.

> 💡 **Business idea:** Customers with *low purchases + long gap since last purchase + complaints* are the most at-risk. The company can target them with offers before they leave.

---

## 📸 Visualizations

### Univariate analysis: distribution of Age, Income and Purchases
<img width="1526" height="400" alt="univariate_distribution" src="https://github.com/user-attachments/assets/bf8840de-07e2-4893-9a1b-2a67459b2f58" />


### Boxplots: checking outliers
<img width="1521" height="345" alt="univariate_boxplots" src="https://github.com/user-attachments/assets/1e275a32-b433-4b96-9a6b-2df8504a0246" />


### Bivariate analysis: Income vs Churn
<img width="1525" height="563" alt="bivariate_income_vs_churn" src="https://github.com/user-attachments/assets/b6583689-ff84-4603-9116-d22a8fad2a31" />


### Multivariate analysis: correlation heatmap
<img width="928" height="807" alt="multivariate_correlation_heatmap" src="https://github.com/user-attachments/assets/ced36f8c-1c06-4be1-98bf-f707b9b7fb92" />


---

## 🛠️ Tech Stack

- **Python 3**
- **Pandas & NumPy:** data handling
- **Matplotlib & Seaborn:** visualization
- **ydata-profiling:** automated profiling report
- **Jupyter Notebook:** development

---

## 📁 Repository Structure

```
Data_Profiler_Project/
├── README.md
├── Data_Profiler.ipynb              # Main notebook (Part A to Part E)
├── Data_Profiler_Part_A.pdf         # Theory: data analysis, tensors, ML problem
├── customer_churn_dataset.csv       # Raw dataset
├── customer_churn_dataset.json      # Same dataset in JSON format     
└── screenshots/                     # EDA charts and outputs
    ├── 01_univariate_distribution.png
    ├── 02_univariate_boxplots.png
    ├── 03_bivariate_income_vs_churn.png
    └── 04_multivariate_correlation_heatmap.png
```

---

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. **Install the required libraries**
   ```bash
   pip install pandas numpy matplotlib seaborn ydata-profiling jupyter
   ```
3. **Open the notebook**
   ```bash
   jupyter notebook Data_Profiler.ipynb
   ```
4. **Run all cells** (`Kernel → Restart & Run All`). Keep the dataset files in the same folder as the notebook.

---

## 📚 What I Learned

- Real data is messy. Most of the time in a project goes into **cleaning**, not modelling.
- Choosing **median vs mean** matters when data is skewed.
- A **correlation heatmap** quickly shows which features are useful and which are not.
- **Tensors** (scalar, vector, matrix, 3D tensor) are the base structure of ML data.
- Profiling reports help to find data quality issues before building a model.

---

## 🚀 Future Scope

- Feature engineering (encoding categorical columns, scaling numerical columns)
- Train models such as Logistic Regression and Random Forest
- Handle class imbalance and tune the model for better **Recall**
- Build a small dashboard to show at-risk customers

---

## 👤 Author

**Your Name**
BSc (IT), Semester 6
Enrollment No: `__________`

⭐ If you found this project helpful, feel free to star the repository!
