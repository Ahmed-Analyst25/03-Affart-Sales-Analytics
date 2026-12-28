<div align="center">

<img src="affart-hero.gif" width="100%" alt="Affart Sales Intelligence: 1.12 million sales, 393.70 thousand net profit, 35.09 percent weighted net margin and actual category sales."/>

![Power BI](https://img.shields.io/badge/Power%20BI-Report%20Design-F2C811?style=for-the-badge&logo=powerbi&logoColor=171717)
![Excel](https://img.shields.io/badge/Excel-Analysis%20Source-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Analytics](https://img.shields.io/badge/Sales%20Analytics-4%20Report%20Pages-2363EC?style=for-the-badge)

**See where growth meets margin.**

An interactive sales analytics case study across four regions and 17 product subcategories.

[Insights](#01--analysis-highlights) · [Report experience](#02--report-experience) · [Methodology](#03--data-and-methodology) · [Getting started](#04--getting-started)

[**Open the Power BI report**](./Affart_Sales_Project.pbix) &nbsp; | &nbsp; [**Excel dataset**](./cleaned_sales_data.xlsx)

</div>

---

## 01 / Analysis highlights

Which product categories drive sales and profit? Where does volume differ from profitability, and which customer segments contribute the most?

<img src="affart-insight-tour.gif" width="100%" alt="Animated insight tour covering regional sales and net margin, annual sales derived from Order Date, product leaders and aggregate customer segment sales."/>

The animations use aggregate figures independently recalculated from the workbook. They are documentation graphics, not Power BI screenshots.

**Technology generated the most sales and profit, while Office Supplies accounted for 59.85% of units sold.** The report lets you explore how that split changes by region, customer segment and time period.

### Sales at a glance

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

The **West** led regional sales at 341,156.92. The **South** had the lowest sales at 180,778.22 and the highest weighted net margin at 38.52%.

### Sales by actual order year

| Year | Sales |
| :--- | ---: |
| 2014 | 323,177.92 |
| 2015 | 261,186.19 |
| 2016 | 286,503.79 |
| 2017 | 251,243.93 |

The year is derived from Order Date, not from the workbook's separate Year field.

### Sales by customer segment

| Segment | Sales |
| :--- | ---: |
| Consumer | 597,162.23 |
| Corporate | 305,427.90 |
| Home Office | 219,521.70 |

The segment totals reconcile to overall sales. Only aggregate figures are illustrated; no customer names, identifiers or individual purchase records appear in the new visuals.

## 02 / Report experience

The PBIX metadata confirms four report pages, with buttons for navigation and analytical visuals. The report includes cards, time-series charts, segment and category comparisons, slicers and tables.

| Page | What to investigate |
| :--- | :--- |
| 01 · Executive Overview | Compare sales and profit across regions and product categories. |
| 02 · Sales Performance | Track monthly sales, order value, costs and average shipping duration by shipping mode. |
| 03 · Products Analysis | Drill into subcategories and individual products to compare volume, sales and profitability. |
| 04 · Customers Analysis | Explore customer segments, order history and average sales per customer. |

**Try this analysis:** Open Products Analysis, select Furniture and compare subcategories by sales and profit. Change the region to see whether the same subcategories drive the margin gap across markets.

## 03 / Data and methodology

The figures above use all rows in `Sheet1`. Sales, net profit and units are sums of `Total Sales Amount`, `Net Profit` and `Quantity`. Orders and customers count distinct values of `Order ID` and `Customer ID`, respectively.

Net margin divides total net profit by total sales within each group. Some report visuals sum individual `Profit Margin` values, so their percentages can differ from the weighted margins shown here. All amounts use the workbook’s original units and are rounded after aggregation.

### Data quality and interpretation

- **Grain:** 1,007 order lines, 488 distinct orders and 366 distinct customers. Count distinct order IDs rather than counting lines as orders.
- **Date consistency:** 26 rows have a stored Year that differs from the year of Order Date. The annual chart and analysis period use Order Date, which spans January 2014 to December 2017.
- **Weighted margin:** divide total net profit by total sales; do not sum individual margin percentages.
- **Scope:** monetary values use the workbook’s original units; the documentation does not claim independent verification of DAX or report refresh.

> [!IMPORTANT]
> The workbook contains customer-level identifying fields and the report may retain them in its model. Anonymize both files before sharing publicly. The new README visuals use aggregates only.

## 04 / Getting started

1. Download the repository using **Code → Download ZIP** and extract the project files.
2. Open `Affart_Sales_Project.pbix` in Power BI Desktop on Windows.
3. Explore the saved report. To refresh, first check **File → Options and settings → Data source settings**. If the Excel source is available, choose **Change Source** and browse to `cleaned_sales_data.xlsx`. Review any existing connection settings before refreshing.
4. If your source is configured and accessible, select **Home → Refresh**. Clear report filters before comparing totals with the figures above. Power BI Desktop rendering and refresh were not independently tested for this README.

## 05 / Repository files

| Resource | File |
| :--- | :--- |
| Editable Power BI report | [Affart_Sales_Project.pbix](./Affart_Sales_Project.pbix) |
| Cleaned Excel source | [cleaned_sales_data.xlsx](./cleaned_sales_data.xlsx) |
| Animated introduction | [affart-hero.gif](affart-hero.gif) |
| Data-verified insight tour | [affart-insight-tour.gif](affart-insight-tour.gif) |

---

<div align="center">

**Ahmed Saleh** · Data Analytics Portfolio

Excel · Power BI · Sales Analytics

[GitHub profile](https://github.com/Ahmed-Analyst25)

</div>
