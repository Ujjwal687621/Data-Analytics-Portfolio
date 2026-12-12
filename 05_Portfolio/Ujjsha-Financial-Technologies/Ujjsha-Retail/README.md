# Ujjsha Retail — Sales Performance & Revenue Driver Analysis

An end-to-end retail analytics and business intelligence project focused on revenue performance, product concentration, sales trends, and revenue driver investigation.

| Project Information | Details |
|---|---|
| Industry | Retail |
| Project Type | Independent Data Analytics & Business Intelligence Project |
| Tools | SQL, PostgreSQL, Excel, Power BI, Power Query, DAX, Git/GitHub |
| Analysis Period | May – August 2026 |
| Dataset | Simulated Retail Sales Data |
| Status | Completed |

---

## Executive Summary

This project analyzes retail sales performance to identify revenue trends, evaluate product and category contributions, investigate declining revenue, and provide evidence-based recommendations for management.

The analysis covers 200 sales transactions across 25 products and five product categories, representing approximately $224.87K in simulated retail revenue.

An interactive five-page Power BI report was developed to communicate business performance, identify revenue drivers, and support further management investigation.

### Key Findings at a Glance

| Business Metric | Result |
|---|---:|
| Total Revenue | $224.87K |
| Total Transactions | 200 |
| Total Units Sold | 742 |
| Average Selling Price per Unit | $303.06 |
| Average Items per Transaction | 3.71 |
| Highest Monthly Revenue | $84.75K — June |
| August Month-over-Month Revenue Change | -25.66% |
| Top 5 Product Revenue Contribution | 51.62% |
| Computers & Networking Revenue Contribution | 68.98% |
| Computers & Networking Contribution to Net August Decline | 90.44% |

The analysis identified significant revenue concentration within Computers & Networking and established that this category accounted for the majority of the net August revenue decline.

---

## Business Problem

Ujjsha Retail is a fictional retail business used to simulate a real-world business analytics engagement.

Management wanted to understand overall sales performance, identify revenue concentration risks, and determine which products and categories were contributing to declining revenue.

The analysis focused on the following business questions:

- How is overall revenue performing over time?
- Which categories generate the most revenue?
- Which products contribute most to total revenue?
- How concentrated is revenue across products and categories?
- Which products and categories are driving the August revenue decline?
- What additional information is required to determine the underlying causes?
- What actions should management investigate next?

---

## Dataset Overview

The project uses a simulated retail sales dataset designed to support business performance analysis.

| Dataset Attribute | Description |
|---|---|
| Sales Transactions | 200 |
| Products | 25 |
| Product Categories | 5 |
| Analysis Period | May – August 2026 |
| Data Type | Simulated Retail Sales Data |

The underlying data includes fields such as:

- Sale ID
- Product ID
- Product Name
- Product Category
- Sale Date
- Quantity Sold

The dataset supports analysis of revenue, transaction volume, units sold, product performance, category performance, revenue concentration, and monthly sales trends.

All financial results presented in this project are derived from simulated data and do not represent the performance of an actual retail business.

---

## Tools & Technologies

| Tool | Application |
|---|---|
| SQL / PostgreSQL | Data querying, exploration, aggregation, and business analysis |
| Microsoft Excel | Data preparation, validation, calculations, PivotTables, and initial reporting |
| Power Query | Data preparation and transformation |
| Power BI | Data modeling, interactive reporting, and dashboard development |
| DAX | KPI calculations, time intelligence, ranking, and performance measures |
| Git / GitHub | Version control, technical documentation, and project management |

---

## Analytical Workflow

The project follows an end-to-end business analytics workflow:

**Business Requirements → SQL Analysis → Excel Analysis & Validation → Power BI Modeling → Data Visualization → Business Insights → Management Recommendations**

### 1. Business Requirements

- Defined the business problem and analytical objectives.
- Established key performance indicators.
- Identified relevant business questions and reporting requirements.

### 2. SQL Analysis

- Queried and explored the underlying retail dataset.
- Performed aggregations to support revenue and performance analysis.
- Evaluated product and category performance.
- Supported the development of business-focused analytical questions.

### 3. Excel Analysis & Validation

- Prepared and validated source data.
- Developed calculations and PivotTables.
- Conducted exploratory business analysis.
- Built an initial Excel dashboard.
- Established a foundation for Power BI reporting.

### 4. Power BI Data Modeling

- Established relational table relationships.
- Developed DAX-based performance measures.
- Implemented time-intelligence calculations.
- Created product ranking and revenue contribution measures.
- Developed KPIs to support executive and operational reporting.

### 5. Dashboard Development

- Designed an interactive five-page Power BI report.
- Implemented filtering, drill-down, and drill-through capabilities.
- Developed executive-level and product-level reporting views.
- Presented revenue trends, performance changes, and revenue drivers.

### 6. Business Interpretation

- Identified significant revenue trends and concentration risks.
- Investigated category-level and product-level revenue changes.
- Distinguished observed findings from potential explanations.
- Developed evidence-based recommendations for further investigation.

---

## Power BI Report

The final Power BI report contains five interactive pages designed to support different levels of business analysis.

| Report Page | Analytical Purpose |
|---|---|
| Executive Summary | High-level business performance and key performance indicators |
| Executive Trends | Monthly revenue trends and performance changes |
| Product Performance | Product rankings, category performance, and revenue concentration |
| Revenue Drivers & Business Investigation | Investigation of revenue changes and their primary contributors |
| Product Details | Detailed product-level analysis through drill-through |

### Interactive Reporting Capabilities

- KPI cards
- Interactive filtering
- DAX-based calculations
- Time-intelligence analysis
- Month-over-month performance analysis
- Product ranking
- Revenue contribution analysis
- Drill-down
- Product-level drill-through

### Dashboard Gallery

#### 1. Executive Summary

Provides an executive-level overview of total revenue, transactions, units sold, average selling price, category performance, and cumulative revenue.

![Executive Summary](./PowerBI/Screenshots/01_Executive_Summary.png)

#### 2. Executive Trends

Evaluates monthly revenue performance and month-over-month changes, highlighting the June revenue peak and subsequent decline through August.

![Executive Trends](./PowerBI/Screenshots/02_Executive_Trends.png)

#### 3. Product Performance

Analyzes product rankings, top and bottom-performing products, revenue contribution, and revenue concentration across products and categories.

![Product Performance](./PowerBI/Screenshots/03_Product_Performance.png)

#### 4. Revenue Drivers & Business Investigation

Identifies the primary category-level and product-level contributors to the August revenue decline and translates analytical findings into targeted management recommendations.

![Revenue Drivers and Business Investigation](./PowerBI/Screenshots/04_Revenue_Drivers.png)

The screenshots provide static previews of the completed Power BI report. Interactive filtering, drill-down, and drill-through functionality are available in the downloadable Power BI file.


### Report Downloads

- [Final Power BI Report (.pbix)](./PowerBI/Ujjsha_Retail_Dashboard_Final.pbix)
- [Excel Analysis and Dashboard (.xlsx)](./Excel/Ujjsha_Retail_Project1.xlsx)
- [Excel Dashboard Preview (.pdf)](./Ujjsha_Retail_Project1.pdf)

Power BI Desktop is required to explore the full interactive functionality of the Power BI report.

---

## Key Business Findings

### 1. Overall Sales Performance

The analysis identified:

- **$224.87K** in total revenue.
- **200** sales transactions.
- **742** units sold.
- **$303.06** average selling price per unit.
- **3.71** average items per transaction.

These metrics establish the baseline for evaluating sales performance, product contribution, and revenue trends.

### 2. Monthly Revenue Performance

| Month | Revenue |
|---|---:|
| May | $40.33K |
| June | $84.75K |
| July | $57.24K |
| August | $42.55K |

Revenue increased by 110.16% from May to June, reaching a peak of $84.75K.

Revenue subsequently declined in July and August.

August revenue decreased by approximately **$14.69K (-25.66%)** compared with July.

**Business Implication:** Strong mid-period revenue growth was followed by two consecutive months of declining revenue, highlighting the need to investigate product-level and category-level performance changes.

### 3. Product Revenue Concentration

The five highest-revenue products generated approximately **$116.08K**, representing **51.62% of total revenue**.

| Rank | Product | Revenue |
|---:|---|---:|
| 1 | Mesh Wi-Fi System | $34,456.73 |
| 2 | Ethernet Adapter | $24,833.94 |
| 3 | Wi-Fi Extender | $20,782.00 |
| 4 | Desktop Computer | $18,036.72 |
| 5 | Workstation | $17,970.25 |

**Business Implication:** More than half of total revenue was concentrated among five products, creating potential exposure to changes in demand, pricing, or product availability.

### 4. Category Revenue Concentration

Computers & Networking generated **68.98% of total revenue**.

**Business Implication:** Revenue performance was heavily dependent on a single product category. Changes within this category could have a significant impact on overall business performance.

### 5. August Revenue Decline

Computers & Networking accounted for **90.44% of the net August revenue decline**.

The largest product-level declines included:

| Product | Approximate Revenue Change |
|---|---:|
| Mesh Wi-Fi System | -$8.5K |
| Desktop Computer | -$6.9K |
| Wi-Fi Router | -$1.6K |

The Office category partially offset revenue declines elsewhere by increasing revenue by approximately $2.3K.

**Business Implication:** The August revenue decline was primarily concentrated within Computers & Networking, rather than being evenly distributed across the business.

Management should prioritize investigating the products that contributed most significantly to the decline.

---

## Management Recommendations

### 1. Investigate Inventory Availability

Review historical inventory levels, replenishment activity, and stockout records for high-revenue products, particularly the Mesh Wi-Fi System and Desktop Computer.

### 2. Evaluate Pricing and Promotional Activity

Investigate historical pricing changes, promotional campaigns, discount activity, and competitor pricing to determine whether pricing-related factors may have contributed to declining revenue.

### 3. Analyze Product Demand and Customer Behavior

Review customer purchasing patterns, product demand, transaction behavior, and product mix to identify potential changes in consumer preferences.

### 4. Monitor Revenue Concentration

Establish recurring category-level and product-level performance reporting to monitor dependence on high-revenue products and identify emerging business risks.

### 5. Expand Profitability Analysis

Incorporate product cost and gross margin data to evaluate profitability alongside revenue performance.

Revenue growth alone does not necessarily indicate improved business profitability.

---

## Proposed Business Experiment

### Mesh Wi-Fi System — Competitive Pricing Analysis

The Mesh Wi-Fi System was the highest-revenue product during the analysis period and one of the largest contributors to the August revenue decline.

Management should conduct a competitive pricing analysis to determine whether the product is priced materially higher than comparable alternatives.

If a meaningful pricing disadvantage is identified, management could evaluate a temporary targeted price reduction or promotional offer through a controlled experiment.

### Proposed Evaluation Framework

**Competitor Pricing → Pricing Decision → Units Sold → Transaction Volume → Revenue → Gross Profit / Margin**

The experiment should evaluate:

- Changes in units sold.
- Changes in transaction volume.
- Revenue performance.
- Gross profit and product margin.
- Whether increased sales volume offsets the reduction in selling price.

The objective is to evaluate whether a pricing adjustment improves business performance without creating an unacceptable reduction in profitability.

This is a proposed investigation and experiment, not a confirmed explanation for the observed revenue decline.

---

## Data Limitations

The available dataset supports performance analysis and identification of revenue drivers but does not establish causation.

The following information was not available:

| Missing Data | Potential Analytical Value |
|---|---|
| Customer IDs | Customer segmentation and purchasing behavior |
| Historical Inventory Levels | Inventory availability and stockout investigation |
| Stockout Dates | Relationship between availability and revenue |
| Promotion History | Promotional effectiveness |
| Campaign Data | Marketing performance analysis |
| Discount History | Pricing and discount impact |
| Website or Store Traffic | Demand and conversion analysis |
| Competitor Pricing | Competitive positioning |
| Product Cost | Cost analysis |
| Product Margin | Profitability analysis |

Additional data would be required to determine whether inventory availability, pricing, customer demand, promotional activity, or other factors contributed to the observed revenue decline.

Analytical findings and potential explanations are intentionally distinguished throughout the project.

---

## Project Deliverables

| Deliverable | Description |
|---|---|
| [Final Power BI Report](./PowerBI/Ujjsha_Retail_Dashboard_Final.pbix) | Completed interactive five-page Power BI report |
| [Excel Analysis Workbook](./Excel/Ujjsha_Retail_Project1.xlsx) | Data validation, calculations, PivotTables, and Excel dashboard |
| [Excel Dashboard PDF](./Ujjsha_Retail_Project1.pdf) | Static preview of the Excel dashboard |
| [Business Findings](./Project1_Business_Findings.md) | Detailed analytical findings and business interpretation |
| [Executive Insights](./PowerBI/Executive_Insights.md) | Executive revenue and trend analysis |
| [Product Performance Insights](./PowerBI/Product_Performance_Insights.md) | Product rankings and revenue concentration analysis |
| [Revenue Driver Insights](./PowerBI/Revenue_Drivers_Insights.md) | Detailed investigation of revenue changes |
| [Portfolio Quality Assurance](./PowerBI/Portfolio_QA.md) | Final report validation and quality assurance documentation |
| [Power BI Report v1.0](./PowerBI/Ujjsha_Retail_Dashboard_v1.0.pbix) | Earlier report version retained for development history |

---

## Skills Demonstrated

### Technical Analytics

- SQL and PostgreSQL
- Exploratory Data Analysis
- Data Cleaning and Validation
- Data Aggregation
- Excel PivotTables
- Power Query
- Relational Data Modeling
- DAX
- Time Intelligence
- KPI Development
- Revenue Contribution Analysis
- Month-over-Month Analysis

### Business Intelligence

- Power BI
- Dashboard Design
- Interactive Reporting
- Data Visualization
- Executive Reporting
- Drill-down and Drill-through
- Product Performance Analysis

### Business Analysis

- Business Requirements Analysis
- Revenue Driver Investigation
- Business Performance Evaluation
- Analytical Problem-Solving
- Business Storytelling
- Evidence-Based Recommendations
- Data Limitations Assessment
- Business Experiment Design

### Project Management & Documentation

- Git and GitHub
- Version Control
- Technical Documentation
- Quality Assurance

---

## Project Conclusion

This project demonstrates an end-to-end analytics workflow, from business problem definition and data validation to interactive business intelligence reporting and management recommendations.

The analysis identified significant revenue concentration, quantified monthly performance changes, and established the primary product and category contributors to declining revenue.

Rather than assuming causation, the project translates observed findings into targeted investigation areas and a proposed business experiment.

The completed solution demonstrates the practical application of SQL, Excel, Power BI, DAX, data modeling, and business analysis to a simulated retail business scenario.

---

## Author

**Ujjwal Poudel**

Business Analysis | Data Analytics | Business Intelligence

[View Full Data Analytics Portfolio](../../../README.md)

[GitHub Profile](https://github.com/Ujjwal687621)

---

*Transforming data into meaningful insights to support informed business decisions.*
