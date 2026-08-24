E-commerce Sales Analytics & Customer Insights (SQL)
                                                            Project Overview
                                                               
This project focuses on analyzing e-commerce transaction data to extract key business performance metrics, identifying high-value customer segments, and discover top-performing product categories. Using SQL, I transformed raw transaction data, sourced from Kaggle, into actionable business insights to support data-driven decision-making for marketing and sales strategies.

                                                   Metrics & Key Insights Developed
-Store-Level KPIs (General Performance)

The first analysis evaluated the overall sales performance of the store (total orders, total revenue, and Average Order Value).

SQL code:
SELECT 
    COUNT(order_id) AS total_orders,
    SUM(quantity * unit_price) AS total_revenue,
    ROUND(AVG(quantity * unit_price), 2) AS average_order_value
FROM orders;

Key Insight:Total Orders: 15
            Total Revenue:$2,245.00
            Average Order Value (AOV): $150.67 
  
   The high AOV provides the marketing team with financial flexibility to increase advertising spend per user .    
            
-Revenue by Product Category (Sales Performance)

This query identifies which product categories drive the highest sales volume and revenue.

SQL code:
SELECT 
    product_category,
    COUNT(order_id) AS number_of_orders,
    SUM(quantity * unit_price) AS total_revenue
FROM orders
GROUP BY product_category
ORDER BY total_revenue DESC;

Key Insight:Electronics is the revenue leader, generating $1,450.00 in total sales, significantly outperforming Clothing and Beauty categories.

Recommendation:Marketing budget should prioritize tech promotions.

-Customer Value & High-Net-Worth Identification (Monetary Analysis)

This analysis identifies the top customers based on their total spend (Monetary Value) and purchase frequency.

SQL code:
SELECT 
    customer_id,
    COUNT(order_id) AS frequency,
    SUM(quantity * unit_price) AS monetary
FROM orders
GROUP BY customer_id
ORDER BY monetary DESC;

Key Insight:Customer C004 is the top-spending customer, generating $620.00 across 2 orders.Customer C001 is the most frequent buyer, completing 4 orders with a total spend of $600.00.

Recommendation: The marketing team could send these customers targeted exclusive offers to maximize retention. 
