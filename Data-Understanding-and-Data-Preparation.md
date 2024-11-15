# Data Sources and Collection Methods 
We used a [dataset from Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/YGLYDY). The entire dataset consists of 3 separate csv files: `amazon-purchases.csv`, `survey.csv` and `fields.csv`. 

1. `amazon-purchases.csv` contains purchases data crowdsourced through an online survey from 5027 Amazon.com users in the US, spanning 2018 through 2022. 
2. `survey.csv` includes demographic data and other consumer level variables for each user that was collected through the online survey. 
3. `fields.csv` describes the columns in the `survey.csv` file, where fields/survey columns correspond to survey questions. 

Survey participants were recruited via online research platforms, and had to meet the following requirements: 18 years or older, U.S. resident and English speaker, have an active Amazon account that they could sign into during the survey and which they had been using since 2018. \
For our project, we will only be using `amazon-purchases.csv`. 


We also used a [dataset sourced from Kaggle](https://www.kaggle.com/datasets/sujalsuthar/amazon-delivery-dataset), uploaded by Sujal Suthar, specifically focusing on Amazon delivery data in the United States. The dataset is available as a single CSV file: `amazon_delivery.csv`.

`amazon_delivery.csv` contains data on Amazon delivery orders, including order times, delivery dates, and customer feedback. This dataset reflects real-world delivery information, including delivery times, ratings, and details on order fulfillment. It offers insights into customer satisfaction, delivery punctuality, and potential logistic challenges faced by Amazon in the U.S. region.

Survey participants are not specifically mentioned in the dataset documentation, and details on sampling or recruitment methods are not available, as this dataset is primarily observational and derived from Amazon’s recorded delivery information rather than a user survey.

For our project, we will use `amazon_delivery.csv` exclusively for Subgroup B Question 3.

## `amazon-purchases.csv`
![](https://drive.google.com/uc?export=view&id=1ju-N1TIpBfz6aaPckPpJNcbPW-BKolqW)

Each row in this file corresponds to an Amazon order. Each such row has the following columns:
- **Survey ResponseID**: links a user's survey responses (in `survey.csv`) to their Amazon purchases (in `amazon-purchases.csv`). Randomly generated at the time of data collection.
- **Order date**: Date the item was purchased on Amazon. We assume all items with the same order date were bought in the same transaction. 
- **Shipping address state**: The state the item was delivered to. 
- **Purchase price per unit**: The price of purchasing 1 of the item. 
- **Quantity**: The total number of the item bought by the customer on that day. 
- **ASIN/ISBN (Product Code)**: Amazon Standard Identification Number, a unique block of 10-character code to identify an Amazon product.
- **Title**: The product name as shown on Amazon.com. 
- **Category**: The category the product belongs in. 

## `amazon_delivery.csv`
![](https://drive.google.com/uc?export=view&id=1SJzauBw7Ap3h7TOs5RZVGwzDRKsQ4U98)
![](https://drive.google.com/uc?export=view&id=1uosDkV_2VhVbDU1PkW4bMTu1stFCRXY1)

Each row in `amazon_delivery.csv` corresponds to a unique Amazon order and contains the following key columns:
- **Order_ID**: Unique identifier for each order.
- **Agent_Age**: Age of the delivery agent assigned to the order.
- **Agent_Rating**: Rating or performance score for the delivery agent.
- **Store_Latitude and Store_Longitude**: Geographic coordinates of the Amazon store where the order originated.
- **Drop_Latitude and Drop_Longitude**: Geographic coordinates of the delivery location.
- **Order_Date and Order_Time**: Date and time when the order was placed.
- **Pickup_Time**: Time when the order was picked up for delivery.
- **Weather**: Indicates the weather conditions at the time of the delivery.
- **Traffic**: Represents the level of traffic during the delivery period. 
- **Vehicle**: Specifies the type of vehicle used by the delivery agent.
- **Area**: Describes the type of area in which the delivery occurred.
- **Delivery_Time**: The total time taken for the delivery, likely measured in minutes. 
- **Category**: Specifies the category of the item being delivered.



# Data Cleaning 
We did not use SQL for any of the data cleaning or transformation steps as we found that doing it Python using packages like Pandas, Numpy etc. was sufficient. 

### For `amazon-purchases.csv`
The original purchases data had 1.8k categories as it classifies each item using detailed sub-categories. We chose to re-assign them to [Amazon's main product categories](https://www.ecomengine.com/amazon-categories) by asking ChatGPT to match the current sub-categories into a corresponding main category. 
![](https://drive.google.com/uc?export=view&id=1XzrEgYf9TDLCxduNGKBRipMTIKzQhgsC)

Since the data was collected from U.S. customers who have had an active Amazon account since 2018, we noticed that most of them were active shoppers. In order to reduce skewness of our data and not miss out on our less active customers, we decided to simulate this by sampling out a portion of orders from the original purchases date to be omitted. 

As 20% of Amazon's customer base may not be highly active (Source: ChatGPT), we chose to sample out 20% of our customers and randomly generate a 'last purchase date' for these customers i.e. any purchases they made after this date in the original data will be omitted. 

### For `amazon_delivery.csv`
The original delivery dataset contained some missing values, specifically 54 rows with missing values in the "Agent_Rating" column. To address this, we removed these rows using the dropna() method, as they represented less than 1% of the total data, minimizing the impact on our analysis.

Additionally, we converted the date and time columns to appropriate formats to facilitate easier analysis. The "Order_Date" column was transformed into a datetime format, while "Order_Time" and "Pickup_Time" were converted to datetime objects with a specific time format (%H:%M:%S). This standardization ensures that the dataset is ready for time-based calculations and analysis.

# Feature Engineering and Simulation 
## For Purchases Data

### Prime Membership
We generated a column 'Prime' by random sampling 65% of our customers and assigning them to be Prime members. This is because we found that 65% of U.S. Amazon shoppers were Prime members from this [source by Contimod](https://www.contimod.com/amazon-prime-statistics/). 

We also generated a column 'Free Trial' to indicate if customers continued on with their Prime subscription even after the 30-day free trial upon initial sign-up. We assigned all customers that are already Prime (i.e. 'Prime'==1) to have continued on after the free trial, and for the non-Prime customers, we assigned some of them to have continued with Prime after the trial using a uniform variable with threshold 0.3, in order to ensure that our overall distribution of customers that continue on with Prime after the 30-day trial would be around 70% (as according to this [source](https://www.retaildive.com/news/study-91-of-first-time-amazon-prime-subscribers-renew-for-a-second-year/420225/).

### Discounts 
We simulated a 'Discounts' column, indicating the percentage discount each item was bought with, and varying the discount percentage by when the order was placed (whether it was during an event period i.e Prime Day, Black Friday etc. or not).  
Discounts given during sales period were higher (up to 50%) and discounts on typical days were lower (up to 20%). We based the probability of different percentages of discounts given out from a handful of different sources, which we have included under references.  
![](https://drive.google.com/uc?export=view&id=1OhhCSSTIKqRQh9j3IxG2YDG_1d8Xy45-)
![](https://drive.google.com/uc?export=view&id=19hzrvbpbnTFx9oIn3FlfE6V57cPH0YYB)

### Express Shipping 
We generated a column 'Express Shipping' to indicate if a non-Prime customer paid for express shipping when purchasing an item (All Prime members would have been indicated to have paid for Express Shipping as Prime membership includes express shipping perks). Express shipping refers to [Amazon's expedited shipping option](https://www.amazon.com/gp/help/customer/display.html?nodeId=GY5PQ68HDYSUCY6R), which includes one-day and two-day deliveries. We used a binomial distribution with mean 0.47 to generate, according to this [source](https://www.dropoff.com/blog/retail-delivery-consumer-survey-shoptalk-2018/). 


## For Customers Dataset

### CTC (Click-to-Conversion) Rates
We also simulated the CTC Rates for 5 different types of advertisements: email, display, video, search engine and social media ads. For all of the types, we simulated the data using a beta distribution with mean of 0.047, 0.02, 0.01, 0.025, 0.015 for email, display, video, search engine and social media ads respectively, based on this [source](https://storage.pardot.com/229492/1681250816I9zKAZev/BRB_Traffic_Insights_Guide_3_10_2023.pdf) from Amazon on their traffic insights. We also obtained the average CTC rates for each customer by averaging over all the 5 types of CTC rates.  
For CTC rates that are very low (less than 0.02, 0.01, 0.005, 0.02, 0.01, 0.02 for email, display, video, search engine, social media and average CTC respectively - threshold for low was based on ChatGPT), we decided to set them to 0 for better data visualization in later parts. 

### Cart Abandonment Rate
We simulated the cart abandonment rate of our customers using 2 different beta distributions, each with mean 0.85 and 0.7 to simulate for more hesitant customers and the average customer respectively (source: [this site](https://www.shopify.com/sg/blog/shopping-cart-abandonment) and ChatGPT). 

### Checks Product Reviews
We simulated a column 'Check Review' which indicates if a customer tends to check product reviews before making a purchase, using 3 different uniform distributions with p = 0.3, 0.8 and 0.6 (thresholds from ChatGPT) so that our customer data will have sufficient variation. 

### Refund Rate
We simulated the average refund rate for each customer using 2 different beta distributions with means 0.2 and 0.05 for more varied refund rates between customers that refund more often and a typical customer based on these sources: [source](https://tracefuse.ai/blog/amazon-return-policy/#:~:text=Let%27s%20discuss%20Amazon%27s%20return%20policy,are%20returned%20to%20Amazon%20daily) and ChatGPT). 

### Time in Cart
We generated a column 'Time in Cart' which indicates the average time a product sits in a customers cart before they check it out by using 2 different exponential distributions with mean 35 and 25 to cover both more hesitant buyers and the general customer. (Distribution derived from ChatGPT). 

### Time on Page
We also generated a column 'Time on Page' which indicates the average time a customer spends on a product page before adding it to their cart. We generated the data using 3 different exponential distributions with means 1, 5 and 10, to ensure that we cover the browsing habits of a wide range of customers, based on ChatGPT. 

### RFM 
We obtained the RFM (Recency, Frequency and Monetary value) for every customer. Every customer will have a 3-character RFM score, with the 1st character indicating Recency, 2nd indicating Frequency and last character indicating Monetary. A score of 1 indicates low, 2 indicates medium and 3 indicates high for each category of Recency, Frequency and Monetary. For example, a RFM score of 123 means that customer has low recency, medium frequency and high monetary value. 

- Recency: How long it has been since the last purchase made by the customer 
    - 1: Over a year
    - 2: Over a month but less than a year
    - 3: Less than a month
- Frequency: How often the customer makes purchases on Amazon
    - 1: Less than once per month
    - 2: At least once per month
    - 3: At least once per week
- Monetary: Average order value (AOV) of the customer (i.e. Average value of an order by the customer on Amazon)  
    - 1: below $35
    - 2: $35 to below $65
    - 3: Above $65


### Frequent Category
We engineered a column for 'Category' for each customer, to indicate if a customer has a particular category they frequently purchase from and what category it is. We only looked at customers that have had a total of at least more than 5 items bought, to prevent cases of customers of being wrongly labelled for having a favorite category indicated when they have only made 1 purchase over the span of the 4 years. 


## For Orders Dataset
This dataset was originally `amazon_purchases.csv` and adapted to fit Subgroup B Question 1's requirements. \
Simple data cleaning in the form of dropping the unneeded "Survey ResponseID" column and removing all null values was done prior to feature engineering.  

### Year-Month
The Year-Month pair was extracted from the "Order Date" column in order to group the data to determine monthly sales for the demand forecasting model.

### Year
The year was extracted from the "Order Date" column to facilitate the calculation of number of holidays from 2018 to 2021 for the EDA (more details below).

### Quarter
The quarter that each order date belongs to was extracted from the "Order Date" column so that quarterly aggregation of sales volume can be done for the EDA, where we want to see if there is a quarterly seasonality trend for sales.

### Region
All the US states based on "Shipping Address State" column were grouped into one of the five main regions (Northeast, West, Midwest, Southwest and Southeast) so that the demand forecasting model can predict sales for each product-region combination.


## For Amazon Delivery Data

### Order_Pickup_Lag
We generated a column to capture the time difference between when an order was placed and when it was picked up for delivery. This feature was created by combining the order date and time as well as the pickup time to calculate the total lag in minutes. 

### Distance_km
Using the Haversine formula, we created a column that calculates the distance between the store and the delivery location based on latitude and longitude coordinates. 

### Order_Hour
Extracted the hour from the order timestamp to analyze order timing within the day.

### Order_DayOfWeek
Represents the day of the week on which the order was placed, providing insights into weekly ordering patterns. 

### Part_of_Day
Categorizes each order by the time of day it was placed: Morning, Afternoon, Evening, or Night. 

### Is_Peak_Hour
We introduced an "Is_Peak_Hour" column to indicate whether an order was placed during peak hours (defined as 10 AM to 8 PM). 

### Pickup Lag Categories
To facilitate analysis of delivery times based on pickup delays, we categorized the "Order_Pickup_Lag" into bins, creating a new column, "Pickup_Lag_Category," with labels such as 0-5 min, 5-10 min, 10-30 min, etc.

## For Prices Dataset
This dataset was originally `amazon_purchases.csv` and adapted to fit Subgroup B Question 2.2's requirements. \
Simple data cleaning in the form of dropping the unneeded "Survey ResponseID" and "Shipping Address State" columns and removing all null values was done prior to feature engineering. Products labeled as "Gift Cards" are removed, as they may not provide meaningful data for price sensitivity analysis. Additionally, items that only appear once in the dataset are filtered out, leaving only products with sufficient data for competition analysis.

### Elasticity
Price elasticity is calculated for each product. This feature indicates how sensitive the demand for a product is to price changes, capturing the relationship between price and demand.

### Revenue
Revenue is calculated by multiplying the quantity sold by the price for each row of product. This helps measure the total income generated by each product and provides insights into its financial performance.

### Demand
The total demand for each product is calculated by summing up the quantity sold for each unique product code. This feature provides insight into the overall popularity and sales performance of each product.

### Competition Price
For products in the same category with exactly two entries, the price of one item is set as the competition price for the other. For product groups with more than two items, the competition price is calculated as the median price of the other items in the group. This feature reflects the competitive pricing context for each product.

# Dataset Structure & Data Dictionary
Below, we have the final datasets we will be using for analysis.  
## Purchases Data
This is the main dataset we will be using, with 'Survey ResponseID' as the primary key linking it to the customer data. 
![image](https://github.com/user-attachments/assets/4d8c9920-5271-40b0-9f6b-3c5e446b2e91)

- **Order Date**: Date the item was purchased on Amazon. We assume all items with the same order date were bought in the same transaction. 
- **Purchase Price Per Unit**: The price of purchasing 1 of the item. 
- **Quantity**: The total number of the item bought by the customer on that day. 
- **Shipping Address State**: The U.S. state the item was delivered to. 
- **Title**: The product name as shown on Amazon.com .
- **ASIN/ISBN (Product Code)**: Amazon Standard Identification Number, a unique block of 10-character code to identify an Amazon product.
- **Survey ResponseID**: Unique customer identification number that links a customer's purchasing behaviour in the customers data to their Amazon purchases in this data. 
- **Category**: The category the product belongs in. 
- **Prime**: Whether the customer that bought this item is a Prime member. (1 for 'Prime', 0 for 'Not Prime') 
- **Discounts**: The discount percentage that the item was bought with. 
- **Express Shipping**: Whether the customer paid for express shipping for the item to be delivered. (1 for 'Yes', 0 for 'No') 


## Customers Data
![image](https://github.com/user-attachments/assets/1ac0eef6-4a03-4dee-865f-60c55c4c99ad)

- **Survey ResponseID**: Unique customer identification number that links a customer in this data to their Amazon purchases data. 
- **Prime**: Whether the customer is a Prime member. (1 for 'Prime', 0 for 'Not Prime') 
- **Free Trial**: Whether the customer continued with Prime membership after the initial 30-day free trial. (1 for 'Continued', 0 for 'Did not continue)
- **Email CTC**: The engagement rate of emails for the customer. 
- **Display Ad CTC**: The engagement rate of display ads for the customer. 
- **Video Ad CTC**: The engagement rate of video ads for the customer. 
- **Search Engine Ad CTC**: The engagement rate of search engine ads for the customer. 
- **Social Media Ad CTC**: The engagement rate of social media ads for the customer. 
- **Average CTC**: The average engagement rate for the customer from email, display, video, search engine, and social media ads. 
- **Express Shipping**: The percentage of orders that the customer has bought with express shipping. 
- **Cart Abandonment Rate**: The percentage of carts that have been abandoned by the customer i.e. How likely the customer would pay for express shipping. 
- **Check Review**: Whether the customer typically checks reviews before purchasing products. (1 for 'Yes, 0 for 'No') 
- **Refund Rate**: The percentage of items that the customer has asked for a refund for i.e. How likely the customer would refund an item. 
- **Time in Cart**: The average time the customer leaves a product sitting in their cart before they check it out. 
- **Time on Page**: The average time a customer spends on a product page before adding it to their cart.
- **RFM**: The RFM score of a customer (a score consisting of 3 numbers between 1 to 3 that correspond to Recency, Frequency and Monetary in order). For each R, F and M, 1 indicates a low score, 2 indicates medium and 3 indicates high. 
- **Pct Discount**: The percentage of items the customer has bought using discounts. 
- **Category**: The most frequently purchased from category of the customer (null if they do not have any). 


## Orders Data
![image](https://github.com/user-attachments/assets/63501e48-5a28-4f17-a998-91462f98cc8b)

- **Order Date**: Date the item was purchased on Amazon. We assume all items with the same order date were bought in the same transaction. 
- **Purchase Price Per Unit**: The price of purchasing 1 of the item. 
- **Quantity**: The total number of the item bought by the customer on that day. 
- **Shipping Address State**: The U.S. state the item was delivered to. 
- **Title**: The product name as shown on Amazon.com .
- **ASIN/ISBN (Product Code)**: Amazon Standard Identification Number, a unique block of 10-character code to identify an Amazon product.
- **Category**: The category the product belongs in. 
- **Year-Month**: The year and month that the item was purchased on Amazon.
- **Year**: The year that the item was purchased on Amazon.
- **Month**: The month that the item was purchased on Amazon.
- **Region**: The US region that the item was delivered to.


## Amazon Delivery Data
![](https://drive.google.com/uc?export=view&id=1-bqkESx8o-3Bpy-A9BcI5wXu2OUrUfiD)
![](https://drive.google.com/uc?export=view&id=12SRVTyXBy8wHuEQ81HkBVAbbBVIVJAQN)
![](https://drive.google.com/uc?export=view&id=1GAaZFffD2w6Au0OvtVLcBFIdtOX-T4FA)

- **Order_ID**: Unique identifier for each order.
- **Agent_Age**: Age of the delivery agent assigned to the order.
- **Agent_Rating**: Rating or performance score for the delivery agent.
- **Store_Latitude and Store_Longitude**: Geographic coordinates of the Amazon store where the order originated.
- **Drop_Latitude and Drop_Longitude**: Geographic coordinates of the delivery location.
- **Order_Date and Order_Time**: Date and time when the order was placed.
- **Pickup_Time**: Time when the order was picked up for delivery.
- **Weather**: Indicates the weather conditions at the time of the delivery.
- **Traffic**: Represents the level of traffic during the delivery period. 
- **Vehicle**: Specifies the type of vehicle used by the delivery agent.
- **Area**: Describes the type of area in which the delivery occurred.
- **Delivery_Time**: The total time taken for the delivery, likely measured in minutes. 
- **Category**: Specifies the category of the item being delivered.
- **Order-Pickup Lag**: Time difference (in minutes) between order placement and pickup, used to analyze pickup efficiency.
- **Geographical Distance**: Distance (in km) between store and delivery location, calculated to assess distance impact on delivery time.
- **Time-Based Features**: Extracted order hour, day of the week, and part of the day to understand order timing patterns.
- **Peak Hours**: Indicates if an order was placed during peak times (10 AM to 8 PM) to analyze demand and delivery timing.
- **Day of the Week Analysis**: Average delivery time by day of the week to reveal trends and performance variances.
- **Pickup Lag Categories**: Binned pickup lag times (e.g., 0-5 min, 5-10 min) to analyze delivery times relative to pickup delays.

## Prices Data
![image](https://github.com/user-attachments/assets/f42e6ef9-6512-4129-a4f0-720fe40dc5ea)

- **Order Date**: Date the item was purchased on Amazon. We assume all items with the same order date were bought in the same transaction. 
- **Purchase Price Per Unit**: The price of purchasing 1 of the item. 
- **Quantity**: The total number of the item bought by the customer on that day. 
- **Title**: The product name as shown on Amazon.com .
- **ASIN/ISBN (Product Code)**: Amazon Standard Identification Number, a unique block of 10-character code to identify an Amazon product.
- **Category**: The category the product belongs in. 
- **Elasticity**: The price elasticity of the product.
- **Revenue**: Total revenue for the individual product.
- **Demand**: The total demand for the product.
- **Competition Price**: The price of competing products.