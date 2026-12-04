# ✈️ Airport Data Engineering Project | Azure Data Factory
## 📌 Project Overview

This project implements an end-to-end Airport Data Engineering Pipeline using Azure Data Factory (ADF) and Azure Data Lake Storage (ADLS), following the Medallion Architecture (Bronze, Silver, and Gold layers).

The pipeline integrates data from multiple sources, including on-premises systems, GitHub REST APIs, and SQL databases. The ingested data is processed, cleaned, transformed, and aggregated to generate business-ready datasets for analytics and reporting.


<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/c8c05eb5-947d-4354-b82a-1d0b92472d94" />

## 🥉 Bronze Layer – Data Ingestion

The Bronze layer is responsible for ingesting raw data from multiple source systems, including on-premises data sources, GitHub REST APIs, and SQL databases. Azure Data Factory pipelines such as `API_Ingestion`, `onprem_ingestion`, and `SQLToDatalake` are used to extract and load data into Azure Data Lake Storage. A parent pipeline orchestrates the ingestion process, using activities such as Copy Data and REST API integration to transfer data from the respective sources. The ingested data is stored in its raw format in the Bronze container, serving as the foundation for further data processing and transformation in the Silver layer.

## 🥈 Silver Layer – Data Transformation

The Silver layer focuses on cleaning, standardizing, and transforming raw data ingested into the Bronze layer using Azure Data Factory Mapping Data Flows. The data is processed to create structured dimension and fact datasets, including `DimAirline`, `DimFlight`, `DimPassenger`, `DimAirport`, and `FactBookings`. Various transformation activities such as Select, Derived Column, Filter, Cast, and Alter Row are implemented to handle null values, standardize column names, derive new columns, and maintain data consistency. **Upsert operations** are implemented to insert new records and update existing records based on matching keys, ensuring the Silver layer contains the latest data. The transformed datasets are stored in Azure Data Lake Storage Gen2 using Delta Lake format, making them ready for further business-level processing and analytics in the Gold layer.

## 🥇 Gold Layer – Data Serving

The Gold layer focuses on preparing business-ready datasets by performing aggregations, joins, and ranking operations on the transformed Silver-layer data using Azure Data Factory Mapping Data Flows. Fact and dimension datasets, such as `FactBookings`, `DimFlight`, and `DimAirline`, are joined to generate meaningful business insights. Aggregation and Ranking transformations are applied to identify the top five flights and top five airlines based on booking metrics. Filter transformations are used to retrieve the top-performing records, and the final results are stored in the Gold container of Azure Data Lake Storage. These curated datasets can be used for business analytics, reporting, and visualization.

## 🛠️ Technologies Used

- **Azure Data Factory (ADF):** Used for data ingestion, pipeline orchestration, and data transformation using Mapping Data Flows.
- **Azure Data Lake Storage Gen2 (ADLS):** Used to store raw, transformed, and business-ready datasets across Bronze, Silver, and Gold layers.
- **Azure SQL Database:** Used as a relational data source to provide structured airport data for ingestion.
- **Delta Lake:** Used as the storage format for Silver-layer datasets, supporting Upsert operations to insert new records and update existing records.
- **GitHub REST API:** Used to fetch external data from GitHub repositories through REST API integration.
- **GitHub:** Used for source code management, version control, and Azure Data Factory project integration.

## 📂 Project Structure

Airport-Data-Engineering/
│
├── factory/
│   └── Azure Data Factory resources
│
├── pipeline/
│   ├── API_Ingestion
│   ├── onprem_ingestion
│   ├── SQLToDatalake
│   ├── parent Pipeline
│   ├── silverlayer
│   └── GoldLayer
│
├── dataflow/
│   ├── Silver Layer Transformations
│   └── Gold Layer Transformations
│
├── README.md
└── .gitignore

## 🎯 Project Objectives

Build an end-to-end Azure Data Engineering solution.

Integrate data from multiple heterogeneous sources.

Implement Medallion Architecture.

Perform data cleansing and transformation.

Develop dimension and fact datasets.

Generate business-level aggregations and rankings.

Prepare analytics-ready datasets in the Gold layer.

## 🚀 Future Enhancements

Implement incremental data loading.

Introduce metadata-driven and reusable ingestion pipelines.

Implement pipeline monitoring and error handling.

Integrate Azure Key Vault for secure credential management.

Connect Gold-layer datasets to Power BI.

Implement CI/CD deployment for Azure Data Factory.

## Author: Bharat Korlahalli

## Project: Airport Data Engineering using Azure Data Factory

## Focus: Azure Data Engineering | ETL | Medallion Architecture | Data Transformation
