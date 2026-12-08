# Decathlon Sales & Customer Analytics

An end-to-end **retail sales and customer analytics project** built
entirely in **Microsoft Excel**. This project analyzes 30,000 Decathlon
order transactions to uncover insights into sales performance, product
and sport categories, customer behaviour, retention, discounts, returns,
and profitability.

The analysis is presented through an interactive Excel dashboard
designed to help users explore business performance and identify
opportunities for improvement.

## 📊 Project Overview

The objective of this project is to transform raw transactional data
into meaningful business insights that support:

-   Sales and profitability analysis
-   Product and sport category performance
-   Customer behaviour and retention analysis
-   Seasonal sales planning
-   Membership and customer-segment evaluation
-   Discount, return, and operational performance analysis

The dataset covers transactions from **1 January 2024 to 31 December
2026**, across 10 sports categories, 5 stores, 12 cities, and 3 sales
channels.

## 📁 Dataset Summary

  Dataset Attribute                                         Details
  --------------------------------- -------------------------------
  Raw records                                                30,018
  Cleaned records / unique orders                            30,000
  Columns                                                        39
  Unique customers                                            8,998
  Time period                         January 2024 -- December 2026
  Sports / product categories                                    10
  Stores                                                          5
  Cities                                                         12
  States                                                         11
  Sales channels                         Store, Website, Mobile App

The dataset was downloaded from **Kaggle**. All monetary values in the
analysis are in Indian Rupees (₹).

## 🛠️ Tools & Technologies

-   **Microsoft Excel** -- Data analysis, data modelling and dashboard
    development
-   **Power Query Editor** -- Data cleaning, transformation and feature
    engineering
-   **Excel Data Model** -- Relationships between the cleaned
    transaction table and calendar table
-   **DAX Measures** -- KPI calculations, previous-year sales,
    year-over-year growth and customer retention
-   **Pivot Tables** -- Business analysis and metric summaries
-   **Pivot Charts** -- Interactive data visualizations
-   **Slicers** -- Dynamic filtering by year, gender and membership type
-   **IMAGE() & XLOOKUP** -- Dynamic sport images in the Top 5 Sports
    panel
-   **Canva & AI assistance** -- Visual reference and limited assistance
    with the home-screen banner and dashboard background

## 🔄 Project Workflow

**Raw Dataset → Power Query Data Cleaning → Feature Engineering → Excel
Data Model → DAX Measures → Pivot Tables → Pivot Charts → Interactive
Dashboard → Business Insights & Recommendations**

### 1. Data Preparation & Cleaning

The raw dataset was prepared using the **Power Query Editor**. Key
activities included:

-   Identifying and removing duplicate orders
-   Handling missing values across customer and location fields
-   Correcting data types for dates, times, quantities and financial
    columns
-   Creating derived columns such as `Age_Group`, `Quarter`, `Month` and
    `Year`
-   Generating a calendar table from the order-date column
-   Loading the cleaned data into the Excel worksheet and Data Model
-   Validating sales, final amount and profit calculations

**Data quality outcome:**

-   Reduced the raw dataset from 30,018 rows to 30,000 unique orders.
-   Removed 18 duplicate order records.
-   Completed all 15 blank cells found in the raw data.
-   Achieved zero missing values in the cleaned dataset.

### 2. Data Modelling & DAX Measures

A Calendar table was generated and connected to the cleaned transaction
table through the Excel Data Model.

DAX measures were created to calculate and analyze key business metrics,
including:

-   Total Sales
-   Total Orders
-   Total Customers
-   Average Order Value (AOV)
-   Total Profit
-   Previous Year Sales
-   Year-over-Year (YoY) Growth
-   Retained Customers
-   Customer Retention Rate

**Key metric definitions:**

-   **Total Sales:** Sum of `Final_Amount` (sales after discount)
-   **AOV:** Total Sales ÷ Total Orders
-   **Profit:** `Final_Amount` − `Cost_Price`
-   **Retention Rate:** Customers with two or more orders ÷ Total
    Customers

### 3. Business Analysis Using Pivot Tables

A collection of Pivot Tables was developed to explore business
performance across different dimensions.

The analysis covers:

-   Overall sales, orders, customers, AOV and profitability
-   Year-over-year sales and order trends
-   Monthly and quarterly sales performance
-   Sales by sport and product category
-   Top-performing sports
-   Sales by gender and age group
-   Customer retention and lifetime spending
-   Membership types and customer segments
-   Sales by channel, store, city and state
-   Discount and promotional campaign performance
-   Product returns and customer ratings
-   Delivery and fulfilment performance

### 4. Interactive Excel Dashboard

An interactive dashboard was designed from scratch in Excel to bring the
major business metrics and visualizations together on a single page.

**Dashboard components:**

-   **4 KPI Cards:** Total Sales, Total Orders, Total Customers and
    Average Order Value
-   **8 Pivot Charts:** 6 area charts and 2 doughnut charts
-   **3 Interactive Slicers:** Year, Gender and Membership Type
-   **Top 5 Sports Panel:** Dynamic sport images, sales and order counts
-   **Dynamic KPI Indicators:** Year-over-year indicators and trend
    sparklines
-   **Customer Retention Metric:** Retention rate displayed as a
    headline KPI
-   **Navigation Interface:** 6 clickable buttons to navigate between
    workbook sheets

The dashboard responds to the Year, Gender and Membership Type slicers,
allowing users to explore the data through different filters.

## 💡 Key Business Insights

The analysis revealed several important findings:

-   **Overall Performance:** Generated ₹36.7 Cr in total sales from
    30,000 orders, with 8,998 customers.
-   **Profitability:** Total profit reached ₹11.27 Cr, representing a
    30.7% profit margin.
-   **Year-over-Year Growth:** Sales increased by 1.1% in 2025 but
    declined by 18.9% in 2026.
-   **Top-Performing Sport:** Cycling generated ₹8.06 Cr, contributing
    22% of total sales.
-   **Seasonality:** May recorded the highest monthly sales at ₹3.54 Cr,
    while September was the lowest at ₹2.74 Cr.
-   **Customer Retention:** The overall retention rate was 64.58%, with
    5,811 customers placing two or more orders.
-   **Customer Contribution:** The top 10% of customers contributed
    approximately 31% of total sales.
-   **Sales Channels:** Website, Store and Mobile App contributed almost
    equally to total sales.
-   **Discount Strategy:** Around 90% of orders received discounts, with
    total discounts amounting to ₹5.35 Cr.
-   **Product Returns:** The return rate was 8.05%, representing 2,416
    orders.
-   **Customer Satisfaction:** The average customer rating was 3.0 out
    of 5.

## 📈 Business Recommendations

Based on the findings, the project proposes the following actions:

-   **Protect and diversify Cycling sales** through targeted campaigns
    while developing categories such as Outdoor, Running and Gym.
-   **Investigate the 2026 sales decline** and introduce win-back
    campaigns for inactive customers.
-   **Plan around seasonal demand** by strengthening inventory and
    marketing ahead of the January--June peak.
-   **Improve customer retention** through loyalty initiatives and
    rewards for repeat buyers.
-   **Rework Premium and Elite membership benefits** to encourage higher
    customer spending.
-   **Reduce avoidable returns** by improving product quality checks,
    order accuracy and delivery operations.
-   **Optimize discount strategies** by moving from broad discounts to
    more targeted promotions.
-   **Improve underperforming store results**, particularly at
    Bengaluru.
-   **Use cross-selling opportunities** to promote lower-ticket
    categories alongside higher-value purchases.

## 📂 Excel Workbook Structure

The workbook is organized into seven sheets:

  Sheet                      Purpose
  -------------------------- ----------------------------------------------------
  Decathlon Sales Analysis   Home page with project navigation
  RAW Data                   Original dataset
  Cleaned Data               Cleaned and transformed transaction data
  Pivot Tables               Source Pivot Tables and business analysis
  IMAGES                     Sport images used in the dashboard
  Dashboard                  Interactive sales and customer analytics dashboard
  Insights                   Key findings and business recommendations

The home page includes six clickable navigation buttons for quick access
to the workbook's main sections.

## 🎯 Skills Demonstrated

This project demonstrates practical experience in:

`Microsoft Excel` • `Power Query` • `Data Cleaning` •
`Data Transformation` • `Feature Engineering` • `Data Modelling` • `DAX`
• `Pivot Tables` • `Pivot Charts` • `Interactive Dashboards` •
`Data Visualization` • `KPI Analysis` • `Sales Analytics` •
`Customer Analytics` • `Business Intelligence`

## ⚠️ Data Notes & Limitations

-   Some customer attributes are inconsistent across multiple orders
    associated with the same `Customer_ID`. Customer-level findings,
    including retention, membership value and customer segments, should
    therefore be treated as indicative.
-   The `Customer_Segment` labels do not consistently reflect observed
    purchasing behaviour; New, Returning and Loyal customers each
    average approximately 3.3 orders per customer.
-   A small number of customer IDs use a different format from the
    standard ID pattern in the dataset. The reason for this difference
    is unknown.

These limitations should be considered when interpreting customer-level
conclusions.

## 🚀 Project Outcome

This project demonstrates an end-to-end **Excel-based analytics
workflow**, transforming 30,000 raw order records into actionable
business insights.

By combining Power Query, data modelling, DAX measures, Pivot Tables,
Pivot Charts and interactive slicers, the project delivers a dynamic
dashboard that helps explore sales trends, product performance, customer
retention and operational opportunities.

The project also demonstrates how Excel can be used beyond basic
spreadsheet calculations to develop a structured business intelligence
solution.

------------------------------------------------------------------------

**Project:** Decathlon Sales & Customer Analytics\
**Prepared by:** Suraj Ruthran N\
**Tools:** Microsoft Excel, Power Query, DAX, Canva and AI assistance
