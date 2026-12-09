# SQL Data Warehouse Project

An end-to-end SQL Server Data Warehouse project designed to integrate CRM and ERP source data, implement the Medallion Architecture (Bronze, Silver, and Gold layers), and transform raw data into clean, standardized, and business-ready information for analytical and reporting purposes.

This project demonstrates practical Data Engineering concepts, including SQL-based ETL pipelines, data ingestion, data cleansing, data standardization, data integration, data lineage, and dimensional modelling using a Star Schema.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Objectives](#project-objectives)
3. [Data Sources](#data-sources)
4. [High-Level Architecture](#high-level-architecture)
5. [Medallion Architecture](#medallion-architecture)
6. [Data Flow and Lineage](#data-flow-and-lineage)
7. [Data Integration](#data-integration)
8. [Data Modelling](#data-modelling)
9. [Data Catalog](#data-catalog)
10. [Repository Structure](#repository-structure)
11. [Technologies and Tools](#technologies-and-tools)
12. [Key Concepts Implemented](#key-concepts-implemented)
13. [How to Run the Project](#how-to-run-the-project)
14. [Project Outcome](#project-outcome)

---

## 1. Project Overview

The objective of this project is to design and implement a centralized SQL Server Data Warehouse by integrating data from two different source systems:

- **CRM (Customer Relationship Management):** Contains customer information, product details, and sales transaction records.
- **ERP (Enterprise Resource Planning):** Contains additional customer information, geographical details, and product category information.

The source data is processed through three layers of the Medallion Architecture:

- **Bronze Layer:** Stores raw, unprocessed source data.
- **Silver Layer:** Stores cleaned and standardized data.
- **Gold Layer:** Stores integrated, business-ready data for analytical consumption.

The final Gold Layer is structured using a Star Schema to support analytical queries and reporting.

## 2. Project Objectives

- Design a structured SQL Server Data Warehouse.
- Integrate data from CRM and ERP source systems.
- Implement the Bronze, Silver, and Gold architecture.
- Develop SQL-based ETL pipelines using stored procedures.
- Perform data cleansing, standardization, and normalization.
- Apply data integration and business transformation logic.
- Implement dimensional modelling using a Star Schema.
- Maintain proper documentation and naming conventions.
- Manage project development and version control using Git and GitHub.

## 3. Data Sources

This project uses CSV datasets from two source systems.

### CRM – Customer Relationship Management

| Dataset | Description |
|---|---|
| cust_info.csv | Customer demographic and personal information |
| prd_info.csv | Product details and product attributes |
| sales_details.csv | Sales transactions and order information |

### ERP – Enterprise Resource Planning

| Dataset | Description |
|---|---|
| CUST_AZ12.csv | Additional customer information, including birthdate |
| LOC_A101.csv | Customer geographical and country information |
| PX_CAT_G1V2.csv | Product category and classification information |

All six source datasets are maintained in the `datasets/` directory.

## 4. High-Level Architecture

The Data Warehouse follows a three-layer Medallion Architecture, where data moves from source systems through different transformation stages before becoming available for business consumption.

![High Level Data Warehouse Architecture](docs/data_architecture.drawio.png)

The architecture consists of:

- **Sources:** CRM and ERP CSV files.
- **Bronze Layer:** Raw data ingestion and storage.
- **Silver Layer:** Data cleansing and standardization.
- **Gold Layer:** Business transformations and analytical data modelling.
- **Consumption:** Business Intelligence reporting, ad-hoc SQL queries, and Machine Learning applications.

## 5. Medallion Architecture

### 5.1 Bronze Layer – Raw Data

The Bronze Layer is the initial storage layer that maintains source data in its original form.

**Characteristics:**

- Stores raw, unprocessed data directly from source systems.
- Preserves the original source structure.
- Uses SQL tables for data storage.
- Implements batch processing and full-load mechanisms.
- Uses the Truncate and Insert approach for data loading.
- Performs no data transformations.
- Uses SQL stored procedures for data ingestion.

**Objective:** Maintain source data traceability and support debugging.

### 5.2 Silver Layer – Cleaned and Standardized Data

The Silver Layer processes raw data from the Bronze Layer and prepares it for analytical use.

**Transformations include:**

- Data cleansing
- Data standardization
- Data normalization
- Derived column creation
- Data enrichment

**Characteristics:**

- Stores cleaned and standardized data.
- Uses SQL tables for data storage.
- Implements batch processing and full-load mechanisms.
- Uses SQL stored procedures for transformation processes.

**Objective:** Improve data quality, consistency, and reliability.

### 5.3 Gold Layer – Business-Ready Data

The Gold Layer contains integrated and business-ready data designed for reporting and analytical consumption.

**Transformations include:**

- Data integration
- Data aggregation
- Business logic and rules

**Characteristics:**

- Uses SQL views for analytical data representation.
- Implements Star Schema modelling.
- Supports fact and dimension objects.
- Provides business-ready data for reporting and analytics.
- Does not require a separate physical data-loading process in this architecture.

**Objective:** Provide structured and meaningful data for business users and data analysts.

## 6. Data Flow and Lineage

Data lineage represents the movement of data from the original source systems through the different Data Warehouse layers.

![Data Flow and Lineage](docs/data_flow.drawio.png)

The data processing flow follows these stages:

1. Extract source data from CRM and ERP systems.
2. Load raw datasets into the Bronze Layer.
3. Transfer data into the Silver Layer.
4. Apply cleansing and standardization.
5. Integrate relevant datasets in the Gold Layer.
6. Organize the final data into fact and dimension objects.
7. Make the data available for analytical consumption.

## 7. Data Integration

Data integration combines related information from CRM and ERP source systems to create a unified representation of business data.

![Data Integration](docs/data_integration.drawio.png)

The integration process involves:

- Identifying relationships between CRM and ERP datasets.
- Matching customer and product information.
- Combining relevant source attributes.
- Integrating transformed data into the Gold Layer.
- Supporting customer and product dimension creation.

The integration process helps eliminate data silos and provides a consistent representation of business information.

## 8. Data Modelling

The Gold Layer follows a Star Schema consisting of one central fact table and two dimension tables.

![Sales Data Mart - Star Schema](docs/model.drawio.png)

### 8.1 Dimension Tables

**gold.dim_customers**

Stores customer-related information, including:

- Customer identifiers
- Customer number
- First and last name
- Country
- Marital status
- Gender
- Birthdate
- Record creation date

**gold.dim_products**

Stores product-related information, including:

- Product identifiers
- Product number
- Product name
- Category and subcategory
- Maintenance requirements
- Cost
- Product line
- Start date

### 8.2 Fact Table

**gold.fact_sales**

Stores transactional sales information, including:

- Order number
- Product key
- Customer key
- Order date
- Shipping date
- Due date
- Sales amount
- Quantity
- Price

### 8.3 Relationships

The fact table connects to both dimension tables through surrogate keys:

- `customer_key` connects `gold.fact_sales` with `gold.dim_customers`.
- `product_key` connects `gold.fact_sales` with `gold.dim_products`.

This structure supports analytical queries across customers, products, and sales transactions.

## 9. Data Catalog

The Gold Layer data catalog documents the purpose, column names, data types, and descriptions of the analytical objects.

The detailed documentation is available here:

[View Gold Layer Data Catalog](docs/data_catalog.md)

## 10. Repository Structure

```text
SQL-Data-Warehouse-Project/
│
├── datasets/
│   ├── CUST_AZ12.csv
│   ├── LOC_A101.csv
│   ├── PX_CAT_G1V2.csv
│   ├── cust_info.csv
│   ├── prd_info.csv
│   └── sales_details.csv
│
├── docs/
│   ├── data_architecture.drawio.png
│   ├── data_catalog.md
│   ├── data_flow.drawio.png
│   ├── data_integration.drawio.png
│   ├── layer_drawio.png
│   ├── model.drawio.png
│   ├── naming_conventions.md
│   └── requirements.md
│
├── scripts/
│
├── tests/
│
├── LICENSE
└── README.md
```

### Documentation Files

| File | Description |
|---|---|
| data_architecture.drawio.png | High-level Data Warehouse architecture |
| data_catalog.md | Gold Layer data catalog |
| data_flow.drawio.png | Data flow and lineage |
| data_integration.drawio.png | CRM and ERP data integration |
| layer_drawio.png | Bronze, Silver, and Gold layer workflow |
| model.drawio.png | Sales Data Mart Star Schema |
| naming_conventions.md | Database object naming conventions |
| requirements.md | Project requirements and guidelines |

## 11. Technologies and Tools

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Data Warehouse implementation |
| SQL (T-SQL) | Data querying and transformations |
| SQL Server Management Studio (SSMS) | Database development and management |
| Stored Procedures | Data ingestion and transformation |
| SQL Views | Business-ready data representation |
| CSV | Source data format |
| Draw.io | Architecture and data modelling diagrams |
| Git | Version control |
| GitHub | Source code and project documentation management |

## 12. Key Concepts Implemented

- Data Warehousing
- ETL (Extract, Transform, Load)
- Medallion Architecture
- Data Ingestion
- Batch Processing
- Full Load
- Truncate and Insert
- Data Cleansing
- Data Standardization
- Data Normalization
- Derived Columns
- Data Enrichment
- Data Integration
- Data Aggregation
- SQL Stored Procedures
- SQL Views
- Dimensional Modelling
- Star Schema
- Fact and Dimension Tables
- Surrogate Keys
- Data Lineage
- Database Naming Conventions
- Version Control using Git

## 13. How to Run the Project

Follow these steps to set up and execute the Data Warehouse project.

1. Clone this repository to your local machine.

   ```bash
   git clone https://github.com/varshrinirn/SQL-Data-Warehouse-Project.git
   ```

2. Install and configure Microsoft SQL Server.

3. Open SQL Server Management Studio (SSMS) and connect to your SQL Server instance.

4. Create the required Data Warehouse database.

5. Download or use the CSV datasets available in the `datasets/` directory.

6. Configure the correct local file paths in the SQL loading scripts.

7. Execute the SQL scripts in the appropriate order:
   - Bronze Layer
   - Silver Layer
   - Gold Layer

8. Verify the loaded data and transformations.

9. Query the Gold Layer views to explore the final business-ready data.

**Note:** The CSV file paths used in SQL loading scripts must be configured according to the local machine. GitHub repository paths cannot be directly used as local SQL Server file paths.

## 14. Project Outcome

This project demonstrates the design and implementation of an end-to-end SQL Server Data Warehouse using the Medallion Architecture.

By integrating CRM and ERP source data, applying structured data transformations, and implementing dimensional modelling, the project converts raw datasets into clean, standardized, integrated, and business-ready information.

The resulting Data Warehouse provides a structured foundation for analytical querying, business intelligence reporting, and data-driven decision-making.

---

**Project Domain:** Data Engineering | SQL | Data Warehousing | ETL | Data Modelling | Data Analytics

**Repository:** https://github.com/varshrinirn/SQL-Data-Warehouse-Project
