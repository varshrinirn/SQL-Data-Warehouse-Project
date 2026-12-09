# **GENERAL PRINCIPLES**

- **Naming Conventions:** Use snake_case, with lowercase letters and underscores (`_`) to separate words.
- **Language:** Use English for all database object names.
- **Avoid Reserved Words:** Do not use SQL reserved keywords as database object names.

---

# **TABLE NAMING CONVENTIONS**

## **1. Bronze Layer Rules**

- All table names must begin with the source system name.
- Table names must retain their original names from the source systems without renaming.
- Follow the naming pattern:

  **`<sourcesystem>_<entity>`**

  - `<sourcesystem>`: Name of the source system (e.g., `crm`, `erp`).
  - `<entity>`: Exact table name from the source system.

**Example:**
- `crm_customer_info` – Stores customer information from the CRM system.

## **2. Silver Layer Rules**

- All table names must begin with the source system name.
- Table names must retain their original names from the source systems without renaming.
- Follow the naming pattern:

  **`<sourcesystem>_<entity>`**

  - `<sourcesystem>`: Name of the source system (e.g., `crm`, `erp`).
  - `<entity>`: Exact table name from the source system.

**Example:**
- `crm_customer_info` – Stores cleaned and standardized customer information from the CRM system.

## **3. Gold Layer Rules**

- All table names must use meaningful, business-oriented names.
- Table names must begin with a category prefix.
- Follow the naming pattern:

  **`<category>_<entity>`**

  - `<category>`: Represents the role of the table, such as `dim` (dimension) or `fact` (fact table).
  - `<entity>`: Descriptive name of the table aligned with the business domain (e.g., `customers`, `products`, `sales`).

**Examples:**
- `dim_customers` – Dimension table containing customer information.
- `fact_sales` – Fact table containing sales transaction details.

### **Glossary of Category Patterns**

| Pattern | Meaning | Examples |
|---|---|---|
| `dim_` | Dimension table | `dim_customer`, `dim_product` |
| `fact_` | Fact table | `fact_sales` |
| `report_` | Report table | `report_customers`, `report_sales_monthly` |

---

# **COLUMN NAMING CONVENTIONS**

## **1. Surrogate Keys**

- All primary keys in dimension tables must use the suffix `_key`.
- Follow the naming pattern:

  **`<table_name>_key`**

  - `<table_name>`: Refers to the name of the table or entity to which the key belongs.
  - `_key`: Indicates that the column is a surrogate key.

**Example:**
- `customer_key` – Surrogate primary key in the `dim_customers` table.

## **2. Technical Columns**

- All technical columns must begin with the prefix `dwh_`, followed by a descriptive name indicating the column's purpose.
- Follow the naming pattern:

  **`dwh_<column_name>`**

  - `dwh`: Prefix exclusively used for system-generated metadata.
  - `<column_name>`: Describes the purpose of the technical column.

**Example:**
- `dwh_create_date` – System-generated column used to store the date when the record was loaded into the data warehouse.

---

# **STORED PROCEDURE NAMING CONVENTIONS**

- All stored procedures used for loading data must follow the naming pattern:

  **`load_<layer>`**

  - `<layer>`: Represents the data warehouse layer being loaded, such as `bronze`, `silver`, or `gold`.

### **Examples**

- `load_bronze` – Stored procedure responsible for loading data into the Bronze layer.
- `load_silver` – Stored procedure responsible for loading data into the Silver layer.
- `load_gold` – Stored procedure responsible for loading data into the Gold layer.
