# Olist E-Commerce Customer Retention Analysis

## Project Overview

Customer retention is one of the most important drivers of long-term business growth in e-commerce. While acquiring new customers is expensive, retaining existing customers increases customer lifetime value and improves profitability.

In this project, I analyzed the Brazilian Olist E-Commerce dataset to investigate why customer retention is low and identify opportunities to improve customer satisfaction, repeat purchases, and overall business performance.

The analysis was performed using SQL for data extraction and KPI calculation, and Python (Pandas & Matplotlib) for visualization and business reporting.

---

# Business Problem

Olist has successfully acquired thousands of customers but appears to struggle with customer retention.

This project aims to answer:

- How many customers return to make another purchase?
- Does delivery performance influence customer satisfaction?
- Which product categories generate the highest revenue?
- Which categories encourage repeat purchases?
- Which sellers contribute most to delivery delays?
- What actions should Olist prioritize to improve customer retention?

---

# Dataset

**Dataset:** Olist Brazilian E-Commerce Public Dataset

Contains information about:

- Customers
- Orders
- Products
- Sellers
- Reviews
- Payments
- Order Items
- Geolocation

Total Orders Analyzed: **~99,000**

Only **Delivered Orders** were considered for retention-related analysis.

---

# Tools & Technologies

- SQL (MySQL)
- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- Git & GitHub

---

# Key Performance Indicators

| KPI | Value |
|------|------:|
| Total Delivered Orders | 96,478 |
| Repeat Purchase Rate | 3% |
| Average Orders per Customer | 1.03 |
| Avg Review (On-Time Delivery) | 4.29 |
| Avg Review (Late Delivery) | 2.55 |
| Sellers with >20% Late Delivery Rate | 21 |

---

# Analysis Workflow

1. Data Cleaning
2. KPI Calculation
3. Customer Retention Analysis
4. Customer Satisfaction Analysis
5. Product Category Analysis
6. Seller Performance Analysis
7. Business Recommendations

---

# Visualizations & Insights

---

## 1. Average Review Score by Delivery Status

![Average Review Score by Delivery Status](image.png)

### Business Question

Does late delivery affect customer satisfaction?

### Insight

Customers receiving their orders on time gave an average review score of **4.29**, while customers experiencing late deliveries gave only **2.55**.

This indicates that delivery performance has a significant impact on customer satisfaction and is likely to influence future purchasing behavior.

---

## 2. Repeat Purchase Rate by State

![Repeat Purchase Rate by State](image-1.png)

### Business Question

Do some states retain customers better than others?

### Insight

Although some states perform slightly better than others, repeat purchase rates remain consistently low across most regions.

This suggests that customer retention is a platform-wide challenge rather than a location-specific issue.

---

## 3. Top Product Categories by Revenue

![Top Product Categories by Revenue](image-2.png)

### Business Question

Which categories contribute the most revenue?

### Insight

Revenue is concentrated within a relatively small number of product categories.

Improving customer retention in these categories can generate a disproportionately large business impact.

---

## 4. Top 10 Product Categories by Repeat Purchase Rate

![Top 10 Product Categories by Repeat Purchase Rate](image-3.png)

### Business Question

Which categories encourage customers to return?

### Insight

Repeat purchase rates vary significantly across product categories.

Categories with higher repeat purchase rates demonstrate stronger customer loyalty and can serve as models for retention strategies in lower-performing categories.

---

## 5. Business Priority Matrix

![Business Priority Matrix](image-4.png)
![Product Categories by Business Priority](image-5.png)

### Business Question

Which categories should Olist prioritize?

### Priority Categories

- Maintain Leadership
- Improve Retention
- Growth Opportunity
- Lower Priority

The matrix combines revenue contribution and repeat purchase performance to identify where business efforts are likely to produce the highest return.

---

# Key Findings

## Customer Retention

Only **3%** of customers placed more than one delivered order.

Customer acquisition significantly exceeds customer retention, indicating substantial opportunities to increase customer lifetime value.

---

## Delivery Performance

Late deliveries reduce average review scores from **4.29** to **2.55**.

Improving delivery reliability should be a high operational priority.

---

## Product Categories

Customer loyalty differs considerably between product categories.

Some categories consistently encourage repeat purchases, while others experience very low retention.

---

## Seller Performance

Twenty-one sellers have late delivery rates above **20%**.

Although they represent a relatively small proportion of total sellers, they have a disproportionate impact on customer experience.

---

# Business Recommendations

## 1. Improve Customer Retention

- Introduce loyalty and rewards programs.
- Offer incentives for second purchases.
- Personalize product recommendations.
- Launch remarketing campaigns.

---

## 2. Improve Delivery Performance

- Monitor seller delivery performance.
- Strengthen logistics operations.
- Provide proactive delay notifications.
- Partner with reliable logistics providers.

---

## 3. Invest in High-Retention Categories

- Expand product assortment.
- Increase marketing investment.
- Cross-sell complementary products.

---

## 4. Improve High-Revenue Categories

Focus retention initiatives on categories that generate significant revenue but have relatively lower repeat purchase rates.

---

## 5. Monitor Seller Performance

Implement seller scorecards based on:

- Late Delivery Rate
- Customer Reviews
- Order Volume

---

# Project Structure

```
Olist-Customer-Retention-Analysis/
│
├── README.md
├── Olist_Analysis.ipynb
├── queries.sql
├── data/
└── images/
```

---

# Future Improvements

Future analysis could include:

- Customer Lifetime Value (CLV)
- RFM Segmentation
- Cohort Analysis
- Marketing Campaign Analysis
- Competitor Pricing
- Customer Demographics

---

# Conclusion

This analysis identified **customer retention** as Olist's primary business challenge.

The findings show that:

- Customer retention is critically low.
- Delivery performance strongly influences customer satisfaction.
- Customer loyalty differs across product categories.
- A small number of sellers contribute disproportionately to delivery delays.

By improving customer retention strategies, strengthening delivery operations, and investing in high-performing product categories, Olist can improve customer lifetime value and build sustainable long-term growth.

---

## Dataset

This analysis is based on the **Olist Brazilian E-Commerce Public Dataset**.

**Source:** [Kaggle - Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)