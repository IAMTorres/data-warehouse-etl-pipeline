# Data Warehouse ETL Pipeline

An ETL (Extract, Transform, Load) pipeline built with **Pentaho Data Integration (PDI/Kettle)** to populate a Data Warehouse / Data Mart with dimensional and fact data.

## What it does

Extracts data from source systems, transforms and cleans it, then loads it into a star schema Data Mart following a dimensional modelling approach (Kimball methodology).

## Architecture

**Star Schema:**
- **Fact table** — core transactional data (`factos.ktr`)
- **Dimension tables:**
  - `dim_customers` — customer data
  - `dim_deliveryMethods` — delivery method types
  - `dim_packagetype` — package type classifications
  - `dim_date` — date dimension (auto-generated)

## ETL Jobs

| File | Type | Description |
|------|------|-------------|
| `job_load_dims.kjb` | Job | Orchestrates loading of all dimension tables |
| `job_load_data_mart.kjb` | Job | Orchestrates the full data mart load |
| `dim_customers.ktr` | Transformation | Extracts and loads customer dimension |
| `dim_deliveryMethods.ktr` | Transformation | Extracts and loads delivery methods dimension |
| `dim_packagetype.ktr` | Transformation | Extracts and loads package type dimension |
| `Load_DimDate.ktr` | Transformation | Generates and loads date dimension |
| `factos.ktr` | Transformation | Extracts and loads the fact table |

## Tech Stack

- **Pentaho Data Integration (PDI / Kettle)** — ETL engine
- **SQL** — data transformations and loading
- Dimensional modelling (Star Schema)
- ETL orchestration with Jobs and Transformations

## How to Run

1. Install [Pentaho Data Integration (Community Edition)](https://pentaho.com/pentaho-community-edition/)
2. Open Spoon (the PDI GUI)
3. Configure your database connection to match the source and target systems
4. Run `job_load_dims.kjb` first to load all dimensions
5. Run `job_load_data_mart.kjb` to load the fact table

## Concepts Demonstrated

- **ETL pipeline design** — separation of extraction, transformation and load steps
- **Dimensional modelling** — star schema with fact and dimension tables
- **Data quality** — transformations include data cleaning and validation steps
- **Job orchestration** — chaining multiple transformations into a single executable job
