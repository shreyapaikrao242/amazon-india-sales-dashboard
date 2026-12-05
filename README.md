Amazon India Sales Dashboard

Student: Shreya Paikrao
Tool used: Microsoft Excel

1. Project overview

This project focuses on analysing Amazon India sales data to understand overall business performance, product performance, category-wise sales and profitability. The dashboard is designed to help understand sales trends and identify business opportunities using Excel.

2. Dataset

Dataset name: Amazon Sales Data India

Total records: 10,000 rows

Total columns: 13

Date range: 1 January 2024 to 30 August 2026

Missing values: 0

Duplicate records: 0

The dataset contains order details, product information, quantity, pricing, discounts, sales, profit, payment methods, fulfilment, order status and shipping state.

3. Data preparation

Missing values: Checked all columns. No missing values were found.

Duplicate records: Checked the dataset. No duplicate rows were found.

Data types: Checked numeric fields such as Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR and Profit_INR.

Date field: The original Order_Date column is stored as text.

Fields created: KPI calculations were performed using Excel formulas. No additional source-data columns were added.

Cancelled and returned orders: All order statuses were retained in the dataset. Cancelled and Returned orders were not removed from the overall sales and profit calculations. Their counts were analysed separately using Order_Status.

4. KPI definitions

Total Sales = SUM(Total_Sales_INR)
This calculates the total sales value from all 10,000 records.

Profit Margin % = (SUM(Profit_INR) / SUM(Total_Sales_INR)) × 100
This measures the percentage of sales value retained as profit.

Return Rate % = (Number of Returned Orders / Total Orders) × 100
This calculates the percentage of orders marked as Returned.

KPI results

Total Sales: ₹15,57,89,893.89

Total Profit: ₹3,31,67,008.49

Total Orders: 10,000

Profit Margin: 21.29%

Return Rate: 4.85%

5. Dashboard preview

![Dashboard](<img width="1838" height="726" alt="image" src="https://github.com/user-attachments/assets/119849c0-1c8c-49a7-a1fb-655ce9b774bd" />
)

6. Key findings

1.Electronics & Mobiles is the leading category, contributing 79.32% of total sales.

2.Laptop Backpack is the highest-selling product, generating ₹2,65,29,187.41 in sales.

3.Out of 10,000 orders, 8,147 (81.47%) were Delivered and 485 (4.85%) were Returned.

7. Recommendations

1. Focus on Electronics & Mobiles by maintaining sufficient stock and improving marketing efforts, as this category contributes 79.32% of total sales.

2. Investigate the reasons behind product returns and improve product quality and customer support to reduce the 4.85% return rate.

8. How to use the dashboard

- Order_Status: Use this slicer to filter the dashboard by Cancelled, Delivered, Returned and Shipped orders.
- Category: Use this filter to view category-wise sales and profit.
- Product: Use this filter to view sales performance of selected products in the Top 10 Products chart.

9. Limitations

- The dashboard does not include monthly or yearly sales trend analysis.
- Detailed state-wise, payment-method-wise and fulfilment-wise performance is not visualised.
- Cancelled and returned orders are included in the overall sales and profit calculations.
- The analysis is limited to the data available in the provided dataset.
