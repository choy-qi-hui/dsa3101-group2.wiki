do yall want to ans the following for each of ur own indiv models? (@grp B) 
- Modeling techniques
- Model selection criteria
- Detailed description of the chosen model(s)
- Model performance metrics and interpretation

- Evaluation of model performance against business objectives
- Limitations of the current approach
- Suggestions for model improvements

## Inventory Optimisation Algorithm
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

### Evaluation
Comparing the baseline inventory costs against the optimised inventory costs, there is approximately a 40% decrease in cost.

Total Baseline Cost: 222725.993
Total Optimised Cost: 132171.99000000002
Overall Cost Reduction (%): 40.657132910391816

### Limitations of the current approach
However, it is important to note that portions of the current optimisation model rely on predicted values and generalised assumptions. This is largely due to a lack of access to precise business data for many of the key costs. For example, actual costs of restocking products (i.e. product costs, ordering costs, holding costs) are inaccessible for the whole dataset. Thus, we used reasonable values in place to estimate these costs in our evaluation.

The algorithm also does not account for real-world supply chain constraints like supplier minimum order quantities, or lead time and shelf-life variability. The algorithm does not differentiate between products at different stages of their life cycle (e.g., newly launched vs. mature products), which may have varying demand patterns and associated costs due to a lack of information on product characteristics given the dataset is consumer-reported. Thus, these could also affect the algorithms performance in predicting demand and optimising stocks.

### Suggestions for model improvements
Integrating supplier-specific MOQs into the model will help better reflect actual purchasing requirements. This would make ordering quantities more realistic and reduce potential overstock.

Instead of a single holding cost rate, we could also try applying variable rates based on product category or turnover rate, since fast-moving items incur different costs than slow-moving ones.

We could potentially differentiate between products in different lifecycle stages (e.g., new launches, growing, mature, declining) to adjust demand forecasts accordingly. Techniques like clustering or time-series decomposition could identify patterns specific to each stage.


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
There are various machine learning techniques that can be implemented in developing a dynamic pricing model:
- Gradient Boosting: An ensemble of decision trees sequentially, where each new tree corrects the errors made by the previous ones, optimising for better predictive accuracy.
- Random Forest: An ensemble learning algorithm that constructs a collection of decision trees and combines their predictions to improve accuracy and reduce overfitting.
- Neural Networks: Consists of interconnected layers of nodes that process data, learn patterns, and make predictions or decisions through training on large datasets.

Preliminary research on the various machine learning techniques above on dynamic pricing models shows that the Gradient Boosting Machines (GBM) emerges as the best performing model due to its ability to capture complex relationships and provide accurate predictions, achieving a low MSE of 0.012 and a high R2 score of 0.92 on the validation set. (DOI: [10.1109/ICICS60529.2023.10330541]) 

<description of model>
<model perform and accuracy>
<model evaluation>
<limitations and improvements>
