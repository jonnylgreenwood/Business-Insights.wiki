## [Interactive Dashboard on Power BI Service](https://app.powerbi.com/view?r=eyJrIjoiNDc2MDVjNDUtMWVjZC00NTE3LWFhNDQtN2RlMjFlNGE2OGM4IiwidCI6IjczYTViZmNkLTE5OGMtNGE3MS05NjhiLWJiYTY5NGI1ZGM5ZSJ9)

## [PDF Version](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/Power%20Bi/m5_forecasting_accuracy%20(1).pdf)

[![Walmart Dashboard PDF Preview](https://raw.githubusercontent.com/jonnylgreenwood/Forecast-Accuracy-Analysis/refs/heads/main/Power%20Bi/m5_forecasting_accuracy.png)](https://github.com/jonnylgreenwood/Forecast-Accuracy-Analysis/blob/main/Power%20Bi/m5_forecasting_accuracy%20(1).pdf)

### Measures

| Table | Measure | Formula (DAX) | Description / Notes |
|--------|----------|---------------|----------------------|
| l2_sales_long | **Weekly Sales Z Score** | VAR ThisWeekSales = [Total Sales]  •  VAR MeanAllSel = AVERAGEX(ALL(dim_calendar[wm_yr_wk]), CALCULATE([Total Sales]))  •  VAR StdAllSel = STDEVX.P(ALL(dim_calendar[wm_yr_wk]), CALCULATE([Total Sales]))  •  RETURN DIVIDE(ThisWeekSales - MeanAllSel, StdAllSel) | Standardizes each week’s sales relative to mean & standard deviation across all weeks — highlights unusually high/low weeks. |
| l2_sales_long | **Weekly Sales StdDev (AllSelected)** | VAR DatesInScope = ALLSELECTED(dim_calendar[wm_yr_wk])  •  RETURN STDEVX.P(DatesInScope, CALCULATE([Total Sales])) | Standard deviation of weekly sales based on selected dates. |
| l2_sales_long | **Weekly Sales Mean (AllSelected)** | VAR DatesInScope = ALLSELECTED(dim_calendar[wm_yr_wk])  •  RETURN AVERAGEX(DatesInScope, CALCULATE([Total Sales])) | Average weekly sales across selected dates. |
| l2_sales_long | **Total Sales $** | SUM(l2_sales_long[sales_value]) | Total revenue in dollars. |
| l2_sales_long | **Total Sales** | SUM(l2_sales_long[sales]) | Total quantity of units sold. |
| l2_sales_long | **Sales YoY%** | VAR PrevYear = CALCULATE([Total Sales], DATEADD('dim_calendar'[Date], -1, YEAR))  •  RETURN DIVIDE([Total Sales] - PrevYear, PrevYear) | Year-over-year growth in sales quantity. |
| l2_sales_long | **Sales StdDev** | STDEV.P(l2_sales_long[sales_value]) | Standard deviation of total sales values. |
| l2_sales_long | **Sales CoV** | DIVIDE([Sales StdDev], [Average Daily Sales $]) | Coefficient of Variation (volatility measure). |
| l2_sales_long | **Sales $ YoY%** | VAR PrevYear = CALCULATE([Total Sales $], DATEADD('dim_calendar'[Date], -1, YEAR))  •  RETURN DIVIDE([Total Sales $] - PrevYear, PrevYear) | Year-over-year growth rate in dollar sales. |
| l2_sales_long | **Row Count** | COUNTROWS(l2_sales_long) | Number of transaction rows. |
| l2_sales_long | **Product Sales Share %** | DIVIDE([Total Sales], CALCULATE([Total Sales], ALL(dim_product))) | % of total sales from each product. |
| l2_sales_long | **High Variability Stores** | TOPN(10, [Sales CoV], DESC) | Top 10 stores with highest sales volatility. |
| l2_sales_long | **Distinct Products Sold** | DISTINCTCOUNT(dim_product[item_id]) | Unique product count sold. |
| l2_sales_long | **Daily Sales Z Score** | VAR ThisDaySales = [Total Sales]  •  VAR MeanAllSel = [Daily Sales Mean (AllSelected)]  •  VAR StdAllSel = [Daily Sales StdDev (AllSelected)]  •  RETURN DIVIDE(ThisDaySales - MeanAllSel, StdAllSel) | Standardized daily sales used to detect outlier days. |
| l2_sales_long | **Daily Sales StdDev (AllSelected)** | VAR DatesInScope = ALLSELECTED(dim_calendar[date])  •  RETURN STDEVX.P(DatesInScope, CALCULATE([Total Sales])) | Daily-level standard deviation for selected dates. |
| l2_sales_long | **Daily Sales Mean (AllSelected)** | VAR DatesInScope = ALLSELECTED(dim_calendar[date])  •  RETURN AVERAGEX(DatesInScope, CALCULATE([Total Sales])) | Daily-level average sales for selected dates. |
| l2_sales_long | **Avg Sales $** | AVERAGE(l2_sales_long[sales_value]) | Mean sale value per transaction. |
| l2_sales_long | **Average Selling Price** | DIVIDE([Total Sales $], [Total Sales]) | Average selling price across all transactions. |
| l2_sales_long | **Average Daily Sales $** | DIVIDE([Total Sales], DISTINCTCOUNT(dim_calendar[date])) | Average daily sales across the calendar. |
| l2_sales_long | **ASP YoY%** | VAR PrevYear = CALCULATE([Average Selling Price], DATEADD('dim_calendar'[Date], -1, YEAR))  •  RETURN DIVIDE([Average Selling Price] - PrevYear, PrevYear) | YoY growth in average selling price. |
| dim_calendar | **Total Sales with YoY** | VAR Curr = FORMAT([Total Sales], "$0.0,,,M")  •  VAR YoY = [Sales $ YoY%]  •  VAR Symbol = IF(YoY >= 0, "▲", "▼")  •  VAR YoYText = FORMAT(ABS(YoY), "0.0%")  •  RETURN Curr & " " & Symbol & " " & YoYText | Returns formatted text showing total sales and YoY change direction (▲/▼). |
