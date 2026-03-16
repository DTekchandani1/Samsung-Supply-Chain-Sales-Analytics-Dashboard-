Samsung Supply Chain & Sales Analytics Dashboard 
1.Project Overview:
This project presents a Samsung Supply Chain and Sales Analytics Dashboard designed to analyze key business metrics including revenue, profit, inventory performance, shipment efficiency, supplier performance, and customer insights.
The dashboard provides a data-driven overview of Samsung's supply chain operations, helping identify trends, delays, product performance, and operational efficiency.
The goal of this project is to demonstrate data analysis, business intelligence, and dashboard development skills using real-world supply chain KPIs.
2. Key Business Metrics:
Metric	Value
Total Revenue	36.75M
Gross Revenue	186.86M
Profit	48.56M
Profit Margin	27.44%
Perfect Order Rate	75.29%
Total Shipments	8K
Order Quantity	129K
Inventory Quantity	160K
Shipment Quantity	3M
Delivered Quantity	2M
3. 1. Supplier Analysis
This section evaluates supplier performance based on cost, quality, lead time, and order volume.
Key Insights
•	Total Unit Cost: 78.13M
•	Average Quality Score: 96.63
•	Average Lead Time: 11.53 days
•	Average Unit Cost: 14.09K
Top Supplier Insights
•	BOE Technology has the highest unit cost (11M)
•	Samsung Vietnam recorded the highest order quantity (20K units)
•	Germany has the highest average lead time
•	Taiwan Semiconductor Manufacturing has the highest quality score
Product Orders
•	Smartphones have the highest number of orders (49,446)

2. Inventory Analysis
This module analyzes stock levels, safety stock, defective units, and inventory efficiency.
Metric	Value
Inventory Quantity	160K
Safety Stock	89K
Inventory Turnover Rate	134.82%
Inventory Days	0.27
Defective Units	24K
Key Insights
•	Galaxy S24 has the highest inventory and safety stock.
•	Galaxy S24 also has the highest defective rate (4.3K units).
•	October recorded the highest average defective units (6.99).
•	Inventory value in December reached 159,896.
3. Shipment Analysis
This section monitors shipping performance, costs, delays, and logistics providers.
Metric	Value
Total Shipments	7,500
Shipment Cost	19.42M
Total Delay	573
Shipment Quantity	3M
Delivered Shipments	6K
Key Insights
•	Carrier capacity (90) is the major cause of shipment delays.
•	C.H Robinson recorded the highest delays and delivered shipments.
•	XPO Logistics handled 870 shipments.
•	December recorded the highest shipment cost (2,071,493.78).
•	Delivery success rate is 75.29%.
4. Customer Analysis
This section evaluates customer revenue contribution, profitability, and sales channels.
Metric	Value
Total Revenue	176.95M
Gross Revenue	186.86M
Profit	48.56M
Profit Margin	27.44%
Discount Amount	9.92M
Key Insights
•	Amazon generates the highest revenue among customers.
•	February recorded the highest revenue growth (1.14).
•	Online sales generate the highest revenue (41.39%).
•	Profit margin from online sales is 27.51%.

Product Highlights
•	Galaxy S24 Ultra inventory stock: 25K
•	BOE Technology achieved the best lead time: 12.47
•	Maersk Line recorded the highest shipment delays (87)
4. Tools & Technologies Used
•	Power BI – Dashboard development
•	Excel / CSV Dataset – Data source
•	Data Modeling – Relationships & KPIs







 
DAX – Calculated measures and metrics:

Total_Shipment=DISTINCTCOUNT(fact_shipment[shipment_id])
AVG_Lead_Time = AVERAGE(fact_procurement[lead_time_days])
Total_Revenue=sum(fact_sales[net_revenue])

Profit 1 = sum(fact_sales[profit])
Profit_Margin% = DIVIDE([Profit 1],[Total_Revenue])
Total_Sales_Quantity=SUM(fact_sales[quantity_sold])
Inventory_Value=SUM(fact_inventory[stock_level])

Total_Sales_cost = SUM(fact_procurement[total_cost])

 Perfect Order % =
VAR perfect_order =
    CALCULATE(
        [Total_Shipment],
        fact_shipment[status] = "Delivered",
        fact_production[defect_rate_pct] < 1
    )
RETURN
    DIVIDE(perfect_order, [Total_Shipment])

Order_QTY = SUM(fact_procurement[order_quantity])

Total_Shipment_Quantity=SUM(fact_shipment[quantity])
Total_Delivered_Quantity=CALCULATE([Total_Shipment_Quantity],fact_shipment[status]="Delivered")
Total_Delay=CALCULATE([Total_Shipment],fact_shipment[status]="Delayed")
Defect_Rate=SUM(fact_production[defective_units])
Safety_stock=SUM(fact_inventory[safety_stock_level])
Total_Qty_Delay=CALCULATE([Total_Sales_Quantity],fact_shipment[status]="Delayed")
Total_Unit_Cost=SUM(fact_procurement[total_cost])
AVG_Quality_Score=AVERAGE(fact_procurement[quality_score])
AVG_Unit_Cost=SUM(dim_product[unit_cost])
Turnover_Rates = DIVIDE([Total_Sales_Quantity],AVERAGE(fact_inventory[stock_level]))
Days_of_Inventory = DIVIDE(365,[Turnover_Rates])
Reorder_point=SUM(fact_inventory[reorder_point])
Shipment_Cost=SUM(fact_shipment[shipping_cost])
Total_Delivered_ship=CALCULATE([Total_Shipment],fact_shipment[status]="Delivered")
Delivered% = DIVIDE([Total_Delivered_ship],[Total_Shipment])
Discount=SUM(fact_sales[discount_amount])
Discount%= VAR Product_amt=[Discount]+[Total_Revenue] RETURN DIVIDE([Discount],Product_amt)


5.Business Value
This dashboard helps stakeholders:
•	Monitor supply chain efficiency
•	Track supplier performance
•	Optimize inventory levels
•	Reduce shipment delays
•	Identify high-value customers and channels
6. Project Screenshot

 
 

 

 

 
 
7.Business Recommendations
•	Reduce Shipment Delays: Improve logistics planning and evaluate carriers like C.H. Robinson to minimize delays caused by capacity issues.
•	Improve Product Quality: Strengthen quality control to reduce defective units, especially for products like Samsung Galaxy S24.
•	Optimize Inventory Levels: Adjust safety stock and improve demand forecasting to manage the high inventory levels effectively.
•	Enhance Supplier Management: Monitor supplier performance and negotiate better costs with suppliers such as BOE Technology.
•	Focus on Online Sales Channels: Expand partnerships with platforms like Amazon to increase revenue from online sales.


Deepak Kumar Tekchandani
Data Analyst | Power BI Developer | Supply Chain Analytics
 📧 deepakkumartekchandani@gmail.com  
🔗 LinkedIn: www.linkedin.com/in/deepak-kumar-tekchandani-b7200a146
💻 GitHub: https://github.com/DTekchandani1/Samsung-Supply-Chain-Sales-Analytics-Dashboard-.git


