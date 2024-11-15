# Demand Forecasting Model
The selection of the model for demand forecasting was driven by several critical factors:
1. **Handling of Time Series Data:** The model must be capable of capturing temporal patterns and trends in the sales data.
2. **Handling of Seasonality:** Our exploratory data analysis (EDA) revealed clear seasonal trends, especially during peak periods like Q4, which must be accounted for in the model.
3. **Ease of Use and Interpretability:** The model must be straightforward to implement, with transparent parameters and easy-to-understand results, ensuring it can be effectively communicated to business stakeholders.
4. **Scalability and Efficiency:** Given the large dataset and the need for forecasting across multiple product-region combinations, the model must be able to run efficiently at scale.

We evaluated several machine learning models for this task, including Random Forest, Gradient Boosting Machine (GBM), and Prophet. Ultimately, Prophet was selected, as it met all the criteria outlined above:

1. **Handling of Time Series Data:** Prophet is specifically designed for time series forecasting, which makes it ideal for our sales data. It includes built-in capabilities to model trends and seasonality (e.g., quarterly seasonality), which are key for accurate forecasting. In contrast, Random Forest and GBM are general-purpose machine learning models. While they can be applied to time series forecasting, they require extensive pre-processing (such as creating lag features and seasonality indicators) to capture temporal dependencies, making them less efficient for this purpose.

2. **Seasonality Handling:** Prophet excels at automatically detecting and modeling various types of seasonality, including custom seasonal effects like Q4 demand surges, which is essential for accurately forecasting sales during peak holiday periods. Although Random Forest and GBM can handle some seasonality with the creation of manual features (such as month or quarter variables), they do not natively model seasonality or holidays. Without significant feature engineering, these models may miss critical seasonal patterns that drive demand, particularly in busy retail periods like Q4.

3. **Ease of Use and Interpretability:** Prophet is user-friendly and requires minimal parameter tuning. It also provides clear explanations of its forecasts, including the underlying trends and seasonal components, which is invaluable when discussing the model's behavior with business stakeholders. In contrast, Random Forest and GBM models are often viewed as "black box" methods, making it difficult to explain how predictions are made or to interpret the importance of individual features, which can be a challenge in business contexts where transparency is essential.

4. **Scalability and Efficiency:** Prophet is well-suited for large datasets and can scale efficiently across multiple time series (such as product-region combinations). Given the high volume of product-region combinations in our dataset, Prophet's parallel processing capabilities ensure that the model runs efficiently. Random Forest and GBM models may require more computation power, especially when forecasting for a large number of time series, which could increase processing time and resource consumption.

### Model Implementation
The dataset was first aggregated to calculate total monthly sales ("Quantity") by product, region, and category. A new "ds" column was created from the "Year-Month" column, and the "Quantity" column was renamed to "y" for compatibility with Prophet.

For initial predictions, we reduced the dataset size by focusing on the top 100 products from the top 5 categories based on sales volume. The dataset was then split into training and testing subsets, with the testing set consisting of products sold in October 2022—the last available month in the dataset.

Prophet was then fitted for each product-region combination, incorporating Q4 seasonality using the parameter `yearly_seasonality=True` and the function `add_seasonality`. To expedite the modelling process, parallel processing was employed to run multiple Prophet models simultaneously, and the resulting forecasts were combined into a final dataframe for comparison with actual sales data.

To ensure that predictions align with real-world sales, the forecasted values were rounded to the nearest whole number, as product sales are inherently discrete. The predictions were then grouped by product-region combination to facilitate comparison with actual sales for model evaluation.

### Model Performance Metrics and Interpretation
We evaluated the model's performance using Mean Under-Forecasting Error (MUFE) and Mean Over-Forecasting Error (MOFE), both of which penalize the model for underestimating or overestimating demand. These metrics are particularly important in demand forecasting, as under-forecasting could lead to stockouts, while over-forecasting would result in excess inventory and higher storage costs.

The model performed well in both metrics, with a Mean Under-Forecasting Error (MUFE) of less than 2 and a Mean Over-Forecasting Error (MOFE) of less than 6. These results are particularly strong when outliers are removed from the data, as some products are sold in very large quantities, which could otherwise skew the mean error values.

### Evaluation of Model Performance Against Business Objectives
The demand forecasting model aligns well with our business objectives, as it effectively accounts for seasonality (especially the peak holiday periods), minimizes errors in demand predictions, and offers transparency in its forecasts. The model's accuracy in predicting both over- and under-forecasting ensures that inventory management decisions can be better optimized to avoid stockouts or excess inventory.

### Limitations of the Current Approach
Despite the model's strengths, there are some limitations:
1. **Data Gaps:** Prophet handles missing data well, but if a product-region combination has a significant gap in historical data, the forecast may be less accurate.
2. **Outlier Sensitivity:** While outliers were removed from the evaluation, extreme values can still influence the model's performance if not handled properly during preprocessing.
3. **Complex Interactions:** Prophet models individual product-region time series, but they do not directly model interactions between different products or regions, which could be relevant in some cases (e.g., when product sales are interdependent).

### Suggestions for Model Improvements
1. **Incorporate Exogenous Variables:** Adding external variables such as advertising spend or promotions could improve forecast accuracy, especially during high-demand periods.
2. **Feature Engineering:** Expanding the feature set to include additional custom seasonality or external events (e.g., economic factors or competitor activity) may further refine the forecasts.
3. **Hybrid Models:** Combining Prophet with machine learning models like Random Forest or GBM could enhance the model's ability to capture complex relationships between features that Prophet might miss.

In conclusion, while Prophet performs well for our demand forecasting needs, incorporating additional features and experimenting with hybrid modeling techniques could lead to even more accurate and robust predictions, further optimizing inventory management and sales strategies.

# Inventory Optimisation Algorithm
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

### Lead Times and Shelf Lives
[Lead times and shelf lives] (https://fastercapital.com/content/Inventory-Forecasting--How-to-Optimize-Your-Inventory-Levels-and-Avoid-Stockouts-or-Excess-Inventory.html) are defined for each product category using dictionaries. This information is crucial for determining when products should be reordered and how long they can be stored. The values used are average categorical shelf lives and lead times and actual times may differ from the exact values used. However, they can be used as a good gauge for the algorithm as most of these values are more conservative estimates to minimise wastage from overstocking.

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
Comparing the baseline inventory costs against the optimised inventory costs, there is approximately a 60% decrease in cost.

![image](https://github.com/user-attachments/assets/48ccfecd-c0b9-4fc6-9c54-fcae72ef0e8a)


### Limitations of the Current Approach
However, it is important to note that portions of the current optimisation model rely on predicted values and generalised assumptions. This is largely due to a lack of access to precise business data for many of the key costs. For example, actual costs of restocking products (i.e. product costs, ordering costs, holding costs) are inaccessible for the whole dataset. Thus, we used reasonable values in place to estimate these costs in our evaluation.

The algorithm also does not account for real-world supply chain constraints like supplier minimum order quantities, or lead time and shelf-life variability. The algorithm does not differentiate between products at different stages of their life cycle (e.g., newly launched vs. mature products), which may have varying demand patterns and associated costs due to a lack of information on product characteristics given the dataset is consumer-reported. Thus, these could also affect the algorithms performance in predicting demand and optimising stocks.

### Suggestions for Model Improvements
Integrating supplier-specific MOQs into the model will help better reflect actual purchasing requirements. This would make ordering quantities more realistic and reduce potential overstock.

Instead of a single holding cost rate, we could also try applying variable rates based on product category or turnover rate, since fast-moving items incur different costs than slow-moving ones.

We could potentially differentiate between products in different lifecycle stages (e.g., new launches, growing, mature, declining) to adjust demand forecasts accordingly. Techniques like clustering or time-series decomposition could identify patterns specific to each stage.


# Price Elasticity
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

### Time Period
We chose to calculate price elasticities based on quarterly values for a few reasons:
- Quarterly periods allow for a larger set of historical sale data points, allowing for prices and sales to be more stable and less likely to result in extreme elasticity values. [cite extreme]
- Quarterly analysis allows us to analyse seasonal trends without taking into account minor fluctuations between smaller time periods (days, weeks, month), and reduces noise in our model and predictions.

Thus, we used the mean price per quarter to calculate price change, and the sum of the quantity bought within each quarter to calculate elasticity values. This also means that because we used the sum of quantity sold, elasticity values calculated with this model tend to be larger than usual in magnitude.

### Thresholds
However, certain factors may cause elasticity values to be impossibly high or low (i.e. over a million in absolute value). This could be because of extremely small mean price changes, resulting in an extremely small denominator in the calculation. Another factor could be reporting bias, where the sample of responders have unusual spending behaviour that is not representative of the population, resulting in large changes in quantities purchased.

Due to these reasons, we eliminated the elasticity values that are less than the 5th percentile and more than the 95th percentile to have a more representative dataset when analysing the trends.

# Dynamic Pricing Model
There are various machine learning techniques that can be implemented in developing a dynamic pricing model:
- Gradient Boosting: An ensemble of decision trees sequentially, where each new tree corrects the errors made by the previous ones, optimising for better predictive accuracy.
- Random Forest: An ensemble learning algorithm that constructs a collection of decision trees and combines their predictions to improve accuracy and reduce overfitting.
- Neural Networks: Consists of interconnected layers of nodes that process data, learn patterns, and make predictions or decisions through training on large datasets.

### Model Description
Machine learning techniques plays a crucial role in dynamic price modelling, especially for e-commerce. It allows for the adjustment of prices based on demand forecasting, 
inventory management, price sensitivity of items. 

Preliminary research on the various machine learning techniques above on dynamic pricing models shows that the Gradient Boosting Machines (GBM) emerges as the best performing model due to its ability to capture complex relationships and provide accurate predictions, achieving a low Mean Squared Error (MSE) of 0.012 and a high R2 score of 0.92 on the validation set. 

Gradient Boosting Regressor (GBR) works by sequentially building an ensemble of decision trees, where each new tree aims to correct the prediction errors of the previous trees. It minimises a loss function, like mean squared error by combining the predictions of weak learners, shallow trees, in a "boosting" process, where each tree is trained to reduce the overall error iteratively. The model adjusts by applying gradients of the loss function, gradually improving accuracy with each step, and resulting in a strong predictive model that reduces bias and variance.

### Model Implementation
The gradient boosting regression model is constructed within a pipeline to predict product purchase prices based on features such as demand, category, quantity, elasticity, and competition price.

The process begins by defining `X`, the feature set, which includes details like product demand and competitive pricing, and `y`, the target variable, set as the purchase price per unit. The data is then split into training and test sets, reserving 20% for testing, to ensure that the model’s performance can be evaluated on unseen data.

Next, the code identifies categorical features, such as `Category` and `ASIN/ISBN (Product Code)`, and numerical features like `Demand` and `Quantity`. A `ColumnTransformer` is created to preprocess these features: categorical features are converted to binary columns through one-hot encoding, allowing them to be interpreted numerically, while numerical features are standardised using `StandardScaler` to ensure consistent scaling across all values. This setup optimises the model’s performance and stability.

A `Pipeline` is then built to sequence preprocessing and model training into one structured workflow. Within the pipeline, the gradient boosting regression model is set as the regressor. To ensure model robustness, the code performs 5-fold cross-validation, calculating the Mean Absolute Error (MAE) across five different training/validation splits of the training set. This provides a reliable estimate of the model’s predictive accuracy.

Finally, the pipeline is trained on the entire training set, and predictions are made on the test set. The predicted purchase prices for each item in the test set can then be compared with actual prices to assess accuracy. This structured pipeline approach streamlines preprocessing and model training, creating an efficient, reusable model ready for dynamic price forecasting based on demand and competition.

### Model Performance and Evaluation
Model Performance Metrics:
The Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE) are calculated for the model’s predictions on the test data. The results, Test MAE: 1.718 and Test RMSE: 4.266, indicate that, on average, the model’s predictions deviate by around 1.72 units from the actual price, with larger deviations having more impact on RMSE.

Revenue Calculation:
- Predicted and actual revenues are calculated by multiplying the predicted or actual price by the quantity sold for each product. This is done at both the individual item level and aggregated by each product’s unique identifier `(ASIN/ISBN (Product Code))`, giving a total revenue estimate.
- Summing these revenues across all products shows that the model’s `Total Predicted Revenue` is lower than the `Total Actual Revenue`, suggesting that the predicted prices may be slightly conservative.

Category-wise Error Analysis:
To understand model performance across different product types, the MAE and RMSE are calculated for each product category. The results reveal that errors vary significantly by category. For example:
- Electronics and Computer & Accessories have high MAE and RMSE values, indicating greater prediction deviations, likely due to higher price variability in these categories.
- Grocery, Beauty & Personal Care, and Kitchen & Dining have much lower MAE and RMSE, suggesting the model performs better with less variation in price.
- This breakdown provides insights into categories where the model’s pricing predictions are more or less accurate, which could guide further tuning to improve performance where needed.

### Limitations and Improvements
Model Limitations:
1.	Ignoring Demand Increase from Lower Prices: The model does not account for potential increased demand resulting from lower prices, which could lead to higher revenue. This price elasticity is not fully captured, and as a result, predicted revenue may be lower than actual revenue in certain cases.
2.	Historical Demand Only: The model relies solely on historical demand data, ignoring future demand forecasts or external factors (such as trends, promotions, or seasonality) that could affect demand. This limits its ability to predict revenue during periods of high demand or market fluctuations.
3.	Lack of Inventory Consideration: The model does not incorporate inventory levels, which are crucial for pricing decisions. Products nearing out-of-stock status or overstocked items may require different pricing strategies that are not accounted for.

To improve the model, incorporate demand elasticity to adjust prices based on how demand responds to price changes. Use forecasting methods to predict future demand and consider inventory levels to adjust prices for overstock or low-stock situations. Implement dynamic pricing models that react to real-time factors like demand, competition, and stock levels, and include external variables such as competitor pricing and market trends for a more comprehensive approach.


## Models used to determine the importance of various features affecting delivery time

### Linear Regression
Linear Regression is straightforward, interpretable, and effective for identifying relationships between variables in datasets with a linear trend. It was chosen for predicting continuous variables (e.g., delivery time) where relationships are relatively linear. Linear Regression helps to understand the impact of each feature on the target variable and serves as a good baseline model.

### Decision Tree
Decision Tree is able to capture non-linear relationships and is effective for handling categorical and continuous variables alike. We selected decision tree model to improve predictive accuracy by capturing complex interactions between features, such as time-based patterns or geographic clusters. Decision Trees offer flexibility and can handle a variety of feature types, allowing us to model more complex patterns in the supply chain data.

### Exclusion of Other Models:
Models like Random Forests and Neural Networks were not chosen due to their higher complexity and longer training times, which may not be necessary for this problem given the dataset size and objectives.

## Model Training and Evaluation
We separate the data into training and test sets for evaluating model performance. We used an 80-20 split for training and testing, ensuring that the model learns from a large enough sample while being tested on unseen data.This approach helps prevent overfitting and provides a robust measure of the model’s generalizability.

- **Linear Regression**: Trained on the full feature set, evaluating the relationship between features and the target variable.  
- **Decision Tree**: Trained with a depth parameter to avoid overfitting while capturing complex patterns.  
We used evaluation Metrics like Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE) to assess model performance, focusing on error magnitude and variance. MAE and RMSE provide insights into the model's predictive accuracy and reliability, helping us compare models objectively.

### Results and Interpretation
- **Linear Regression Results**: Provided a good baseline but showed limitations in capturing non-linear relationships.

![](https://drive.google.com/uc?export=view&id=1xkPL7i3RbDltjQw_0JlH2UG4YZlEut4n)
- **Decision Tree Results**: Improved accuracy by handling non-linear patterns, especially with features like Distance_km and Order_Pickup_Lag.
![](https://drive.google.com/uc?export=view&id=1fNLmYr2kfD1HeOPd1JE34fPrRhWPCCVS)

**Feature Importance (for Decision Tree)**:
Identified key features such as Distance_km, Order_Pickup_Lag, and Part_of_Day as strong predictors. Feature importance helps prioritize areas for improvement within the supply chain.

