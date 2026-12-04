# Retail Intelligence — Power BI Sales & Customer Analytics

An end-to-end Business Intelligence dashboard built in **Microsoft Power BI** analyzing **1,067,371 real-world transactions** from the [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) dataset (Dec 2009 – Dec 2011).

## Key Business Insights
* **Gross Revenue:** £20.81M across 42K+ orders and 6K+ customers.
* **Seasonality:** Strong Q4 holiday revenue surges in November–December across both 2010 and 2011.
* **Geographic Concentration:** United Kingdom drives the majority of order volume and sales, followed by key European markets (EIRE, Netherlands, Germany, France).
* **Returns & Cancellations:** Isolated ~£2M in cancelled order value from valid product sales.

## Project Structure
* PowerBI/ — Power BI Desktop file (.pbix) with Power Query ETL, Star Schema data model, and DAX measures.
* Screenshots/ — High-resolution previews of all 6 dashboard pages.
* Documentation/ — Project notes and data dictionary.

## Dashboard Pages
1. **Home** — Executive navigation hub & 2-year sales trajectory.
2. **Executive Overview** — Core KPIs (Total Sales, Orders, AOV, Customers, Cancellations) with country and date slicers.
3. **Product Analysis** — Top-performing merchandise (excluding non-product postage/accounting fees).
4. **Customer Analysis** — Top VIP/wholesale accounts and revenue distribution.
5. **Geographic Analysis** — Order volume vs. revenue across 38+ countries.
6. **Returns Analysis** — Valid sales vs. cancellations breakdown.
