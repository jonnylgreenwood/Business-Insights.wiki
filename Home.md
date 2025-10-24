[Get in touch here](https://linktr.ee/greenwoodanalytics)

# Welcome to the Business Insights Wiki

## 🎯 Objectives  

This project was designed with a **business lens**. I not only wanted to test my technical capability, but show how structured data design enables *actionable insight*.  
The goal was to build a framework that makes it easy to pull meaningful conclusions from **sales analysis**, **forecast performance**, and **data quality validation,** as well as allowing myself to experiment with techniques such as statistical analysis in SQL and more data science-orientated approaches.

Alongside the technical build, I aimed to answer a few key questions a hiring manager or stakeholder might ask:  

- **What business problem does this solve, and why does it matter?**  
  Many analytics teams struggle with disconnected datasets, inconsistent logic, and slow analysis cycles.  
  This project simulates how a structured data model can align sales, forecast, and data quality views all within a single process.

- **How does the pipeline enable valuable, actionable insights?**  
  By separating raw, standardised, and curated data (L0 → L2), each layer has a clear function:  
  - L0 preserves data integrity.  
  - L1 creates consistency across sources.  
  - L2 empowers analysts to explore bias, accuracy, and sales trends without touching source logic.  

- **What business value does this create?**  
  The result is a unified dataset that supports faster decision-making. For example, identifying underperforming product lines, quantifying forecast bias, or flagging data quality issues before they affect reporting.  

- **How does this reflect professional readiness?**  
  Every step follows practices used in real teams: documented transformations, naming conventions, reusable SQL patterns, and transparent lineage.  
  It’s designed so another analyst could onboard quickly and trust the process end-to-end.  

I used the publicly available **[Walmart M5 Forecasting – Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data)** dataset, chosen for its realistic retail structure and multi-hierarchy forecasting challenges.  

---

## ⚙️ Data Pipeline  

A fully traceable and repeatable ETL structure designed for scale.  

| Layer | Purpose | Key Features |
|--------|----------|--------------|
| **L0: Raw Data Ingestion** | Store unaltered source data to preserve lineage | DuckDB / Parquet architecture |
| **L1: Standardisation & Reshaping** | Clean, normalise, and model for consistency | Joins, transformations, and type harmonisation |
| **L2: Curated Data** | Optimised for reporting and scenario analysis | Calculated fields, MAPE/Bias logic, and business metrics |

Each layer has a defined role, making the model resilient to change. For example, if additional stores become available VIA a different data source, then this would be ingested as-is into L0, normalised and pushed into combined tables in L1, and ready for the existing curations in L2.

---

## 📊 Dashboarding & Analysis  

Developed a **Power BI dashboard** offering layered insights for different user groups:  

- **Executive Views:** high-level summaries of sales and forecast accuracy  
- **Analyst Views:** root-cause analysis, bias tracking, and validation logic  
- **Data Quality Views:** checks against “known truths” — the *red-faced test*  

All visuals were built following **Power BI best practices**:  
- Star schema modelling  
- One-to-many relationships  
- Surrogate keys  
- Calendar table for time intelligence  
- Clean UX, consistent formatting, and transparent logic  

---

## 🧠 Skills & Tools  

**SQL** – CTEs, JOINs, UNPIVOT, window functions, temp tables, views, aggregates, CASE logic, etc.  
**Python** – pandas, numpy, duckdb, pyarrow, fastparquet, pathlib  
**Power BI** – DAX, M-code, service integration  
**Alteryx**, **Excel**, **Statistical Analysis**

---

## ⚖️ Guiding Principles  

- Keep everything **documented, traceable, and repeatable**  
- Design for **scale and professional structure**  
- Manage independently end-to-end  
- And most importantly — **enjoy the process**

---

## 💬 Why Build It This Way?  

People sometimes ask why I went for a layered setup when it looks more complex than necessary.  
The answer is **scalability and maintainability**.  

As dashboards evolve and new data sources get added, layered architecture keeps everything transparent —  
changes in logic don’t break the whole model, and anyone can follow the flow from raw data to final insight.  

---

## 🧭 Navigation  

Use the sidebar to explore detailed pages:  
-

---

*Last updated: October 2025*  

# Power BI Reporting
## [Interactive Dashboard on Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiOGNiYzk1MDItMWUwMS00MDhkLWIzOWItNzE0ZDNmNjkzZDZkIiwidCI6IjczYTViZmNkLTE5OGMtNGE3MS05NjhiLWJiYTY5NGI1ZGM5ZSJ9)
Sales granularity (date_key, store_key, item_key)
## Commentary
### Sales Overview
![Sales Overview](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2021.07.52.png)
* Exec view - Overview of sales, split by store and category, performance year over year
### Product Sales Overview
![Product Sales Overview](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.47.36.png)
* Exec view - Top performing products, average selling price trends
  * Note - Q&A IS supported on the desktop version, allowing questions to be answered in natural language
### Store Sales Overview
![Store Sales Overview](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2021.08.18.png)
* Exec view - Top performing stores, average selling price trends and further detail
### Sales vs Target
![Sales vs Target](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.47.50.png)
* Exex / Analyst view - BIAS, common periods can be selected on the fly.
  * Observation - Clicking on CA_1 shows demand consistently overconsumes against the forecast, due to higher CY growth than anticipated
    * Suggestion to root cause growth (increased store capacity, changes in area etc) and adjust forecast accordingly (is it a STAT adjustment or a MARKET INTELLIGENCE adjustment?)
### Forecast Sim
![Forecast Sim](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.47.54.png)
* Analyst view - How do different forecast simulations track against demand? What is the BIAS, BIAS % and MAPE generated? What happens to these forecasts further out? Is that reliable for logistics, manufacturing etc
### Sales Volatility
![Sales Volatility](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.47.58.png)
* Analyst view - What products are the most volatile and fluctuate the most from the average? Clicking on these will show unusual ordering in Sales by Week (possible stockouts, seasonal products, alternative product etc). What weeks have a z-score > 2? (Hint, it's Christmas)
### e2e DQ Checks
![e2e DQ Checks](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/Screenshot%202025-10-22%20at%2020.48.01.png)
* Data technician view - Does the data ingested match the data outgested(?). The comparison is truth_value = actual_value, by test, column, table and location. NOTE: FAILs are left in for demo purposes.
### Model View
![Model View](https://raw.githubusercontent.com/jonnylgreenwood/Business-Insights/refs/heads/main/Power%20Bi/Screenshot%202025-10-24%20at%2012.03.59.png)
* Star schema / fact & dimension tables (dq results not linked to data model)
* Measures are in a dedicated measure table and grouped into folders
* Hierarchies added
* Helper columns hidden
### Desktop View
![Desktop View](https://raw.githubusercontent.com/jonnylgreenwood/Business-Insights/refs/heads/main/Power%20Bi/Screenshot%202025-10-24%20at%2012.04.15.png)
* Clear, consistent, and intuitive dashboards - key takeaways for an exec style view
* Minimal visuals, laid out clearly
* DAX expression - time intelligence functions, optimised (Eg divide function)
