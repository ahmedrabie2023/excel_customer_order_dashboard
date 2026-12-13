# Customer order dashboard (Excel)

![Dashboard preview](preview.png)

A one-page sales dashboard built in Excel on a Power Pivot model. It covers 60,398 order lines from 2010 to 2014 and breaks sales, cost and profit down by year, month, state, shipping method, customer profile and sales rep.

**File:** `customer_order.xlsx`

## What the project does

The workbook answers:

- What are total sales, total cost, profit and the freight share of sales?
- How do sales move by year and by month, and is the trend stable across years?
- Which states generate the most profit?
- Does shipping method or customer profile (gender, marital status, income band) change the sales mix?
- Which products and which sales reps carry the business?

Four KPI tiles sit at the top of the dashboard and eight charts sit below them. Three slicers filter the page: Year (2010 to 2014), Shipping Method and Sales Rep.

## Dataset

The workbook has three sheets: `Dashboard`, `Connection` and `analysis`. The order rows are not stored on a sheet. They are loaded through Power Query into the workbook's data model, and the visible sheets only hold the dashboard and the pivot analysis. The model contains these tables:

| Table | Contents |
| --- | --- |
| Sales (order lines) | Order number, date, customer, product, quantity, sales amount, total cost, profit, freight, shipping method, sales rep |
| Products | Bike models such as Mountain-200 Black and Silver, Road-150 Red, in frame sizes |
| Customers | Customer with income band, marital status, gender and state |
| Territory | US state and region |
| Date | Calendar table for the year and month breakdowns |
| Shipping Method | Priority Air, Regular Air, Regular Ground |
| Sales Rep | Adam, Bob, Erica, John, Nadia |

The product names, US state field, freight field and sales rep structure match the standard AdventureWorks retail sample, which is the dataset this workbook was built on.

Because the rows live in the model rather than on a sheet, the workbook shows every number without a refresh. A refresh would need the original source file the two Power Query queries point to.

## Tools

- Power Query to load the order, product and customer data
- Power Pivot data model with relationships between the fact table and the product, customer, territory, date and shipping dimensions
- 12 PivotTables on the `analysis` sheet, one per question
- 8 charts on the `Dashboard` sheet: 3D pie, doughnut, line, scatter, bar and a filled map of the United States
- Slicers for Year, Shipping Method and Sales Rep, all connected to the dashboard charts

## Key findings

**Totals**

| Metric | Value |
| --- | --- |
| Sales amount | 29,358,677.22 |
| Total cost | 17,277,793.58 |
| Profit | 12,080,883.64 |
| Freight as a share of sales | 5.09 percent |
| Order lines | 60,398 |

**Trend over time.** Sales climb across the period: 43,421 in December 2010, 7,075,526 in 2011, 5,842,485 in 2012, 16,351,550 in 2013, then 45,695 in January 2014. The 2010 and 2014 figures are partial years at the edges of the data, so 2013 is the only full year with a clear step up. Within the year, December is the strongest month at 3,211,715, followed by November at 2,979,421 and October at 2,916,661, and February is the weakest at 1,744,678. The last quarter carries about a third of annual sales.

**Geography.** Profit per state is remarkably flat. Nebraska is highest at 275,435 and Alabama lowest at 227,764, a spread of only about 20 percent across the whole country. There is no weak region to fix and no strong one to double down on.

**Customer profile.** Married customers produce 15,187,375 of sales against 14,171,301 for single customers, a near even split. Gender is equally balanced: 14,813,618 from female customers and 14,545,058 from male. Shipping method is close to a three-way tie: Regular Air 9,880,056, Priority Air 9,835,401, Regular Ground 9,643,220.

**Income and profit.** Profit falls as customer income rises. The 70,000 income band generates the most profit at 1,869,321, the 40,000 band 1,733,713 and the 60,000 band 1,720,491. Above 100,000 the numbers drop sharply: 439,226 at 100,000 and 86,678 at 160,000. The scatter chart on the dashboard shows the same relationship.

**Products and reps.** The top seven products are all Mountain-200 variants plus one Road-150, and together they make 9,135,352, about 31 percent of sales. The best seller is Mountain-200 Black 46 at 1,373,470. Sales are spread evenly across the five reps: Erica 12,122 order lines, Adam 12,119, Nadia 12,091, Bob 12,078 and John 11,988. No rep is carrying the team or dragging it.

## How to open it

1. Open `customer_order.xlsx` in Excel 2016 or later with Power Pivot enabled. The data model does not open in Excel for the web.
2. Start on the `Dashboard` sheet. Use the Year, Shipping Method and Sales Rep slicers on the left to filter every chart.
3. `analysis` holds the twelve pivot tables behind the charts. `Connection` lists the Power Query connections that feed the model.

## Files

| File | Contents |
| --- | --- |
| `customer_order.xlsx` | Data model, 12 pivot tables, 8 dashboard charts, 4 KPI tiles, slicers |
| `customer_order.mp4` | Recorded walkthrough of the dashboard, in the shared Drive folder |

---

Part of the [Ahmed Rabie data analysis portfolio](https://github.com/ahmedrabie2023/ahmed-portfolio).
