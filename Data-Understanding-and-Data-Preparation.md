# Data sources and collection methods 
We used a [dataset from Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/YGLYDY). The entire dataset consists of 3 separate csv files: amazon-purchases.csv, survey.csv and fields.csv. 

1. _amazon-purchases.csv_ contains purchases data crowdsourced through an online survey from 5027 Amazon.com users in the US, spanning 2018 through 2022. 
2. _survey.csv_ includes demographic data and other consumer level variables for each user that was collected through the online survey. 
3. fields.csv describes the columns in the survey.csv file, where fields/survey columns correspond to survey questions. 

Survey participants were recruited via online research platforms, and had to meet the following requirements: 18 years or older, U.S. resident and English speaker, have an active Amazon account that they could sign into during the survey and which they had been using since 2018.

We will only be using amazon-purchases.csv for our project. 

## amazon-purchases.csv
![](https://drive.google.com/uc?export=view&id=1ju-N1TIpBfz6aaPckPpJNcbPW-BKolqW)

Each row in this file corresponds to an Amazon order. Each such row has the following columns:
- **Survey ResponseID**: links a user's survey responses (in _survey.csv_) to their Amazon purchases (in _amazon-purchases.csv_). Randomly generated at the time of data collection
- **Order date**: Date the item was purchased on Amazon. We assume all items with the same order date were bought in the same transaction. 
- **Shipping address state**: The state the item was delivered to. 
- **Purchase price per unit**: The price of purchasing 1 of the item. 
- **Quantity**: The total number of the item bought by the customer on that day. 
- **ASIN/ISBN (Product Code)**: Amazon Standard Identification Number, a unique block of 10-character code to identify an Amazon product
- **Title**: The product name as shown on Amazon.com 
- **Category**: The category the product belongs in. 


# Data cleaning 
The original purchases data had 1.8k categories as it classifies each item using detailed sub-categories. We chose to re-assign them to [Amazon's main product categories](https://www.ecomengine.com/amazon-categories) by asking ChatGPT to match the current sub-categories into a corresponding main category. 
![](https://drive.google.com/uc?export=view&id=1XzrEgYf9TDLCxduNGKBRipMTIKzQhgsC)

Since the data was collected from U.S. customers who have had an active Amazon account since 2018, we noticed that most of them were active shoppers. In order to reduce skewness of our data and not miss out on our less active customers, we decided to simulate this by sampling out a portion of orders from the original purchases date to be omitted. \
As 20% of Amazon's customer base may not be highly active (Source: ChatGPT), we chose to sample out 20% of our customers and randomly generate a 'last purchase date' for these customers i.e. any purchases they made after this date in the original data will be omitted. 


# Feature engineering techniques
## Prime Membership
We generated a column 'Prime' by random sampling 65% of our customers and assigning them to be Prime members. This is because we found that 65% of U.S. Amazon shoppers were Prime members from this [source] by Contimod(https://www.contimod.com/amazon-prime-statistics/). 

We also generated a column 'Free Trial' to indicate if customers continued on with their Prime subscription even after the 30-day free trial upon initial sign-up. We assigned all customers that are already Prime (i.e. 'Prime'==1) to have continued on after the free trial, and for the non-Prime customers, we assigned some of them to have continued with Prime after the trial using a uniform variable with threshold 0.3, in order to ensure that our overall distribution of customers that continue on with Prime after the 30-day trial would be around 70% (as according to this [source](https://www.retaildive.com/news/study-91-of-first-time-amazon-prime-subscribers-renew-for-a-second-year/420225/).

## Discounts 
We simulated a 'Discounts' column, indicating the percentage discount each item was bought with, and varying the discount percentage by when the order was placed (whether it was during an event period i.e Prime Day, Black Friday etc. or not).  
Discounts given during sales period were higher (up to 50%) and discounts on typical days were lower (up to 20%). We based the probability of different percentages of discounts given out from a handful of different sources, which we have included under references.  
![](https://drive.google.com/uc?export=view&id=1OhhCSSTIKqRQh9j3IxG2YDG_1d8Xy45-)
![](https://drive.google.com/uc?export=view&id=19hzrvbpbnTFx9oIn3FlfE6V57cPH0YYB)

## CTC (Click-to-Conversion) Rates
We also simulated the CTC Rates for 5 different types of advertisements: email, display, video, search engine and social media ads. For all of the types, we simulated the data using a beta distribution with mean of 0.047, 0.02, 0.01, 0.025, 0.015 for email, display, video, search engine and social media ads respectively, based on this [source](https://storage.pardot.com/229492/1681250816I9zKAZev/BRB_Traffic_Insights_Guide_3_10_2023.pdf) from Amazon on their traffic insights. We also obtained the average CTC rates for each customer by averaging over all the 5 types of CTC rates.  
For CTC rates that are very low (less than 0.02, 0.01, 0.005, 0.02, 0.01, 0.02 for email, display, video, search engine, social media and average CTC respectively - threshold for low was based on ChatGPT), we decided to set them to 0 for better data visualization in later parts. 

## Express Shipping 



# Final dataset structure 

# Data dictionary
