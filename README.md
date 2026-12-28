# 03 Affart-Sales-Analytics

An interactive Power BI report exploring sales, profitability, shipping and customer purchasing patterns across four regions and 17 product subcategories.

**Technology generated the most sales and profit, while Office Supplies accounted for nearly 60% of units sold.** The report lets you explore how that split changes by region, customer segment and time period.

[Power BI report](./Affart_Sales_Project.pbix) · [Excel dataset](./cleaned_sales_data.xlsx) · [Getting started](#getting-started)

## Sales at a glance

The workbook contains 1,007 order lines from **4 January 2014 to 30 December 2017**, based on `Order Date`.

| Sales | Net profit | Net margin | Orders | Customers | Units |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1,122,111.83 | 393,700.51 | 35.09% | 488 | 366 | 3,838 |

### Which categories drove profit?

| Category | Sales | Net profit | Net margin | Units |
| :--- | ---: | ---: | ---: | ---: |
| Technology | 462,915.90 | 170,710.67 | 36.88% | 749 |
| Furniture | 350,229.84 | 113,917.38 | 32.53% | 792 |
| Office Supplies | 308,966.08 | 109,072.46 | 35.30% | 2,297 |

Furniture outsold Office Supplies by **41,264** but earned only **4,845** more in net profit. Its lower margin makes it a useful starting point for a subcategory review.

The **West** led regional sales at 341,157. The **South** had the lowest sales at 180,778 and the highest net margin at 38.52%.

## Explore the report

| Page | What to investigate |
| :--- | :--- |
| 01 · Executive Overview | Compare sales and profit across regions and product categories. |
| 02 · Sales Performance | Track monthly sales, order value, costs and average shipping duration by shipping mode. |
| 03 · Products Analysis | Drill into subcategories and individual products to compare volume, sales and profitability. |
| 04 · Customers Analysis | Explore customer segments, order history and average sales per customer. |

**Try this analysis** — Open Products Analysis, select Furniture and compare subcategories by sales and profit. Change the region to see whether the same subcategories drive the margin gap across markets.

## Getting started

1. Download the repository using **Code → Download ZIP** and extract both project files.
2. Open `Affart_Sales_Project.pbix` in Power BI Desktop on Windows.
3. Explore the saved report. To refresh from the local workbook, go to **File → Options and settings → Data source settings**. Select the Excel source, choose **Change Source** and browse to `cleaned_sales_data.xlsx`.
4. Select **Home → Refresh**. Clear report filters before comparing totals with the figures above.

## How the figures were calculated

The figures above use all rows in `Sheet1`. Sales, net profit and units are sums of `Total Sales Amount`, `Net Profit` and `Quantity`. Orders and customers count distinct values of `Order ID` and `Customer ID`, respectively.

Net margin divides total net profit by total sales within each group. Some report visuals sum individual `Profit Margin` values, so their percentages can differ from the weighted margins shown here. All amounts use the workbook’s original units and are rounded after aggregation.

> **Privacy** — The workbook and report include customer-level information. Remove identifying fields from both files before sharing publicly.
