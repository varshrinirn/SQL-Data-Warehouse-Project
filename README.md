# SQL-Data-Warehouse-Project
# SQL Data Warehouse Project

An end-to-end SQL Server Data Warehouse project built using the Medallion Architecture (Bronze, Silver, and Gold layers) to integrate CRM and ERP source data, perform data transformations, and develop a business-ready analytical data model.

This project demonstrates practical Data Engineering concepts, including ETL processes, data ingestion, data cleansing, standardization, data integration, data lineage, and dimensional modelling using SQL.

## Project Overview

The objective of this project is to build a centralized Data Warehouse that integrates data from two source systems:

- **CRM (Customer Relationship Management):** Provides customer information, product details, and sales transaction records.
- **ERP (Enterprise Resource Planning):** Provides additional customer information, geographical details, and product category information.

The source data is processed through three layers of the Medallion Architecture to transform raw data into clean, standardized, and business-ready information.

## Architecture

The Data Warehouse follows a three-layer Medallion Architecture:

![High Level Data Warehouse Architecture](docs/data_architecture.drawio.png)

### 1. Bronze Layer – Raw Data

- Stores raw, unprocessed data directly from CRM and ERP source systems.
- Maintains the original structure of the source data.
- Uses CSV files as the source format.
- Implements batch processing and full-load mechanisms.
- Uses the Truncate and Insert approach for data loading.
- Performs no data transformations.
- Uses SQL stored procedures for data ingestion.

### 2. Silver Layer – Cleaned and Standardized Data

- Stores cleaned and standardized data from the Bronze Layer.
- Performs data cleansing to handle inconsistencies.
- Applies data standardization and normalization.
- Creates derived columns where required.
- Performs data enrichment.
- Uses SQL stored procedures to manage transformations.

### 3. Gold Layer – Business-Ready Data

- Integrates transformed data from the Silver Layer.
- Applies business logic and aggregation.
- Organizes analytical data using a Star Schema.
- Includes fact and dimension objects.
- Uses SQL views to provide business-ready data for analytical queries and reporting.

## Data Flow and Lineage

Data lineage illustrates how data moves from the original CRM and ERP source systems through the Bronze and Silver layers into the final Gold Layer.

![Data Flow and Lineage](docs/data_flow.drawio.png)

The data processing workflow consists of:

1. Extracting raw CSV files from CRM and ERP source systems.
2. Loading the source data into the Bronze Layer.
3. Cleaning and standardizing the data in the Silver Layer.
4. Integrating transformed data in the Gold Layer.
5. Making business-ready data available for analytical consumption.

## Data Integration

The project integrates data from CRM and ERP systems by identifying relationships between source datasets and combining relevant information across the Data Warehouse layers.

![Data Integration](docs/data_integration.drawio.png)

## Data Layer Workflow

Each layer follows a structured development workflow involving analysis, coding, validation, and documentation.

![Bronze Silver Gold Workflow](docs/layer_drawio.png)

- **Analysing:** Understanding source systems, datasets, and business requirements.
- **Coding:** Implementing data ingestion and transformation logic.
- **Validating:** Performing data completeness, correctness, and schema checks.
- **Documentation:** Maintaining project documentation and version control using Git.

## Data Modelling – Star Schema

The Gold Layer follows a Star Schema consisting of two dimension objects and one central fact object.

![Sales Data Mart Star Schema](docs/model.drawio.png)

### Dimension Tables

**1. gold.dim_customers**

Stores customer information, including customer identifiers, names, country, marital status, gender, birthdate, and record creation date.

**2. gold.dim_products**

Stores product information, including product identifiers, product names, categories, subcategories, maintenance requirements, cost, product line, and start date.

### Fact Table

**3. gold.fact_sales**

Stores transactional sales information, including order number, customer key, product key, order date, shipping date, due date, sales amount, quantity, and price.

The fact table connects to the customer and product dimension tables through their respective surrogate keys.

## Documentation

The `docs/` directory contains the following project documentation:

| File | Description |
|---|---|
| `data_architecture.drawio.png` | High-level Data Warehouse architecture |
| `data_catalog.md` | Gold Layer tables, columns, data types, and descriptions |
| `data_flow.drawio.png` | Data movement and lineage across the layers |
| `data_integration.drawio.png` | CRM and ERP source data integration |
| `layer_drawio.png` | Bronze, Silver, and Gold layer workflow |
| `model.drawio.png` | Sales Data Mart Star Schema |
| `naming_conventions.md` | Database object naming standards |
| `requirements.md` | Project requirements and implementation guidelines |

## Technologies and Tools

- Microsoft SQL Server
- SQL (T-SQL)
- SQL Server Management Studio (SSMS)
- Stored Procedures
- SQL Views
- CSV Files
- Draw.io
- Git
- GitHub

## Key Concepts Implemented

- Data Warehousing
- ETL (Extract, Transform, Load)
- Medallion Architecture
- Data Ingestion
- Batch Processing
- Full Load and Truncate & Insert
- Data Cleansing
- Data Standardization
- Data Normalization
- Data Enrichment
- Data Integration
- Data Aggregation
- SQL Stored Procedures
- SQL Views
- Star Schema
- Fact and Dimension Tables
- Data Lineage
- Database Naming Conventions
- Version Control using Git

## Repository Structure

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
├── tests/
├── LICENSE
└── README.md
```

## How to Run the Project

1. Clone the repository.
2. Install and configure Microsoft SQL Server.
3. Open SQL Server Management Studio (SSMS).
4. Download the CRM and ERP datasets and place them in their respective folders.
5. Configure the source file paths in the SQL loading scripts.
6. Execute the SQL scripts in the appropriate order: Bronze, Silver, and Gold.
7. Explore the final Gold Layer objects using SQL queries.

## Project Outcome

This project demonstrates the design and implementation of a structured SQL Server Data Warehouse that transforms raw CRM and ERP data into clean, standardized, integrated, and business-ready datasets.

It provides a foundation for analytical querying, business intelligence reporting, and data-driven decision-making.

---

**Project Focus:** Data Engineering | SQL | Data Warehousing | ETL | Data Modelling | Data Analytics
