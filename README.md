# Credit Risk & Delinquency Analytics Platform

## About the Project

This project aims to develop an end-to-end Business Intelligence platform focused on credit portfolio analysis and delinquency monitoring.

The solution aims to transform financial data into actionable insights to support credit portfolio monitoring, identify delinquency patterns, and track financial risk indicators.

The development covers the entire data lifecycle, from data ingestion and validation to dimensional modeling, analytical processing, and information delivery through interactive dashboards.

## Technologies and Tools

| Technology | Application |
|---|---|
| Python | Data processing, validation, and automation |
| Pandas and NumPy | Data manipulation and analysis |
| SQL | Data querying, transformation, and analysis |
| Google BigQuery | Data warehousing and analytical processing |
| Dimensional Modeling | Fact and dimension table design |
| Power Query | Data transformation and preparation |
| Power BI | Dashboard and report development |
| DAX | Measures and analytical metrics |
| Power BI Service | Report publishing and management within a personal workspace |
| Git and GitHub | Version control and project documentation |

## Business Objectives

The platform aims to support credit portfolio analysis and monitoring through the following objectives:

- Monitor credit portfolio performance over time.
- Track delinquency indicators.
- Identify credit products with higher risk exposure.
- Analyze payment delays and delinquency patterns over time.
- Evaluate the recovery of overdue amounts.
- Identify risk concentration across customer profiles and credit products.
- Support business decision-making through data-driven insights.

## Planned Key Performance Indicators (KPIs)

- Total credit portfolio value.
- Number of active loan contracts.
- Outstanding loan balance.
- Total overdue amount.
- Delinquency rate.
- Number of delinquent contracts.
- Delinquency by days-past-due ranges.
- Delinquency by credit product.
- Credit recovery rate.
- Monthly credit portfolio evolution.

## Solution Architecture

The project will follow a structured data processing workflow divided into the following stages:

1. **Data Ingestion:** Acquisition of public or synthetic datasets, with documented sources.
2. **Data Processing:** Use of Python for data preparation, standardization, and validation.
3. **Data Storage:** Loading datasets into Google BigQuery.
4. **Data Transformation:** Use of SQL for data processing and analytical structure development.
5. **Data Modeling:** Implementation of a dimensional model using the Star Schema approach.
6. **Data Visualization:** Connecting Power BI to the analytical environment to develop interactive dashboards.
7. **Deployment:** Publishing reports to Power BI Service.

### Data Flow

Data Sources → Python → BigQuery → SQL → Dimensional Modeling → Power BI → Power BI Service

## Cost and Technical Constraints

The project will be developed exclusively using free tools and service tiers.

The main technical constraints considered are:

- **BigQuery Sandbox:** Storage, query processing, and table expiration limits.
- **Power BI Service Free:** Publishing and usage restricted to personal workspace capabilities.
- **GitHub Free:** Source code version control and project hosting.

Architecture and data processing decisions will be adapted to comply with these limitations, without requiring paid subscriptions or services.

## Data Sources

The project will use public and/or synthetic datasets related to credit markets and loan delinquency.

The origin, licensing terms, structure, and characteristics of each dataset will be documented before use.

Synthetic data, whenever used, will be clearly identified and distinguished from publicly sourced data.

## Data Quality and Reliability

Data quality checks will be implemented to identify and evaluate:

- Duplicate records.
- Missing values.
- Date inconsistencies.
- Identifier integrity.
- Invalid financial values.
- Consistency between loan contracts and installment records.

Data validation results will be documented throughout the development process.

## Development Status

| Project Stage | Status |
|---|---|
| Planning and business scope definition | In Progress |
| Local development environment setup | Completed |
| Repository structure setup | In Progress |
| Data acquisition | Pending |
| Python data processing | Pending |
| BigQuery Data Warehouse | Pending |
| Dimensional modeling | Pending |
| Power BI development | Pending |
| Power BI Service deployment | Pending |
| Final documentation | Pending |

---

**Project developed for educational purposes and to demonstrate technical skills in Business Intelligence and Data Analytics.**