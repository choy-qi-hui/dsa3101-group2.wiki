### 2. Model Training
We chose to experiment with both logistic regression and random forests for our classification task of predicting potential VIP customers. Logistic regression is [particularly effective](Logistic regression is particularly effective for binary classification problems) for binary classification problems (in this case whether a customer is likely to become a VIP or not), and it is also simple to interpret. In comparison, we also considered random forest, which is a more robust model for non-linear data. Since random forest combines the outputs of multiple trees, it tends to be more accurate and less prone to overfitting, as cited [here](https://aiml.com/what-are-the-advantages-and-disadvantages-of-random-forest/). 

To evaluate model performance, we focused on precision, recall, and ROC-AUC instead of overall accuracy. Since our dataset was imbalanced, only using accuracy as an evaluation can be misleading, as the model could achieve high accuracy by simply predicting the majority class (non-VIPs) and ignoring the minority class. 

We split the dataset into 70-30, where 70% of the data is used to train the model and the remaining 30% is kept aside to test its performance. 

### 3. Model Evaluation
1: Potential VIP customer

0: Not potential VIP customer

Logistic Regression   
Confusion matrix:   
![image](https://github.com/user-attachments/assets/67b8b215-703b-4088-bac5-b5e2345b3645)

Precision and recall:   
![image](https://github.com/user-attachments/assets/90132887-2c34-403c-80cf-c84ec0e30083)

ROC-AUC:   
![image](https://github.com/user-attachments/assets/f2c91e53-c860-4c42-929a-442a3673fce2)

Random Forest    
Confusion matrix:  
![image](https://github.com/user-attachments/assets/f245cece-e964-4d26-a10c-2f6a7fcbb1f7)

Precision and recall:   
![image](https://github.com/user-attachments/assets/21f58bb6-6ffe-4abc-bf72-a038305f2af4)

ROC-AUC:   
![image](https://github.com/user-attachments/assets/fc1b1e88-9cb7-42d6-86c6-e9dd21c1ab42)

For the random forest model, it seems to perform better than logistic regression in precision but poorer in recall for predicting VIP customers. The logistic regression model has a low precision score, meaning it is overly optimistic and will predict more customers as potentially VIP. For a better and more comprehensive evaluation, we will also conduct 10-fold cross validation for both models. 

![image](https://github.com/user-attachments/assets/3cf9c72c-631b-43d4-b1b1-9bedefedd27e)
![image](https://github.com/user-attachments/assets/40146361-c69e-4b61-b991-ebc520a0eb85)

Despite having a slightly lower ROC-AUC score, it seems like random forest performs much better in both precision and recall than logistic regression. 
We will settle on random forest for our prediction model. 

## Future work on improving our prediction model 
As our model is currently only a simple one that requires the first 3 months of data from a customer to make predictions, we plan to implement additional features and improve on our model further via the methods mentioned [here](https://github.com/choy-qi-hui/dsa3101-group2/wiki/Future-Work#improving-on-vip-prediction-model) in the Future Works section. 

## Challenges encountered
One of the challenges we had encountered was the imbalance in our dataset. Our initial dataset was skewed towards non-VIP customers, hence when we first trained the models, the outputs were not predicting any customers to be potential VIPs at all, which we did not want as it meant that potential valuable customers could be slipping through. Hence, we ultimately decided on using SMOTE to oversample, and after using the test data on the models, there was an improvement in prediction. 
