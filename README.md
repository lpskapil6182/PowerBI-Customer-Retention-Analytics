# 📊 Customer Segmentation & Retention Analytics

## 🎯 Project Objective
To analyze customer behavior, segment the customer base by profitability, and identify churn risks to provide actionable, data-driven strategies for the marketing and CRM teams.

## 📸 Dashboard Preview
![Dashboard Preview](dashboard_preview.png)

## 🛠 Tools & Technologies Used
* **Power BI:** Data visualization, interactive dashboard design, and modeling.
* **Power Query:** Data cleaning, formatting, and transformation.
* **DAX:** Created dynamic measures for Churn Rate, Retention Rate, and AOV.
* **Excel:** Mock dataset generation and structuring.

## 🧮 Key DAX Measures Created
```dax
Retention Rate = DIVIDE([Retained Customers], [Total Customers], 0)
Churn Rate = DIVIDE([Churned Customers], [Total Customers], 0)
Average Order Value = AVERAGE(CustomerData[Average Order Value])
