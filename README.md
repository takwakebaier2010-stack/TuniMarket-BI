# TuniMarket — Business Intelligence Project

**Institut Supérieur de Gestion de Tunis (ISGT)**  
**3rd-year LNBIS / Business Information Systems — 2026/2027**

## Overview

TuniMarket is an academic Business Intelligence project focused on omnichannel retail performance. It demonstrates the design of a dimensional data warehouse, data preparation with Power Query, DAX measures, and an interactive Power BI report.

The case study covers three decision areas:
- Commercial performance and profitability
- Logistics efficiency and delivery performance
- Customer satisfaction and purchasing behaviour

## Data model

The project uses a **star schema** with one sales fact table (`Fait_Ventes`) and seven dimensions:
- `Dim_Produit`
- `Dim_Client`
- `Dim_Date`
- `Dim_Canal`
- `Dim_Transporteur`
- `Dim_Statut`
- `Dim_Motif`

**Grain:** one row per order line.

The accompanying report documents the business requirements, dimensional model, data dictionary, ETL steps, DAX measures, dashboard analysis, limitations and future improvements.

## Main deliverables

| Path | Description |
|---|---|
| `01_Dataset/TuniMarket_Ventes.xlsx` | Synthetic sales dataset |
| `02_PowerBI/TuniMarket_Dashboard.pbix` | Power BI dashboard |
| `03_Rapport/Rapport_TuniMarket_BI.docx` | Project report |

## Key analytics

The report includes measures such as:
- Net sales and total cost
- Gross margin and margin rate
- Number of orders and average basket
- Return rate
- Average delivery time
- Average customer rating

The dashboard is organized around five analytical pages covering commercial, customer and logistics insights.

## Tools

- Microsoft Power BI Desktop
- Power Query (ETL)
- DAX
- Microsoft Excel

## Data note

The dataset is **synthetic** and generated for academic analysis. The trends and correlations in the report illustrate the BI workflow; they should not be interpreted as real market statistics.

## How to explore

1. Download and open `02_PowerBI/TuniMarket_Dashboard.pbix` with Power BI Desktop.
2. If Power BI requests a data source, point it to the supplied Excel dataset in `01_Dataset/`.
3. Read `03_Rapport/Rapport_TuniMarket_BI.docx` for the model design, transformations, measures and interpretation.

## Academic project

This repository contains coursework developed as a student team project. Team contribution details should be added by the authors before publication if required.

## Contributors

Academic group project developed by:
- Takwa Kbaier
- Eya Feki
- Fatma Ben Hamouda

