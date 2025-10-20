# Power BI Services Dashboard
[link]()

### Measures
# 📊 Power BI Measure Tracker

| Table | Measure | Formula | Description / Notes |
|--------|----------|----------|----------------------|
| l2_sales_long | **Weekly Sales Z Score** | ```DAX<br>VAR ThisWeekSales = [Total Sales]<br>VAR MeanAllSel = AVERAGEX(ALL(dim_calendar[wm_yr_wk]), CALCULATE([Total Sales]))<br>VAR StdAllSel = STDEVX.P(ALL(dim_calendar[wm_yr_wk]), CALCULATE([Total Sales]))<br>RETURN DIVIDE(ThisWeekSales - MeanAllSel, StdAllSel)``` | Standardizes each week’s sales relative to the mean and standard deviation across all weeks. Useful for identifying unusual spikes or dips. |
| l2_sales_long | **Weekly Sales StdDev (AllSelected)** | ```DAX<br>VAR DatesInScope = ALLSELECTED(dim_calendar[wm_yr_wk])<br>RETURN STDEVX.P(DatesInScope, CALCULATE([Total Sales]))``` | Standard deviation of weekly sales based on selected dates. |
| l2_sales_long | **Weekly Sales Mean (AllSelected)** | ```DAX<br>VAR DatesInScope = ALLSELECTED(dim_calendar[wm_yr_wk])<br>RETURN AVERAGEX(DatesInScope, CALCULATE([Total Sales]))``` | Average weekly sales based on selected date range. |
| l2_sales_long | **Total Sales $** | `SUM(l2_sales_long[sales_value])` | Total revenue in dollars. |
| l2_sales_long | **Total Sales** | `SUM(l2_sales_long[sales])` | Total quantity of units sold. |
| l2_sales_long | **Sales YoY%** | ```DAX<br>VAR PrevYear = CALCULATE([Total Sales], DATEADD('dim_calendar'[Date], -1, YEAR))<br>RETURN DIVIDE([Total Sales] - PrevYear, PrevYear)``` | Year-over-year growth rate in total sales (units). |
| l2_sales_long | **Sales StdDev** | `STDEV.P(l2_sales_long[sales_value])` | Standard deviation of sales values. |
| l2_sales_long | **Sales CoV** | `DIVIDE([Sales StdDev], [Average Daily Sales $])` | Coefficient of variation — measures volatility (std dev ÷ mean). |
| l2_sales_long | **Sales $ YoY%** | ```DAX<br>VAR PrevYear = CALCULATE([Total Sales $], DATEADD('dim_calendar'[Date], -1, YEAR))<br>RETURN DIVIDE([Total Sales $] - PrevYear, PrevYear)``` | Year-over-year growth rate in dollar sales. |
| l2_sales_long | **Row Count** | `COUNTROWS(l2_sales_long)` | Number of transaction rows in dataset. |
| l2_sales_long | **Product Sales Share %** | `DIVIDE([Total Sales], CALCULATE([Total Sales], ALL(dim_product)))` | Percentage of total sales contributed by a specific product. |
| l2_sales_long | **High Variability Stores** | `TOPN(10, [Sales CoV], DESC)` | Top 10 stores with highest sales variability. |
| l2_sales_long | **Distinct Products Sold** | `DISTINCTCOUNT(dim_product[item_id])` | Number of unique products sold. |
| l2_sales_long | **Daily Sales Z Score** | ```DAX<br>VAR ThisDaySales = [Total Sales]<br>VAR MeanAllSel = [Daily Sales Mean (AllSelected)]<br>VAR StdAllSel = [Daily Sales StdDev (AllSelected)]<br>RETURN DIVIDE(ThisDaySales - MeanAllSel, StdAllSel)``` | Standardized daily sales to identify outliers by day. |
| l2_sales_long | **Daily Sales StdDev (AllSelected)** | ```DAX<br>VAR DatesInScope = ALLSELECTED(dim_calendar[date])<br>RETURN STDEVX.P(DatesInScope, CALCULATE([Total Sales]))``` | Daily-level standard deviation for selected dates. |
| l2_sales_long | **Daily Sales Mean (AllSelected)** | ```DAX<br>VAR DatesInScope = ALLSELECTED(dim_calendar[date])<br>RETURN AVERAGEX(DatesInScope, CALCULATE([Total Sales]))``` | Daily-level average sales for selected dates. |
| l2_sales_long | **Avg Sales $** | `AVERAGE(l2_sales_long[sales_value])` | Mean sale value per transaction. |
| l2_sales_long | **Average Selling Price** | `DIVIDE([Total Sales $], [Total Sales])` | Average selling price across all transactions. |
| l2_sales_long | **Average Daily Sales $** | ```DAX<br>DIVIDE([Total Sales], DISTINCTCOUNT(dim_calendar[date]))``` | Average daily sales across all dates. |
| l2_sales_long | **ASP YoY%** | ```DAX<br>VAR PrevYear = CALCULATE([Average Selling Price], DATEADD('dim_calendar'[Date], -1, YEAR))<br>RETURN DIVIDE([Average Selling Price] - PrevYear, PrevYear)``` | Year-over-year growth rate in average selling price. |
| dim_calendar | **Total Sales with YoY** | ```DAX<br>VAR Curr = FORMAT([Total Sales], "$0.0,,,M")<br>VAR YoY = [Sales $ YoY%]<br>VAR Symbol = IF(YoY >= 0, "▲", "▼")<br>VAR YoYText = FORMAT(ABS(YoY), "0.0%")<br>RETURN Curr & " " & Symbol & " " & YoYText``` | Returns formatted text with total sales and direction of YoY change (▲/▼). |
