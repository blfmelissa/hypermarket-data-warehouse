# Retail Sales Analytics: End-to-End BI Project

![Power BI Dashboard Screenshot](screenshots/dashboard_summary.png)

## Project Overview
This project demonstrates a complete Business Intelligence solution for a retail hypermarket. It covers the entire data pipeline from **ETL** to **Data Modeling** and **Advanced Visualization**.

The goal was to transform raw Excel transaction data into a robust decision-making tool that analyzes sales performance, profit margins, customer behavior, and product contribution (Pareto).

## Architecture & Tech Stack

* **ETL Tool:** Pentaho Data Integration (PDI / Kettle)
* **Visualization:** Microsoft Power BI
* **Languages:** DAX (Data Analysis Expressions), M (Power Query), SQL
* **Data Modeling:** Star Schema (FactSales surrounded by Dimensions: Product, Customer, Store, Time)

## Repository Structure

The project is organized as follows:

```text
hypermarket-data-warehouse/
├── ETL/                 # Pentaho Jobs (.kjb) and Transformations (.ktr)
├── powerbi/             # The final Power BI Report file (.pbix)
├── sources/             # Raw source data (Excel files)
├── screenshots/         
└── README.md    
```        

## Installation & Configuration

### 1. Prerequisites
* **Pentaho Data Integration (Spoon)** : To run the ETL process.
* **Power BI Desktop** : To view and interact with the report.

### 2. ETL Configuration (Environment Variables)
To successfully run the ETL jobs, you must configure the `kettle.properties` file to point to your local directories.

**Step A: Open the configuration file**
* **Windows** : `C:\Users\<votre_user>\.kettle\kettle.properties`
* **Mac/Linux** : `~/.kettle/kettle.properties`

**Step B: Add the environment variables**
Append the following lines to the file, replacing the paths with the actual location where you cloned this repository:

```properties
SOURCES=C:/Path/To/Repo/sources
TACHES=C:/Path/To/Repo/ETL/jobs
TRANSFORMATIONS=C:/Path/To/Repo/ETL/transformations
```

> **Note: You must restart Pentaho (Spoon) for these changes to take effect.**

## Key Features & Analysis

The Power BI report is structured into several analytical pages, utilizing advanced techniques:

### 1. Data Preparation & Modeling
* **Star Schema:** Optimized for performance with `FactSales` and Dimensions (Client, Product, Point of Sale).
* **Dynamic Calendar:** Generated using **M language** with automated public holiday fetching via Web Scraping.
* **Relationship Management:** Usage of `USERELATIONSHIP` in DAX to handle both *Order Date* and *Shipping Date* analyses.

### 2. Financial Indicators (Synthesis)
![Power BI Dashboard Screenshot](screenshots/financial_indicators.png)
* **KPIs:** Global view of Revenue, Profit, and volume.
* **YoY Analysis:** Comparison of current performance vs. Year-1 using `SAMEPERIODLASTYEAR`.
* **Gauges:** Visualization of Orders vs. Invoices ratio.

### 3. Product Analysis (Pareto/ABC)
![Power BI Dashboard Screenshot](screenshots/product_analysis.png)
* Implementation of the **80/20 Rule (Pareto Principle)** using DAX.
* **ABC Classification:** Dynamic segmentation of products based on their contribution to global turnover:
    * **A:** Top 80% of revenue.
    * **B:** Next 15%.
    * **C:** Bottom 5%.

### 4. Customer Intelligence
![Power BI Dashboard Screenshot](screenshots/customer_intelligence.png)
* **Clustering:** Machine learning-powered clustering (scatter plot) to categorize clients based on *Total Quantity* vs. *Total Profit*.
* **Segmentation:** Identification of "High Value," "Average," and "Low Activity" customers.

### 5. Geographic Analysis
![Power BI Dashboard Screenshot](screenshots/geographic_analysis.png)
* **Interactive maps** showing sales distribution by Country, Region, and City.
* **Custom hierarchy** navigation and drill-down features.

## How to Run

1.  **Run ETL:** Open `JOB_GLOBAL.kjb` in Pentaho and execute to process the Excel files from the `sources` folder.
2.  **Open Report:** Open `powerbi/Projet_Hypermarche.pbix`.
3.  **Refresh:** Click "Refresh" in Power BI to load the data processed by the ETL (ensure connection strings point to your local output).

---
*This project was realized as part of the M2 BI & Analytics Case Study.*