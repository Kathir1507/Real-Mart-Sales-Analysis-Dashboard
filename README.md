# Real Mart Sales Analysis Dashboard

An interactive Power BI dashboard designed to track, analyze, and visualize retail sales performance, order volume, customer payment behavior, and regional demand for Real Mart. Built by Prathish Deivendiran, this project covers the complete business intelligence workflow—from raw data preparation and DAX modeling to cloud deployment and stakeholder collaboration.



## Key Performance Indicators (KPIs)

The executive summary banner tracks four core business metrics across the dataset:

* **Total Sales:** $83.51M
* **Total Orders (Order ID Count):** 28.76K
* **Net Quantity Sold:** 39K units
* **Total Returns:** 317 units

## Dashboard Visuals and Analytical Breakdown

* **Sales by Category (Donut Chart):** Evaluates revenue distribution across the three primary product lines:
  * **Clothing:** $52.83M (63.27%)
  * **Electronics:** $17.41M (20.85%)
  * **Furniture:** $13.25M (15.88%)
* **Monthly Sales Trend (Line and Column Chart):** Tracks total sales from January through December to highlight seasonal peaks and month-over-month revenue performance.
* **Sales by Sub-Category (Bar Chart):** Ranks individual product sub-categories by revenue contribution, led by **Saree** ($11.48M / 13.76%), followed by **Stole**, **Handkerchief**, **Phones**, **Electronic Games**, **Bookcases**, **Accessories** ($4.45M / 5.33%), **Printers** ($4.30M / 5.15%), and **Chairs**.
* **Orders by Payment Mode (Stacked Bar Chart):** Compares order volume across **Cash on Delivery (COD)**, **Credit/Debit Card**, **UPI**, and **EMI**, segmented by product category.
* **Orders by State (Geospatial Map):** Visualizes geographic order concentration across Indian states, including Maharashtra, Rajasthan, Madhya Pradesh, Gujarat, Uttar Pradesh, Punjab, Delhi, West Bengal, Bihar, Andhra Pradesh, Haryana, and Nagaland.

## Interactive Filters and Report Formatting

* **Category Slicer:** Isolates metrics dynamically for *Clothing*, *Electronics*, or *Furniture*.
* **State Slicer:** Enables regional filtering across individual states or the full national dataset.
* **Visual Styling:** Structured with KPI cards, interactive slicers, and custom background formatting to keep the report clean and intuitive for stakeholders.

## Data Preparation and Modeling

* **Data Integration:** Connected and imported raw source data files to establish a unified dataset for comprehensive sales reporting.
* **Data Cleaning:** Standardized data formats, resolved inconsistencies, and filtered out anomalies to ensure reliable metrics.
* **Tables, Relations, and DAX:** Built structured table relationships and wrote custom DAX measures in Power Query Editor to support dynamic KPI tracking and granular analysis.

## Deployment, Collaboration, and Export Capabilities

* **Power BI Service:** Published the report to the cloud via Power BI Service for centralized, cross-device access.
* **Live Dashboard Pinning and Automated Refresh:** Pinned key visuals to a live dashboard and configured automatic data refreshes so metrics stay current without manual intervention.
* **Engagement and Collaboration Tools:** Leveraged built-in chat, comment, share, and subscription features to streamline team discussions and automated report delivery.
* **Export Options:** Enabled seamless exporting to PowerPoint (PPT), PDF, and PBIX formats for offline presentations and executive distribution.

## Included Resources

* **Practice Datasets:** The raw source data files are included in this repository for anyone looking to replicate the dashboard, inspect the data model, or practice Power BI development.

## Getting Started

