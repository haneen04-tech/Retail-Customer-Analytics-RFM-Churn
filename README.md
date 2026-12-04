# Retail-Customer-Analytics-RFM-Churn 
End-to-end retail customer analytics project for RFM segmentation, churn analysis, revenue analysis and generate actionable customer retention insights.

"IKEA-inspired theme for presentation only. Data: UCI Online Retail II. Not affiliated with IKEA."

**Techstack**
- SQL Server (SSMS): Data extraction, cleaning, transformation and duplicate removal.
- Python(Pandas): Data manipulation, customer analysis and RFM segmentation( Data filtering, aggregation, customer scoring and dataset merging.)
- Jupyter Notebook: Python code execution and exploratory analysis.
- Power BI: Interactive dashboard development and data visualization.
- DAX: Creation of measures and business KPIs.
- Canva: Custom dashboard backgrounds and user interface design.

**Data source**
- Dataset: Online Retail II Dataset.
- Source: UCI Machine Learning Repository.
- Industry: E-commerce and Retail.
- Region: UK-based online retailer serving international customers.
- Time Period: December 2009 – December 2011.
- Original Dataset Size: 1,067,371 transaction records.
- Key Attributes: Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer_ID and Country.

## ⭐ Features / Highlights

### 1. Business Problem

- The business lacks a structured understanding of customer purchasing behaviour.
- Identifying high-value and loyal customers is difficult without customer segmentation.
- Customer inactivity and potential churn are not effectively monitored.
- Marketing and retention strategies are not targeted towards specific customer groups.
- The business lacks a centralized dashboard to track customer performance and revenue trends across different markets.

### 2. Goal of the Dashboard

- Identify valuable customers using RFM (Recency, Frequency and Monetary) analysis.
- Segment customers based on their purchasing behaviour.
- Identify potentially churned customers using a 90-day inactivity threshold.
- Monitor key business metrics such as total revenue, total customers, churn percentage and average customer value.
- Analyze customer behaviour and revenue trends across different time periods and countries.
- Support data-driven decision-making for customer retention and targeted marketing strategies.

### 3. Walkthrough of Key Visuals

#### A. Home Page

- Provides an introduction to the customer analytics dashboard.
- Enables easy navigation between Business Overview and RFM Analysis pages.
- Includes a glossary explaining key business metrics and RFM terminology.

#### B. Business Overview

- **KPI Cards:** Display Total Customers, Total Revenue, Churned Percentage and Average Customer Value.
- **Revenue and Customer Analysis:** Compare revenue contribution and customer distribution across different segments.
- **Revenue Retention by Segment:** Analyze revenue contribution based on customer segments and churn status.
- **Time-Based Analysis:** Track revenue and customer trends across months, quarters and years.
- **Interactive Bookmarks:** Switch between Revenue and Customer views dynamically.

#### C. RFM Analysis

- **Customer Segmentation:** Classify customers into Champions, Loyal, At Risk, New, Needs Attention and Lost.
- **Segment Performance Summary:** Compare customer count, revenue and average RFM scores across customer segments.
- **Country Performance Summary:** Analyze customer performance and revenue contribution across geographic markets.
- **Average Customer Value:** Compare average customer revenue across segments and countries.
- **Churn Analysis:** Examine customer inactivity patterns across different time periods.
- **Conditional Formatting:** Highlight higher and lower RFM scores using colour gradients.
- **Interactive Bookmarks:** Switch between Segment and Country analysis.

#### D. Interactive Dashboard Features

- Dynamic slicers for Month, Quarter, Year, Country, Segment and Churn Status.
- Bookmark navigators for switching between analytical views.
- Page navigation buttons for seamless movement between report pages.
- Clear-all-slicers functionality for resetting filters.
- Custom IKEA-inspired dashboard design created using Canva.

### 4. Business Impact and Insights

- **Customer Value Identification:** Helps identify high-value customers who contribute significantly to business revenue.
- **Customer Retention:** Identifies inactive and at-risk customers for targeted retention campaigns.
- **Targeted Marketing:** Enables businesses to develop personalized marketing strategies for different customer segments.
- **Revenue Analysis:** Helps identify revenue-generating customer segments and geographic markets.
- **Customer Behaviour Analysis:** Provides insights into customer purchasing frequency, spending patterns and inactivity.
- **Resource Optimization:** Supports better allocation of marketing budgets towards valuable customer groups.
- **Data-Driven Decision-Making:** Provides a centralized, interactive dashboard to support business planning and decision-making.

### 5. Customer Segment Recommendations

| Customer Segment | Recommended Business Action |
|---|---|
| Champions | Offer exclusive rewards and premium benefits. |
| Loyal | Introduce loyalty programs and encourage repeat purchases. |
| At Risk | Send personalized discounts and reactivation offers. |
| New | Provide welcome offers and encourage future purchases. |
| Needs Attention | Send product recommendations and promotional reminders. |
| Lost | Conduct targeted win-back campaigns. |

##  Project Workflow

Raw Dataset → SQL Data Cleaning → Python RFM Analysis → Customer Scoring → Customer Segmentation → Churn Identification → Power BI Dashboard → Business Insights

Churn identification is based on a predefined 90-day inactivity threshold rather than a predictive machine learning model.

Screenshot/Demo:
Glossary Page: https://github.com/haneen04-tech/Retail-Customer-Analytics-RFM-Churn/blob/main/IkeaGlossaryPage.png

Business Overview Page: https://github.com/haneen04-tech/Retail-Customer-Analytics-RFM-Churn/blob/main/IkeaOverviewPge.png

RFM Page: https://github.com/haneen04-tech/Retail-Customer-Analytics-RFM-Churn/blob/main/IkeaRFMPage.png

<img width="1096" height="673" alt="IkeaGlossaryPage" src="https://github.com/user-attachments/assets/07015df9-2d54-4dae-a22c-ca7b7a108263" />
<img width="1095" height="675" alt="IkeaOverviewPge" src="https://github.com/user-attachments/assets/d6e15123-6bf2-4694-848b-eb04db7d0e0c" />
<img width="1092" height="675" alt="IkeaRFMPage" src="https://github.com/user-attachments/assets/71850f84-c17c-453f-bd65-44423277258e" />


