# Data sources and collection methods 
We used a [dataset from Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/YGLYDY). The entire dataset consists of 3 separate csv files: amazon-purchases.csv, survey.csv and fields.csv. 

1. _amazon-purchases.csv_ contains purchases data crowdsourced through an online survey from 5027 Amazon.com users in the US, spanning 2018 through 2022. \
2. _survey.csv_ includes demographic data and other consumer level variables for each user that was collected through the online survey. \ 
3. fields.csv describes the columns in the survey.csv file, where fields/survey columns correspond to survey questions. 

We will only be using amazon-purchases.csv and survey.csv for our project. 


# Data dictionary 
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

## survey.csv



# Data exploration findings

# Data cleaning processes


# Feature engineering techniques

# Final dataset structure 
