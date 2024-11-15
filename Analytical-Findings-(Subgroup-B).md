# 1. How can we optimise inventory levels to minimise costs while ensuring product availability? 

Our exploratory data analysis (EDA) revealed consistent trends across several key factors: sales tend to peak in the fourth quarter (Q4) of each year across all regions, driven by major holidays (e.g., Thanksgiving, Christmas) and significant shopping days (e.g., Black Friday, Cyber Monday). 
![image](https://github.com/user-attachments/assets/56466f12-b31b-42f9-b52b-e6128fe481e7)

Interestingly, while all regions experience this Q4 boost, the Southwest region has about 2-3 times less in the sales volume compared to other regions.
![image](https://github.com/user-attachments/assets/d4d20331-1d53-4fd5-b881-b27d8854bf4c)

When examining the top five product categories — Clothing, Shoes & Jewellery, Electronics, Grocery, Health, Household & Personal Care, and Home — we observed a notable surge in Grocery sales starting in Q4 2019, along with significant increases in Health, Household & Personal Care, and Home categories. This trend aligns with the heightened demand for home essentials during the COVID-19 pandemic.
![image](https://github.com/user-attachments/assets/ae8c17b8-6b25-43c3-aac1-d1b506fb34d6)

These findings highlight that sales are heavily influenced by quarter, region, and category. In response, our demand forecasting model, based on the Prophet model, integrates these factors by accounting for quarterly seasonality, region, and category-specific trends. This approach enables us to more accurately predict sales for each product-region combination.

## Demand Forecasting

Our demand forecasting model is central to our inventory optimisation strategy. By analyzing historical data, seasonal patterns, and sales forecasts, our inventory optimization algorithm determines optimal stock levels across various categories. The algorithm is designed to meet demand while minimizing excess inventory and related holding costs, ensuring the right products are available at the right time.

Our model incorporates advanced techniques to account for factors like holidays, weekends, and seasonality, updating forecasts monthly to reflect recent sales trends. This enables Amazon to anticipate demand more effectively, reduce stockouts during peak times, and optimize costs.

## Inventory Optimisation

### Cost Proportion Aalysis
After using historical and forecasted demand, Economic Order Quantity, Safety Stocks, and Reorder Point to optimise inventory and stock levels, we reviewed the proportion of inventory costs for each of the top 5 categories.

<img width="826" alt="Screenshot 2024-11-13 at 2 03 42 PM" src="https://github.com/user-attachments/assets/ead7adfb-8eac-4442-9129-4eb40d5c39a9">

From here, we can see that the proportion of costs for each category is quite different. For example:
Electronics has a relatively high holding cost with respect to the other categories, while stockout costs are relatively lower. This may be due to factors like a faster depreciation of electronic goods, and also larger storage area due to large devices like TVs and Computers.

Grocery however has comparatively no holding cost proportionally to ordering and stockout costs. This could be due to the extremely short shelf-life of perishable food items, causing there to be lesser holding costs. Conversely, due to the short shelf-life, ordering cost would be relatively higher due to the need to constantly reorder in smaller quantities.

Health, Household & Personal Care has the highest proportion of stockout costs, which may indicate that it is more prone to running out of stock, possibly due to unpredictable demand. Thus, we can adjust our stocking practices accordingly to anticipate these factors.

### Economic Order Quantity (EOQ) Analysis
![image](https://github.com/user-attachments/assets/69f03e26-dd15-4bec-805e-a9921a724d2d)

Generally it can be seen that a higher monthly demand correlates to a higher EOQ value calculated, which is pretty straightforward. However, we can see that even when monthly demand is of similar values, there are general differences in the EOQ value between the categories.

![image](https://github.com/user-attachments/assets/ed353008-4e59-4560-a59a-78df09937c44)

Grocery, as expected, has the lowest EOQ values due to the issue regarding their extremely short shelf life as previously mentioned. Frequent orders are made in smaller batches, ensuring a faster turnover rate and reducing the chance of excess inventory.

Electronics can be seen to have the highest general EOQ values, even at low monthly demand. This could be due to the need to order larger quantities to reduce the per-unit ordering cost. However, this might also lead to higher holding costs for those categories, as we observed previously.

# 2. What pricing strategies can we implement to maximise revenue?

While the inventory optimisation seeks to minimise costs to help maximise revenue, the other variable in the equation we can manipulate is the price of the products sold to increase our top line. However, it is important to know the consumers' spending behaviour with regards to the products, or we will risk losing more sales as prices increase. This is where the concept of price elasticity of demand comes in to help us price our products at an optimal level that maximises revenue.

## Price Elasticity
Calculating quarterly price elasticity yields very different results for the different categories, showing different customer behaviour and spending patterns for different product types.

<img width="862" alt="Screenshot 2024-11-13 at 3 13 12 PM" src="https://github.com/user-attachments/assets/a8e5c565-32b0-4205-9fe2-21a7a1aa2175">

From this graph, we can see that the price elasticity of Electronics is much higher in general than that of Grocery. This could be due to the simple fact that Electronics customers can easily switch between brands or wait for a better deal whereas Grocery items are typically more inelastic because consumers still need them even if prices rise.

We can also see potential seasonal trends in price elasticity. For example, the price elasticity of Electronics generally hit a local minimum in the 3rd quarter of each year (approximately in July). This could present an opportunity for more targeted campaigns to potentially stimulate sales.

<img width="484" alt="Screenshot 2024-11-12 at 11 45 00 PM" src="https://github.com/user-attachments/assets/925f3734-a74a-47b7-9f42-77a4070002e8">

Additionally looking at this graph, we can see the prices elasticity values and revenue over time. From this, we are able to see if certain times of the year, such as holidays or sales events, correlate with changes in revenue and elasticity. For example, Clothing, Shoes and Jewellery have seasonal peaks in the first quarter of every year, possible indicating better pricing strategies during high-demand periods. 

Understanding how price elasticity impacts revenue can also help in fine-tuning pricing strategies. For example, products with high negative elasticity may benefit from price increases up to a certain point, whereas products with positive elasticity may require price reductions to maximise revenue.

## Dynamic Pricing Model
Dynamic pricing is a pricing strategy where the cost of a product is adjusted in real time based on various factors that influence demand and supply. Dynamic pricing strategy allows businesses to set prices based on changing market conditions, potentially increasing revenue. 

The dynamic pricing model allows businesses to set optimal prices in real time, maximizing revenue by responding to changing market conditions. By adjusting prices based on competitor pricing, businesses can remain competitive and capitalize on market opportunities. This model also helps optimize inventory management by pricing products strategically to ensure they sell at the right pace, reducing excess stock or shortages. Moreover, by using real-time data on customer demand and willingness to pay, businesses can maximize profit margins through better price alignment.

Setting the optimal price strikes a balance between demand and revenue, ensuring each sale contributes to maximum earnings. Pricing below the optimal price may drive higher sales volume due to perceived value, but this often reduces revenue per unit, potentially lowering total revenue and profit. Conversely, pricing above the optimal level may reduce demand, as fewer customers are willing to purchase at a higher price, leading to decreased sales volume and potentially lower overall revenue.

## Findings

# 3. How can we improve the efficiency of our supply chain? 

To improve the efficiency of our supply chain, we can focus on two critical areas: analyzing supplier performance and optimizing order fulfillment processes. By closely monitoring supplier performance, we can identify and address [bottlenecks](https://github.com/choy-qi-hui/dsa3101-group2/wiki/Modelling-and-Evaluation#models-used-to-determine-the-importance-of-various-features-affecting-delivery-time) that may slow down our supply chain. This involves evaluating lead times, on-time delivery rates, and the quality consistency from each supplier to ensure a steady and reliable flow of materials.

In parallel, optimizing the order fulfillment process is essential to reduce delivery times and improve customer satisfaction. This can be achieved by streamlining workflows, leveraging automation, and implementing real-time tracking systems that enhance visibility and responsiveness. By focusing on these areas, we can build a more agile and efficient supply chain that minimizes delays and costs, ultimately supporting faster and more reliable delivery to our customers.

## Conclusion 
### Importance of Features
**1. Agent_Rating:**
Linear Regression: Strong negative effect (higher rating = shorter delivery times).  
Decision Tree: High importance, agent rating is a key factor.

**2. Distance_km:**
Linear Regression: Near zero coefficient, indicating little to no linear effect.  
Decision Tree: Highest importance, suggesting that distance has a non-linear effect on delivery time.  
Insight: The Decision Tree captures non-linear patterns that the linear model cannot. This could explain why distance is more impactful in the decision tree-based model.

**3. Traffic and Weather:**
Both models agree that traffic and weather moderately affect delivery time.  
Insight: Traffic and weather impact deliveries, but not as much as agent-related factors or distance.

**4. Agent_Age and Order_Pickup_Lag:**
Both models assign low importance to these features.  
Insight: Agent age and pickup lag don’t appear to significantly influence delivery time.

**5. Vehicle and Area:**
Both models show minimal influence for these features.  
