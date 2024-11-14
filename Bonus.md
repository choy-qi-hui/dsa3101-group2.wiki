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

The data dictionary for this dataset can be found [here](). 



- carried out SMOTE (Synthetic Minority Oversampling Technique) as we had an imbalance in data where majority of the customers were non-VIP 
** only did SMOTE on training set after train-test-split to prevent data leakage into the test set!!!! 




2. Evaluation and additional feature engineering
    - features considered
    - results
    - Analytical findings (if have)
    - (Future work) Additioal features to be considered
3. (Future work) Churn analysis for potential VIP customers
    - Redefining churn
    - Identify common trends in churning potential VIP customers
4. (Future work) Understanding 


body paragraph
3.
Stricter at-risk and churn definition compared to normal customers for potential VIP customers as it is more punishing to lose them




# Product Recommendation System