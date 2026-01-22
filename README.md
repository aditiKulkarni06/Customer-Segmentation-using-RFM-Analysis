# Customer Segmentation using RFM Analysis

## Overview

This project focuses on analyzing e-commerce transactional data to segment customers based on their purchasing behavior using the **RFM (Recency, Frequency, Monetary)** framework.  
The goal is to identify high-value customers, loyal buyers, at-risk customers, and churned users to support data-driven marketing and business decisions.

---

## Objectives

* Clean and preprocess e-commerce transaction data
* Compute Recency, Frequency, and Monetary (RFM) metrics
* Assign RFM scores using quartile-based ranking
* Perform RFM-based customer segmentation
* Apply K-Means clustering for refined segmentation
* Analyze and profile customer segments
* Provide actionable marketing recommendations

---

## Dataset

* **Primary Dataset:** Online Retail Transaction Dataset  

  * Includes invoice numbers, customer IDs, purchase dates, product details, quantities, prices, and countries  
  * Cancelled orders and invalid records were removed during preprocessing

* **Derived Feature:**  
  * `TotalPrice = Quantity × UnitPrice`

The dataset spans multiple years, allowing long-term customer behavior analysis.

---

## Key Insights

* A small percentage of customers contributes a large share of total revenue
* Loyal and best customers show high purchase frequency and recent activity
* At-risk and lost customers present opportunities for re-engagement
* Customer purchasing behavior varies significantly across segments

---

## Marketing Recommendations

* **Best Customers:** VIP programs, loyalty rewards, exclusive offers
* **Loyal Customers:** Cross-selling and personalized recommendations
* **Potential Loyalists:** Onboarding campaigns and time-limited promotions
* **At-Risk Customers:** Win-back discounts and feedback surveys
* **Lost Customers:** Automated reactivation campaigns

---

## Tools & Technologies

* Python
* Jupyter Notebook
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* K-Means Clustering

---

## Conclusion

This project demonstrates how **RFM analysis combined with clustering techniques** can effectively segment customers and generate actionable business insights.  
The results support targeted marketing strategies, improved customer retention, and data-driven decision-making.

---

