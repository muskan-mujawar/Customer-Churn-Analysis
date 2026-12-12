# 🏦 Bank Customer Churn Analysis | Python & Power BI

## 📌 Project Overview

Customer churn is a major challenge for banking institutions because losing existing customers can impact revenue, customer retention, and long-term business growth.

This project focuses on analyzing bank customer data to understand why customers leave, identify patterns associated with churn, and explore how customer demographics and banking behaviour influence customer retention.

Using **Python (Pandas)** for data cleaning and exploratory data analysis and **Power BI** for interactive dashboard development, this project transforms raw customer data into meaningful business insights.

The analysis covers customer demographics, geographical differences, account activity, product usage, and churn behaviour.

## 🎯 Project Objectives

- Identify characteristics that distinguish churned customers from retained customers.
- Understand the overall demographics of bank customers.
- Compare customer behaviour across France, Germany, and Spain.
- Analyze how account activity and product usage relate to customer churn.
- Segment customers based on age and account balance.
- Present key findings through an interactive Power BI dashboard.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data cleaning, manipulation and aggregation |
| Jupyter Notebook | Exploratory data analysis |
| Microsoft Excel | Source dataset |
| Power BI | Interactive dashboard and data visualization |

## 📂 Project Workflow

### 1. Data Collection
- Imported customer information and account information from two Excel worksheets.
- Examined the structure, columns, and data types of both datasets.
- Combined the datasets using `CustomerId` as the common key.

### 2. Data Cleaning and Preprocessing
- Identified and removed duplicate records.
- Handled missing values.
- Converted currency-based columns into numerical formats.
- Standardized categorical values in the Geography column.
- Converted Yes/No categorical values into numerical representations.
- Corrected data types to prepare the dataset for analysis.

### 3. Exploratory Data Analysis (EDA)

Performed analysis to investigate:

- Overall customer churn distribution.
- Customer demographics based on age, gender, and geography.
- Country-wise customer distribution and account behaviour.
- Churn rates across different geographical locations.
- Relationship between credit card ownership and churn.
- Impact of customer activity on retention.
- Relationship between the number of banking products and churn.
- Churn patterns across customer age groups and account tenure.

### 4. Customer Segmentation

Created additional customer segments to understand differences in customer behaviour.

**Age Segmentation**
- Young
- Adult
- Middle-aged
- Senior


### 5. Power BI Dashboard

Developed an interactive Power BI dashboard to present customer information, churn patterns, and important business metrics in a visual format.

The dashboard complements the Python analysis by making customer trends and churn patterns easier to explore and interpret.

## 📊 Key Findings and Business Insights

The exploratory analysis revealed several interesting patterns:

- **Overall Churn:** Approximately 20.40% of customers in the cleaned dataset had exited the bank.
- **Geographical Differences:** Germany recorded the highest churn rate at approximately 32.53%, compared with France (16.17%) and Spain (16.67%).
- **Gender-Based Churn:** Female customers showed a higher churn rate (25.10%) than male customers (16.48%).
- **Customer Activity:** Inactive customers had a churn rate of approximately 26.91%, compared with 14.27% for active customers.
- **Product Usage:** Customers with three banking products showed significantly higher churn than customers with one or two products.
- **Age-Based Churn:** Older customer segments showed higher churn rates than younger segments.

### Business Recommendations

Based on these observations:

- Investigate the reasons behind higher customer churn in Germany.
- Develop targeted retention strategies for inactive customers.
- Understand the needs and expectations of customer segments with higher churn.
- Review product suitability and customer satisfaction for customers using multiple banking products.
- Introduce customer engagement initiatives to improve retention.

## 📈 Power BI Dashboard

The project also includes an interactive Power BI dashboard for visualizing customer demographics, account information, and churn-related metrics.

**Dashboard Preview:**

Add your Power BI dashboard screenshots here.

Example:

`![Customer Churn Dashboard](images/customer-churn-dashboard.png)`

`![Churn Analysis Dashboard](images/churn-analysis-dashboard.png)`

## 💡 What I Learned

Through this project, I strengthened my understanding of:

- Real-world data cleaning and preprocessing.
- Combining multiple datasets using common identifiers.
- Exploratory data analysis and statistical summaries.
- Grouping and aggregating data to identify business trends.
- Customer segmentation and churn analysis.
- Translating analytical findings into actionable business recommendations.
- Communicating data insights through Power BI dashboards.

## 🔮 Future Improvements

- Build and evaluate machine learning classification models to predict customer churn.
- Perform feature engineering to identify important churn indicators.
- Compare model performance using appropriate evaluation metrics.
- Develop more targeted customer retention strategies using predictive insights.

---

**Project Focus:** Data Analytics | Customer Behaviour Analysis | Exploratory Data Analysis | Customer Segmentation | Business Intelligence


