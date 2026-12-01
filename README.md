# Bicycle Sales & Distribution Analytics
### An End-to-End Power BI Business Intelligence Project

**Transforming sales and distribution data into actionable business intelligence using SQL Server, Power BI and Power BI Service.**

---

## 1. Project Overview

This project focuses on developing an end-to-end Business Intelligence solution for a bicycle sales and distribution business operating across six international markets: the United States, Australia, the United Kingdom, Germany, France and Canada.

The objective was to transform transactional sales data into a centralised, reliable and interactive analytics solution that enables management to monitor business performance, understand customer behaviour, evaluate product profitability and assess order fulfilment operations.

The solution integrates a SQL Server data warehouse with Power BI, delivering a structured semantic model, five interactive report pages, an executive dashboard and a published Power BI app.

The project also incorporates enterprise-oriented Power BI capabilities, including dynamic Row-Level Security (RLS), scheduled refresh, dataflows, workspace management and controlled Development, Testing and Production environments.

### Project at a Glance

| Category | Description |
|---|---|
| Industry | Bicycle Sales & Distribution |
| Project Type | End-to-End Business Intelligence |
| Data Period | January 2011 – Early 2014 |
| Total Sales | Approximately 29M |
| Total Profit | Approximately 12M |
| Total Orders | Approximately 28K |
| Total Customers | 18,484 |
| Data Model | Star Schema |
| Report Pages | 5 |
| Refresh Frequency | Daily at 6:00 AM |
| Deployment | Development, Test and Production |

---

## 2. Business Problem

The business operates across multiple markets and sells bicycles, accessories and clothing. However, management requires a consistent view of sales performance, customer purchasing behaviour, product profitability and distribution efficiency.

The project addresses the following business challenges:

- Limited visibility into sales performance across different countries and product categories.
- Difficulty identifying products and categories contributing most to revenue and profitability.
- Insufficient understanding of customer purchasing behaviour and customer acquisition.
- Limited visibility into order fulfilment and shipping performance.
- The need for secure access to business information based on users' assigned countries.
- The need for reliable, automatically refreshed reporting rather than manual data preparation.

### Business Objectives

The solution was designed to:

1. Establish a single trusted source of business performance reporting.
2. Analyse sales trends across different periods and geographical markets.
3. Evaluate customer purchasing patterns and customer value.
4. Identify high-performing products and profitable product categories.
5. Monitor order fulfilment and shipping performance.
6. Implement automated data refresh and controlled report deployment.
7. Restrict access to sensitive business information using dynamic Row-Level Security.

---

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| SQL Server | Data warehouse and data storage |
| Power BI Desktop | Semantic modelling and report development |
| Power Query | Data preparation and transformation |
| DAX | Measures, calculations and business logic |
| Power BI Service | Cloud deployment and report distribution |
| On-premises Data Gateway | Secure connectivity to the local SQL Server |
| Power BI Dataflows | Reusable data preparation |
| GitHub | Project documentation and version management |

---

## 4. Data Architecture

The solution follows a layered data warehouse architecture consisting of Bronze, Silver and Gold layers.

The architecture separates raw data ingestion, data cleaning and transformation, and analytical modelling.

### Architecture Overview

**Source Systems → SQL Server Data Warehouse → Power BI Semantic Model → Reports → Executive Dashboard → Power BI App**

| Layer | Responsibility |
|---|---|
| Source | CRM and ERP sales, customer and product data |
| Bronze | Raw source data ingestion |
| Silver | Data cleaning, standardisation and quality checks |
| Gold | Business-ready dimensional model |
| Semantic Model | Relationships, measures, calculations and security |
| Presentation | Interactive reports, dashboards and Power BI app |

Power BI connects to the Gold layer of the warehouse, ensuring that reporting is built on structured and standardised data.

*Note: The detailed construction and transformation of the SQL Server data warehouse are documented separately.*

---

## 5. Data Modelling and Semantic Model

The Power BI semantic model follows a Star Schema design, with the sales fact table at the centre and supporting dimension tables.

### Model Tables

| Table | Type | Description |
|---|---|---|
| fact_sales | Fact | Sales transactions and order-line information |
| dim_products | Dimension | Product details, product line and cost |
| dim_category | Dimension | Product categories |
| dim_customers | Dimension | Customer identifiers and names |
| dim_location | Dimension | Customer geographical information |
| dim_date | Dimension | Calendar and time-intelligence attributes |
| Measure Table | Helper | Centralised DAX measures |
| Security_Map | Helper | User-to-country security mapping |
| Time-Intelligence | Calculation Group | Reusable time-based calculations |

### Relationships

The model uses one-to-many relationships with single-direction filtering.

Key relationships include:

- dim_products → fact_sales
- dim_category → dim_products
- dim_customers → fact_sales
- dim_location → dim_customers
- dim_date → fact_sales

The date dimension also supports inactive relationships for shipping and due dates, allowing alternative date-based analysis.

### DAX and Business Measures

A centralised Measure Table was created to maintain consistent business calculations.

Key measures include:

- Total Sales
- Total Profit
- Profit Margin %
- Total Orders
- Average Order Value
- Average Price
- Total Customers
- Average Sales per Customer
- Orders per Customer
- Average Shipping Time
- On-time Delivery %

A calculation group containing 16 calculation items was also implemented to support reusable time-intelligence calculations without creating unnecessary duplicate measures.

---

## 6. Power BI Report Development

The analytical solution consists of five interconnected report pages.

### 6.1 Executive Overview

Provides management with a consolidated view of overall business performance.

Key components:
- Total sales and profit.
- Total orders and customers.
- Average order value.
- Sales trends over time.
- Revenue by country.
- Sales by product line.
- Top 10 products.

### 6.2 Sales Analysis

Examines sales performance over different periods and product categories.

Key components:
- Revenue trends.
- Order trends.
- Units sold.
- Revenue by category and year.
- Interactive Bar and Line chart switching.

### 6.3 Customer Analysis

Focuses on customer purchasing behaviour and customer acquisition.

Key components:
- Total customers.
- Average sales per customer.
- Orders per customer.
- Sales and customers by country.
- Top 10 customers.
- New customer acquisition trends.

### 6.4 Product Analysis

Evaluates product performance and profitability.

Key components:
- Total sales and profit.
- Average profit margin.
- Revenue by category.
- Profit margin by category.
- Top 10 products by sales.

### 6.5 Operations Analysis

Examines order fulfilment and shipping performance.

Key components:
- Total orders.
- Average shipping time.
- On-time delivery percentage.
- Order volume by country.

### Report Design and Interactivity

The report incorporates:
- Synchronized slicers across report pages.
- Custom page navigation buttons.
- Interactive chart switching.
- Report tooltips.
- Consistent visual design.
- Business insights accompanying report visuals.

---

## 7. Key Business Findings

The analysis revealed several important business patterns.

| Business Area | Key Finding |
|---|---|
| Sales Performance | Sales increased significantly in 2013. |
| Order Behaviour | Orders and new customers grew faster than revenue, resulting in a lower average order value. |
| Product Performance | Bicycles contribute more than 95% of total revenue. |
| Product Profitability | Accessories generate the highest profit margin at approximately 62%. |
| Customer Behaviour | Customers place approximately 1.5 orders on average. |
| Market Concentration | The United States and Australia contribute approximately 63% of total sales. |
| Operations | Orders show a consistent seven-day shipping period and 100% on-time delivery. |

**Important observation:** The uniform seven-day shipping period and 100% on-time delivery require further investigation to establish whether the source data accurately reflects actual delivery performance.

---

## 8. Business Recommendations

Based on the analytical findings, the following recommendations were identified:

1. **Increase repeat purchases:** Develop strategies to encourage customers to purchase more frequently.

2. **Improve accessory and clothing sales:** Increase cross-selling opportunities to improve overall profitability.

3. **Increase average order value:** Investigate purchasing patterns and opportunities to increase customer spending.

4. **Diversify geographical markets:** Reduce the business's dependence on the United States and Australia.

5. **Strengthen product portfolio management:** Monitor the contribution of top-performing products and protect the broader product range.

6. **Improve delivery monitoring:** Validate shipping data and introduce more reliable delivery performance measurements.

7. **Strengthen data quality:** Investigate unmatched geographical records and improve the completeness of the underlying dataset.

---

## 9. Power BI Service Deployment

The solution was deployed using three separate Power BI workspaces to simulate a controlled enterprise reporting environment.

| Workspace | Purpose |
|---|---|
| Development (Dev) | Report development and validation |
| Testing (Test) | Quality assurance and review |
| Production (Prod) | Approved reports for business consumption |

### Release Management

A controlled publishing process was followed:

1. Develop or modify the report in Power BI Desktop.
2. Publish to the Development workspace.
3. Validate report calculations, visuals and security.
4. Promote the approved version to Testing.
5. Publish the validated version to Production.
6. Verify gateway connectivity and scheduled refresh.
7. Update the Power BI app after production releases.

Deployment pipelines were unavailable under the licence used, so workspace promotion was managed manually using consistent naming and a release checklist.

### Gateway and Scheduled Refresh

An on-premises data gateway was configured to connect Power BI Service to the local SQL Server data warehouse.

The production semantic model was configured to refresh daily at 6:00 AM (UTC+02:00).

A dedicated read-only SQL login was used for the gateway connection, following the principle of least privilege.

### Dataflow Implementation

A second semantic model version (v1.2) was developed using a Power BI Dataflow instead of connecting directly to SQL Server.

This implementation explored reusable data preparation, allowing multiple semantic models to consume the same prepared datasets.

The dataflow-based model was validated against version 1.1, and both versions produced matching results during testing.

---

## 10. Security and Governance

### Dynamic Row-Level Security (RLS)

Dynamic Row-Level Security was implemented using a dedicated Security_Map table.

The table maps user email addresses to their authorised countries.

A single security role, **Dynamic Country**, dynamically filters geographical data based on the signed-in user's email address.

This approach eliminates the need to create separate security roles for every country.

Security was tested using Power BI Desktop's View As functionality and Power BI Service's Test as role functionality.

### Governance and Monitoring

Additional governance capabilities included:

- Workspace-based access management.
- Promoted semantic model endorsement.
- Power BI app distribution.
- Data lineage monitoring.
- Usage metrics.
- Controlled publishing and release management.

---

## 11. Validation and Quality Assurance

Quality assurance was performed throughout the development and deployment process.

Key validation activities included:

- Testing DAX calculations against the underlying data.
- Verifying fact and dimension relationships.
- Comparing the direct SQL and dataflow-based model versions.
- Reviewing report insights against the actual visualisations.
- Testing dynamic Row-Level Security.
- Checking gateway connectivity and scheduled refresh.
- Identifying unmatched geographical records.
- Investigating data completeness and inconsistencies.

Known data limitations include approximately 0.2M in sales without a matching country and incomplete 2014 data.

---

## 12. Challenges and Solutions

| Challenge | Resolution |
|---|---|
| Incorrect or inconsistent DAX calculations | Rebuilt and validated the measures against the underlying data. |
| Report insights not matching visualisations | Reviewed and corrected statements against the charts. |
| Duplicate items after publishing | Applied consistent naming conventions when publishing updates. |
| Gateway authentication issues | Configured SQL Server mixed-mode authentication and a dedicated read-only login. |
| Scheduled refresh failures | Investigated machine availability and documented recovery procedures. |
| Dataflow Gen2 unavailable | Implemented the reusable preparation layer using a Gen1 dataflow. |
| Deployment pipelines unavailable | Used controlled manual promotion between workspaces. |
| Limited real-user security testing | Tested mapped users through View As and Test as role; real-user validation remains planned. |

---

## 13. Future Enhancements

Potential improvements identified for future development include:

- Introducing sales targets and budgets.
- Developing year-over-year performance analysis.
- Implementing customer retention and repeat-purchase analysis.
- Updating the dataset with more recent transactions.
- Resolving unmatched geographical records.
- Capturing actual shipping and delivery dates.
- Adding customer-level drill-through analysis.
- Expanding security testing with additional real users.

---

## 14. Skills Demonstrated

This project demonstrates practical experience across several Business Intelligence and Data Analytics disciplines.

| Skill Area | Practical Application |
|---|---|
| Business Analysis | Requirements gathering and translating business questions into analytical solutions. |
| Data Modelling | Star Schema design and relationship management. |
| DAX | Measures, calculation groups and dynamic security. |
| Power Query | Data preparation and transformation. |
| Report Development | Interactive reports, navigation and tooltips. |
| Power BI Service | Workspace management, publishing and app deployment. |
| Data Connectivity | On-premises gateway and scheduled refresh. |
| Data Security | Dynamic Row-Level Security. |
| Data Governance | Endorsement, lineage and usage monitoring. |
| Release Management | Development, Testing and Production workflows. |
| Data Storytelling | Translating analytical findings into business recommendations. |

---

## 15. Project Files

The repository contains the Power BI project versions:

| File | Description |
|---|---|
| sales project - v1.1 - DEV.pbix | Development version |
| sales project - v1.1 - TEST.pbix | Testing version |
| sales project - v1.1 - PRO.pbix | Production version |

The complete project case study provides the supporting business, technical, analytical and deployment documentation.

---

## Conclusion

The Bicycle Sales & Distribution Analytics project demonstrates how raw business data can be transformed into a structured Business Intelligence solution that supports operational monitoring and strategic decision-making.

Beyond developing interactive Power BI reports, the project incorporates dimensional modelling, DAX calculations, reusable data preparation, dynamic security, automated refresh, governance and controlled deployment.

The result is an end-to-end BI implementation that demonstrates practical application of Power BI in a structured business reporting environment.
