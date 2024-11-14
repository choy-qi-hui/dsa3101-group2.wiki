# Predictive model for identifying potential VIPs

## Potential of identifying potential VIP customers
Early identification of customers can allow us to prioritise the needs of VIP customers, improving potential VIP customer retention rates and also increasing conversion rates of VIP customers. By identifying them early, we are able to tailor more VIP-specific approaches for these customers and maximize our long-term profitability from them.  

Additionally, early identification of our potential VIP customers can help prevent them from churning as we can take more attentive measures to make sure their needs are being met early on. When targeted with the right resources and shopping experience, we can maximise these customers' potential to become our best revenue drivers. 


## Roadmap for identifying potential VIPs

### Creating model to predict VIP customers
We defined a VIP customer to be a customer whose RFM score is '333' (i.e. has made a recent purchase, purchases frequently, and spends a lot) at the 1 year mark since their very first purchase. Our model is currently able to predict if a customer would potentially become a VIP 1 year from their first ever purchase, using just the first 3 months of their purchasing data. 

Eventually we hope for our model to be able to carry out real-time predictions of potential VIP customers upon their first purchase, instead of the first 3 months. We further elaborate on this [here]() under the Future Works section. 

#### 1. Data Preprocessing 
We used the [Purchases and Customers datasets](https://github.com/choy-qi-hui/dsa3101-group2/wiki/Data-Understanding-and-Data-Preparation#dataset-structure--data-dictionary), as well as [`survey.csv`](https://github.com/choy-qi-hui/dsa3101-group2/wiki/Data-Understanding-and-Data-Preparation#data-sources-and-collection-methods). After filtering to keep only orders within 1 year from each customer's first purchase date, we evaluated the RFM scores of customers at the 1-year mark, and labelled those with scores of '333' as VIP customers. We then filtered for orders bought by customers within the first 3 months since their first purchase, and evaluated their RFM at the 3-month mark as well. However, for the 3-month mark, we left the RFM values in its raw values for model training instead of binning them into '1', '2' and '3'. 

After obtaining additional customer demographics from `survey.csv` such as their income group, we now have this dataset ready for use: 

![image](https://github.com/user-attachments/assets/05d54dc1-ef37-439f-9e3a-c6552e97f8a1)

- **Survey ResponseID**: Unique customer identification number of each customer. 
- **Recency**: Number of days ago since the customer's last order (from the 3-month mark since their first purchase) 
- **Frequency**: How often the customer makes an order (Average no. of days between each order)
- **Monetary**: Average order value (AOV) of the customer
_The 'Recency', 'Frequency' and 'Monetary' columns here are referring to at the 3-month mark_
- **RFM_1year**: The RFM score of a customer at the 1-year mark
- **VIP**: Whether a customer is considered a VIP customer at the 1-year mark (0 for 'Not VIP', 1 for 'VIP') 
- **Q-demos-income**: The income group the customer belongs to. 
- **Q-amazon-use-howmany**: No. of people sharing the same Amazon account together with the customer who owns the Amazon account
- **Q-amazon-use-hh-size**: No. of people living in the same household as the customer who owns the Amazon account
- **Q-demos-state**: The U.S. state the customer lives in. 

The features we considered for use in the prediction model were: Recency, Frequency, Monetary, Q-demos-income, Q-amazon-use-howmany, Q-amazon-use-hh-size and Q-demos-state.  
We used the LabelEncoder and StandardScaler from Scikit-Learn to encode the categorical features ('Q-demos-income', 'Q-amazon-use-howmany', 'Q-amazon-use-hh-size', 'Q-demos-state') and scale them for model training. 

We noticed that our data currently only has a small proportion of customers that are VIP. To fix this imbalance in our data, we decided to apply SMOTE (Synthetic Minority Oversampling Technique) to oversample for more VIP customers. However, we took note to only apply SMOTE on the training data set after carrying out our train-test-split on the entire data, so as to prevent data leakage into our test set. 


#### 2. Model Training
We chose to experiment with both logistic regression and random forests for our classification task of predicting potential VIP customers. Logistic regression is [particularly effective](Logistic regression is particularly effective for binary classification problems) for binary classification problems (in this case whether a customer is likely to become a VIP or not), and it is also simple to interpret. In comparison, we also considered random forest, which is a more robust model for non-linear data. Since random forest combines the outputs of multiple trees, it tends to be more accurate and less prone to overfitting, as cited [here](https://aiml.com/what-are-the-advantages-and-disadvantages-of-random-forest/). 

To evaluate model performance, we focused on precision, recall, and ROC-AUC instead of overall accuracy. Since our dataset was imbalanced, only using accuracy as an evaluation can be misleading, as the model could achieve high accuracy by simply predicting the majority class (non-VIPs) and ignoring the minority class. 

We split the dataset into 70-30, where 70% of the data is used to train the model and the remaining 30% is kept aside to test its performance. 

#### 3. Model Evaluation












    - (Future work) Additioal features to be considered
3. (Future work) Churn analysis for potential VIP customers
    - Redefining churn
    - Identify common trends in churning potential VIP customers
4. (Future work) Understanding 


body paragraph
3.
Stricter at-risk and churn definition compared to normal customers for potential VIP customers as it is more punishing to lose them




# Product Recommendation System