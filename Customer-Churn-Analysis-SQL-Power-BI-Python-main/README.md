# Telco Customer Churn Analysis 
By Ravi Sai Teja

## Project Overview

This project analyzes the **Telco Customer Churn** dataset from Kaggle to identify the key factors influencing customer churn and develop a predictive machine learning model for customer retention. The project combines SQL for data preprocessing, Power BI for interactive dashboarding, and Python for machine learning to deliver actionable business insights.

---

## Tools & Technologies

- **SQL Server** – Data cleaning and preprocessing
- **Power BI** – Interactive dashboards and business visualizations
- **Python (Jupyter Notebook)** – Machine learning model development and evaluation
- **Libraries** – Pandas, Matplotlib, Seaborn, Scikit-learn

---

## Dataset

The project uses the **Telco Customer Churn** dataset available on Kaggle.

Dataset Link:

https://www.kaggle.com/datasets/blastchar/telco-customer-churn

The dataset contains customer information, including:

- Customer demographics
- Account details
- Internet services
- Contract information
- Payment methods
- Monthly and total charges
- Customer churn status

---

## Project Workflow

### 1. Data Cleaning (SQL Server)

The dataset was cleaned and preprocessed using SQL Server. The preprocessing steps included:

- Handling missing values
- Converting the `TotalCharges` column from string to numeric (FLOAT)
- Mapping the `Churn` column to binary values:
  - Yes → 1
  - No → 0

The cleaned dataset was then exported for further analysis.

---

### 2. Data Visualization (Power BI)

The processed dataset was imported into Power BI to create an interactive dashboard for analyzing customer churn. The dashboard includes visualizations for:

- Churn distribution
- Customer tenure
- Contract types
- Internet service types
- Customer Lifetime Value (LTV)
- Customer segmentation

These visualizations helped identify key churn patterns and customer behavior.

---

### 3. Machine Learning (Python)

The cleaned dataset was imported into Jupyter Notebook to build a customer churn prediction model using the **Random Forest Classifier**.

Model configuration:

- Train-Test Split: **80:20**
- Algorithm: **Random Forest Classifier**
- Number of Estimators: **100**
- Random State: **42**

The model was evaluated using:

- Precision
- Recall
- F1-Score
- Accuracy

---

## Model Evaluation

| Metric | Class 0 (Retained) | Class 1 (Churned) |
|---------|-------------------:|------------------:|
| Precision | 83% | 67% |
| Recall | 92% | 46% |
| F1-Score | 87% | 55% |

**Overall Accuracy:** **80%**

---

## Key Insights

1. Customers who churn stay for an average of **18 months**, while retained customers remain for approximately **38 months**, indicating that longer-tenured customers are less likely to churn.

2. **Fiber Optic** users exhibit the highest churn rate (~42%), followed by **DSL** users (~20%), while customers without internet service have the lowest churn rate (~6%).

3. Customers on **month-to-month contracts** experience the highest churn (~45%), whereas customers with **one-year (~12%)** and **two-year (~2%)** contracts are significantly more likely to remain, highlighting the importance of long-term contract commitments.

4. Retained customers generate substantially higher **Customer Lifetime Value (LTV)** than churned customers, indicating that customer retention has a direct impact on long-term revenue.

5. **Internet Service** and **Contract Type** have the strongest influence on Customer Lifetime Value, while **Gender** has minimal impact.

---

## Business Insights & Recommendations

### 1. Encourage Long-Term Contracts

**Insight:** Customers on month-to-month plans have the highest churn (~45%), while two-year contracts have the lowest (~2%).

**Recommendation:** Offer loyalty programs, discounts, or exclusive benefits to encourage customers to switch to long-term contracts.

---

### 2. Improve the Experience for Fiber Optic Customers

**Insight:** Fiber Optic users experience the highest churn rate (~42%).

**Recommendation:** Investigate service quality, pricing, and customer satisfaction to improve retention among Fiber Optic customers.

---

### 3. Strengthen Early Customer Engagement

**Insight:** Most customers who churn leave within the first **18 months**.

**Recommendation:** Implement onboarding programs, personalized communication, and retention offers during the early stages of the customer lifecycle.

---

### 4. Increase Customer Lifetime Value Through Segmentation

**Insight:** Contract Type and Internet Service significantly influence Customer Lifetime Value, while demographic factors such as Gender have minimal impact.

**Recommendation:** Use customer segmentation and targeted upselling strategies to increase the value of low-LTV customers.

---

### 5. Provide Proactive Technical Support

**Insight:** Customers receiving better service support tend to remain subscribed for longer periods.

**Recommendation:** Offer proactive technical assistance and identify high-risk customers for early intervention.

---

### 6. Leverage Machine Learning for Churn Prediction

**Insight:** The Random Forest model achieved an overall prediction accuracy of **80%**.

**Recommendation:** Deploy the model to identify customers at high risk of churn and initiate proactive retention campaigns before they leave.
