# ShopKart | E-commerce Analytics in Power BI

I built this five-page report to see which products sold well, which categories earned higher margins, and where delivery and returns needed a closer look. The case study uses **598 unique orders** from a synthetic 2025 dataset.

![ShopKart Executive Overview](01_Executive_Overview.png)

## What the data showed

- **Sales and margin told different stories.** Electronics and furniture accounted for 75.82% of booked sales. Electronics led in sales, but stationery had the highest category margin at 38.61%.
- **Accessories deserve a closer look.** They had 42 recorded return requests across 163 orders (25.77%), the highest rate in the sample. I would look at return reasons and order volumes before recommending a change.
- **Return requests aren’t approved refunds.** Of the 114 recorded requests, 50 were approved, 33 pending, and 31 rejected.
- **Target achievement needs context.** The sample order data was reduced without rescaling targets, and some targets are missing. The reported figure is not evidence of an actual business missing its goals.

## Dashboard pages

1. [Executive Overview](01_Executive_Overview.png)
2. [Sales Trends & Targets](02_Sales_Trends_and_Targets.png)
3. [Product & Profit Analysis](03_Product_and_Profit_Analysis.png)
4. [Customer, Region & Payments](04_Customer_Region_and_Payments.png)
5. [Delivery & Returns](05_Delivery_and_Returns.png)

## Data model

Power Query was used to clean and merge the source data, and DAX was used for the report measures. The Calendar and Category dimensions each have one-to-many relationships with the order and target tables. This lets month and category filter sales and targets consistently.

[View the data model](06_Data_Model.png)

## Files

- [Power BI report](ShopKart_Ecommerce_Analytics_Final.pbix)
- [Synthetic Excel dataset](Ecommerce_Sales_Delivery_600_Records.xlsx)
- [Project documentation](Project_Documentation.pdf)
- [DAX formula reference](DAX_Formulas.pdf)
- [Business insights and calculations](Business_Insights.pdf)

Open the PBIX in Power BI Desktop. If refreshing the report prompts for the source file, point Power Query to the included Excel workbook. The screenshots are available without Power BI.
