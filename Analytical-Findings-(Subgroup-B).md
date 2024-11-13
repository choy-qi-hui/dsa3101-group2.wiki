# 1. How can we optimise inventory levels to minimise costs while ensuring product availability? 

Our exploratory data analysis (EDA) revealed consistent trends across several key factors: sales tend to peak in the fourth quarter (Q4) of each year across all regions, driven by major holidays (e.g., Thanksgiving, Christmas) and significant shopping days (e.g., Black Friday, Cyber Monday). Interestingly, while all regions experience this Q4 boost, the Southwest region has about half the sales volume compared to other regions.

When examining the top five product categories — Clothing, Shoes & Jewellery, Electronics, Grocery, Health, Household & Personal Care, and Home — we observed a notable surge in Grocery sales starting in Q4 2019, along with significant increases in Health, Household & Personal Care, and Home categories. This trend aligns with the heightened demand for home essentials during the COVID-19 pandemic.

These findings highlight that sales are heavily influenced by quarter, region, and category. In response, our demand forecasting model, based on the Prophet model, integrates these factors by accounting for quarterly seasonality, region, and category-specific trends. This approach enables us to more accurately predict sales for each product-region combination.

## Demand Forecasting

Our demand forecasting model is central to our inventory optimization strategy. By analyzing historical data, seasonal patterns, and sales forecasts, our inventory optimization algorithm determines optimal stock levels across various categories. The algorithm is designed to meet demand while minimizing excess inventory and related holding costs, ensuring the right products are available at the right time.

Our model incorporates advanced techniques to account for factors like holidays, weekends, and seasonality, updating forecasts monthly to reflect recent sales trends. This enables Amazon to anticipate demand more effectively, reduce stockouts during peak times, and optimize costs.

## Inventory Optimisation
### Algorithm considerations
Fundamentally, the algorithm has various goals that it should try and achieve to achieve optimal inventory levels. These are namely to minimise:

* Stockouts - The occurrence when demand exceeds inventory levels, leading to missed sales opportunities.
* Overstock - When there is more inventory than needed, which results in excessive holding costs.
* Holding Costs - The cost of storing excess inventory, including warehousing, insurance, and opportunity costs.
* Ordering Costs - The costs associated with ordering inventory, such as procurement and shipping costs.

In considering these goals, there are some factors that we think could potentially significantly impact the approach in optimisation:
* Forecasted product demand
* Lead time
* Shelf life

Thus, our algorithm would need ideally take these factors into account when predicting the optimal ordering quantity and stock levels.

### Lead times and shelf lives
Lead times and shelf lives are defined for each product category using dictionaries. This information is crucial for determining when products should be reordered and how long they can be stored. The values used are average categorical shelf lives and lead times and actual times may differ from the exact values used. However, they can be used as a good gauge for the algorithm as most of these values are more conservative estimates to minimise wastage from overstocking.

**[citation needed]**

### Economic Order Quantity
When restocking products, the quantity ordered should be considered such that we do not overstock and incur higher holding costs, while also not ordering too little and risk stockouts. The Economic Order Quantity thus helps to determine the optimal order quantity that minimises the sum of ordering costs and holding costs. By considering factors like order costs and inventory holding costs, EOQ helps businesses find the ideal order size for each product.

EOQ is calculated using the formula:

$$
EOQ = \sqrt{\frac{2DS}{H}}
$$

Where:
- D = Demand rate (units per period)
- S = Ordering cost per order
- H = Holding cost per unit per period

### Safety Stock
Safety stock is the buffer inventory held to protect against demand fluctuations and supply delays. It's calculated using:

$$
SS = Z \times \sigma \times \sqrt{LT}
$$

Where:
- SS = Safety Stock
- Z = Z-score (service factor, representing the desired service level)
- 𝜎 = Standard deviation of demand
- LT = Lead time (in the same time units as demand)

### Reorder Point

The Reorder Point helps us calculate when and to reorder, taking into account forecasted demand, lead time, and safety stock. 

$$
ROP = (Avg. \ Monthly \ Demand \times Lead \ Time) + Safety \ Stock
$$

---

### Total Cost

The Total Cost (TC) is the sum of the Ordering Cost, Holding Cost and the Stockout Cost. The goal is thus to minimise this value through using the MOQ formula. It can be calculated using the following formula:

$$
Total \ Cost = \left( \frac{EOQ}{2} \times Holding \ Cost \right) + \left( \frac{Annual \ Demand}{EOQ} \times Ordering \ Cost \right)
$$

### Set Parameters
Before we can begin the calculations, several key parameters are set for the inventory optimisation:

* `ordering_cost`: For simplifying the calculations, we pegged this at a fixed value of $50.
* `holding_cost_rate`: Percentage of the purchase price representing the annual holding cost. We used 20% for our calculations.
* `service_level_z`: Z-score corresponding to the desired service level, which we set to 95% in this case to have a consistent service level with minimal stockouts, which are more heavily penalised than overstocking. [citation needed]

The algorithm will then iterate through each product, obtaining the necessary values like forecasted demand, shelf life, lead time, et cetera to calculate the optimal inventory values.

<img width="845" alt="Screenshot 2024-11-10 at 12 43 42 PM" src="https://github.com/user-attachments/assets/4a4e280b-3f8d-4d8d-8ae2-76b16d8ff77e">

### Interpreting values
For each specific product, we will restock an amount equivalent to the `EOQ` (rounded to the closest pack size from the supplier) once the current stock in the inventory reaches the `Reorder Point`. 

# 2. What pricing strategies can we implement to maximise revenue?

While the inventory optimisation seeks to minimise costs to help maximise revenue, the other variable in the equation we can manipulate is the price of the products sold to increase our top line. However, it is important to know the consumers' spending behaviour with regards to the products, or we will risk losing more sales as prices increase. This is where the concept of price elasticity of demand comes in to help us price our products at an optimal level that maximises revenue.

## Price elasticity
Price elasticity of demand (PED) measures the degree of responsiveness of quantity demanded of a good to changes in its own price. Generally, elasticity values are negative, indicating that percentage change of price and quantity are inversely related.

$$
\text{Price Elasticity of Demand (PED)} = \frac{\frac{\Delta Q}{Q}}{\frac{\Delta P}{P}}
$$

Where:
- ΔQ: Change in Quantity Demanded
- ΔP: Change in Price
- Q: Initial Quantity Demanded
- P: Initial Price

A larger absolute value of elasticity means a product is more elastic (i.e. a change in price will result in a more than proportionate change in quantity demanded). Conversely, a smaller absolute value of elasticity means a product is more inelastic (i.e. a change in price will result in a less than proportionate change in quantity demanded). This means that to maximise revenue, we are able to increase prices of more price inelastic goods as quantity demanded is likely to drop less than proportionately.

### Time period
We chose to calculate price elasticities based on quarterly values for a few reasons:
- Quarterly periods allow for a larger set of historical sale data points, allowing for prices and sales to be more stable and less likely to result in extreme elasticity values. [cite extreme]
- Quarterly analysis allows us to analyse seasonal trends without taking into account minor fluctuations between smaller time periods (days, weeks, month), and reduces noise in our model and predictions.

Thus, we used the mean price per quarter to calculate price change, and the sum of the quantity bought within each quarter to calculate elasticity values. This also means that because we used the sum of quantity sold, elasticity values calculated with this model tend to be larger than usual in magnitude.

### Thresholds
However, certain factors may cause elasticity values to be impossibly high or low (i.e. over a million in absolute value). This could be because of extremely small mean price changes, resulting in an extremely small denominator in the calculation. Another factor could be reporting bias, where the sample of responders have unusual spending behaviour that is not representative of the population, resulting in large changes in quantities purchased.

Due to these reasons, we eliminated the elasticity values that are less than the 5th percentile and more than the 95th percentile to have a more representative dataset when analysing the trends.

## Dynamic Pricing Model
Through understanding the price elasticity of the products and how sensitive customers are to the price changes as well as other factors such as the demand for products and competitors' price, this will help us in developing a dynamic pricing model that can maximise revenue. 

### Dynamic Pricing
Dynamic pricing is a pricing strategy where the cost of a product is adjusted in real time based on various factors that influence demand and supply. Dynamic pricing strategy allows businesses to set prices based on changing market conditions. 

The model will consider existing factors and predict the optimal price for each individual product.

## Findings

# 3. How can we improve the efficiency of our supply chain? 