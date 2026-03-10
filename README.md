# 📊 challenge-telecom-X

**Challenge Telecom X: Data analysis project focused on Customer Churn Intelligence. Performs full ETL, feature engineering and statistical correlation to identify business-critical retention drivers.**

---

## 🏷️ About the project

This repository contains a complete end-to-end Data Science project divided into two main phases. The ultimate goal is to provide data-driven insights to support retention strategies and build a robust Machine Learning pipeline to forecast which customers are at high risk of canceling their subscriptions.

---

## 📈 Part 1: Exploratory Data Analysis (EDA) & ETL

The first phase focuses on identifying the root causes of customer turnover (Churn) through descriptive statistics, Feature Engineering, and Statistical Correlation.

### 🗂️ Dataset & ETL Process
* **Data normalization:** Flattened nested JSON structures into a clean relational format.
* **Feature engineering:** * Created `Daily_Charges` to monitor micro-billing patterns.
  * Developed `Total_Services` to quantify the customer's ecosystem depth.
* **Data integrity:** Resolved `FutureWarning` issues and handled data type conversions (strings to Floats/Integers) for accurate mathematical processing.

### 💡 Key EDA Insights
1. **The "first year" critical window:** 50% of customers who churn leave within the first 10 months. Strong negative correlation (-0.35) between `tenure` and Churn.
2. **High-ticket risk profile:** Churners have a significantly higher average monthly bill ($74.44) compared to retained customers ($61.27).
3. **The lock-in effect:** Customers with 5 or more services have near-zero churn rates.
4. **Technical & payment friction:** Fiber Optic users and Electronic Check payments show the highest volume of cancellations.

---

## 🤖 Part 2: Predicting Customer Churn (Machine Learning)

The second phase moves from descriptive to predictive analytics. It tackles real-world data science challenges such as multicollinearity, class imbalance, and data leakage prevention to deliver a highly interpretable model.



### 🎯 ML Objectives
* **Data Preprocessing:** Prepare raw data using One-Hot Encoding and Standard Scaling.
* **Feature Selection:** Identify and eliminate redundant variables to improve model efficiency.
* **Class Balancing:** Address the churn imbalance using synthetic data generation (SMOTE).
* **Predictive Modeling:** Train and evaluate multiple classifiers (Logistic Regression, Random Forest, XGBoost).
* **Business-Centric Evaluation:** Prioritize metrics that matter to the business (Recall) to minimize costly False Negatives.

### 🏆 Model Evaluation & Results

* **The Baseline Champion (Logistic Regression):** The simpler Logistic Regression outperformed complex ensemble models, achieving an impressive **78% Recall** for the Churn class. It successfully identified 78% of the customers who were actually going to leave, making it the most profitable model for the business.
* **The Overfitting Trap (Random Forest & XGBoost):** While powerful, the tree-based models struggled with the synthetic SMOTE data, leading to overfitting. They memorized the training patterns but dropped to a ~55% Recall when facing the unseen testing data.

### 🧠 Strategic Recommendations (Based on ML Coefficients)
By opening the "black box" of the Logistic Regression, we uncovered the true weight of customer decisions:

1. **Investigate the Fiber Optic Infrastructure:** Fiber Optic is the biggest flight risk. Launch an immediate task force with the Engineering and Product teams to assess the quality, stability, and pricing of this service.
2. **Proactive Upselling Campaigns:** Target "Month-to-Month" contract users in their first year with aggressive discounts to upgrade them to 1-year or 2-year fidelity plans, as `Tenure` and `Contract_Two year` are the strongest retention drivers.
3. **Frictionless Payments:** Offer small data bonuses or discounts for customers who switch their payment method from Electronic Checks to automatic Credit Card billing.

---

## 🛠️ Technologies Used

* **Python 3.x**
* **Pandas & NumPy:** Data cleaning, manipulation, and algebra.
* **Scikit-Learn:** Machine Learning algorithms, preprocessing (`StandardScaler`), and evaluation metrics (`classification_report`, `confusion_matrix`).
* **Imbalanced-Learn (SMOTE):** Advanced handling of imbalanced datasets.
* **XGBoost:** Gradient boosting framework.
* **Seaborn & Matplotlib:** Advanced data visualization, heatmaps, and feature importance plotting.
* **Google Colab / Jupyter:** Development environment.

♡‧₊˚✧
*Developed by Débora*
