# How Can We Implement A Product Recommendation System To Increase Cross-Selling and Upselling? 
## Why should we implement a product recommendation system?
  - Improve customer value and satisfaction
    - Cross-selling: Recommending products based on customer historical purchases
      - Time to recommend: When customer opens Amazon
    - Upselling: Recommending similar products that are more likely to be purchased by the customer compared to the current product they are considering
      - Time to recommend: When customer is viewing a product page
  - Reducing churn rate of indecisive customers
    - Indecisive customers use Amazon due to its convenience in comparing across many different instances of the same product or just mindlessly scrolling through products without knowing what product they are searching. One possible reason for churning is due to the long amount of time spent comparing and viewing many products without making a purchase, eventually leading up to inactivity. To resolve this, we want to help them make the decision by recommending to them what we think they would like to buy.
  - Reducing refund rates of customers and support impulsive purchasing behaviour
    - Impulsive customers use Amazon due to the instant gratification they gain from their impulsive purchases. However, an issue that arises is that they have high refund rates possibly due to post purchase regrets. This also demotivates future impulsive purchasing behaviour, leading up to a drop in purchasing frequency and customer value. We want to reduce the refund rate while also support their impulsive purchasing behaviour. This can be achieved by recommending products that they might be more interested in buying based on other customer's transactions which does not lead to a refund.



In cross selling product recommendations, we aim to introduce complementary products to the customer. To perform this, we first perform data preprocessing:
1. Market basket analysis is a technique used to analyse past customer transactions to form rules on what subcategories are most commonly purchased together.
2. After obtaining the set of rules, we then identify the customer's frequently purchased subcategory and identify the subcategory that they will most likely be interested in purchasing a product from.
3. Identify the top 3 most commonly bought items in the subcategory and recommend it to the customer.

In upselling product recommendations, we aim to introduce similar products that the customers are likely to prefer over the current product they are viewing. This will improve our customer satisfaction and also potentially reduce churn rate and boost customer value in the long run. The following are the steps for our algorithm:
1. Identify the category of the item
2. Using the item description of the product, we will compute the cosine similarity scores of each product and take the products with the top 20 highest similarity scores
3. Based on the type of our customer we identified using the customer segmentation model in Subgroup A Q1, we will rank the products to recommend accordingly:
    - Price sensitive customers: Output the 3 cheapest products out of the 20 most similar products
    - Customer values quality: Output the 3 highest rated products out of the 20 most similar products
    - Customer prefers frequently purchased products: Output the 3 products with highest purchase count out of the 20 most similar products
    - No preference: Output the 3 products with the highest similarity score

By ensuring that our recommendations are adjusted to our customer's interest, we can boost the effectiveness of our recommendation system and hence improve customer satisfaction and value.

We are expecting that the revenue increase from product recommendations will be 10% - 30% according to ChatGPT.


# What Is The Potential Of Using Natural Language Processing To Analyze Customer Reviews and Feedback?

## Implement sentiment analysis on customer reviews.
To understand the sentiments of customer reviews, we have used a [Kaggle dataset](https://www.kaggle.com/datasets/cynthiarempel/amazon-us-customer-reviews-dataset/data) containing Amazon US customer reviews from 1995 to 2015. From our analysis in customer behavior and analysis it was shown that a large proportion of purchases were from the electronics category. Hence, it would make the most sense for us to analyze customer reviews for products in the electronics section. Nonetheless, the code can be easily tweaked to accommodate reviews from other categories as necessary. 

### Description 
Firstly, we have to understand the dataset.  

Datatype:  
<img width="269" alt="Screenshot 2024-11-15 at 5 32 21 PM" src="https://github.com/user-attachments/assets/90095733-c582-4e28-ba88-5398cf18a530">

Count of star ratings:  
<img width="136" alt="Screenshot 2024-11-15 at 5 34 01 PM" src="https://github.com/user-attachments/assets/4c0d3202-920f-4df3-9bfe-cbd6df724546">  
![image](https://github.com/user-attachments/assets/44abfd4a-0ec4-4c5a-aac6-a8942a210777)

We have decided to do segmentation of reviews by star ratings as the sentiments do differ widely for a 1 star review versus a 5 star review.  

1-2 Stars Group:  
The 1-2 star ratings represent the most critical feedback, often indicating significant dissatisfaction with the product. By having this group of ratings, we can focus on identifying specific issues and areas of improvement. Having a group that is mostly negative feedback will highlight customer pain points and complaints that are less likely to be present in other groups. Improving issues within this group will have the most significant impact as it can let customers know that their concerns are being heard, and can make them more willing to purchase again if the issues are fixed. This can directly target the customer churn issue.  

3 Stars Group:  
The 3 star rating reviews often reflect neutral or mixed feelings with the product, where customers may have both positive and negative opinions of the product. Having this group will acknowledge that there is a middle ground on reviews, rather than taking it as a black and white binary review which is not realistic. These reviews also tend to be [more balanced and less emotionally driven](https://stampede.ai/blog/why-3-star-reviews-actually-matter-more), which can garner more insights. Similar to 1-2 Star reviews, we can understand how we can improve the product and service to get these customers from having adequate experience to a good experience similar to 4-5 stars reviews.  

4-5 Stars Group:  
The 4-5 star rating reviews represent positive feedback, with customers being satisfied and happy with the purchase of their product. These reviews likely highlight the good experience of buying and using the product, and how the product meets or even exceeds their expectations. They are useful to understand what product strengths to maintain and keep, even when creating newer renditions or editions of the product so as to keep satisfaction from these customers.  

### General Data Cleaning

Here are the data cleaning steps taken:  
* Keeping only verified purchases  
* Keeping only reviews from 2015 for most recent sentiments  
* Removing default headlines such as “One Star” and “Five Stars” as it does not provide any additional sentiments  
* Combining review headline and review body, as we can gain sentiments from both columns

### Data Preprocessing NLP

At this step, we delve more into cleaning the sentiment texts to keep mainly insightful data texts:  
* Change all letters to lowercase, remove all special characters
* Using NLTK stopwords library to remove stopwords from the reviews
* Removing url, hashtags, numbers, newlines, extra spaces, removing empty entries
* Using Word Net Lemmatizer to standardize texts and Word Tokenize to split reviews into individual words
* Since there were many reviews, we removed reviews with length less than 5 words and more than 100 words, as reviews with less than 5 words are more likely to lack meaningful content, while reviews with more than 100 words may go into irrelevant  details of the product.  Sticking to concise reviews can allow for us to keep more insightful and to-the-point reviews.

### Trends

We will be selecting a random 20000 reviews from each group. Reducing the dataset to 20000 reviews per group allows for efficient processing while maintaining a representative sample of each review rating group. We find that this sample size is large enough and sufficient to capture key sentiment patterns within each group, ensuring the findings remain meaningful without the need to process a really large dataset as electronics4 dataset is currently at more than half a million reviews.  

When analyzing trends for each group, we count the number of words and sort them in descending order. Those with count less than 500 will be removed, and the remaining words will be visualized in a word cloud. Top 10 words will be compiled and visualized in a pie chart and a bar chart.  

**4-5 Star Ratings**  
Word cloud:  
![image](https://github.com/user-attachments/assets/b929e332-f69e-4eb8-81be-6b6bf49aa4e4)

Top 10 words:  
<img width="124" alt="Screenshot 2024-11-15 at 6 02 25 PM" src="https://github.com/user-attachments/assets/21c15633-2f0b-468f-a85b-326d2c67209e">

Pie chart:  
![image](https://github.com/user-attachments/assets/eb374e9f-7e47-4f48-8cca-5bcf0d0e59f6)

Bar chart: 
![image](https://github.com/user-attachments/assets/8f669700-5044-4dfe-8bb1-aebd26c762ee)
 
**Sentiment Analysis for positive rated reviews**   
From the findings, it can be inferred that with positive ratings come positive sentiments on the products. These words have high word count and we can assume that:  

"sound" - customers find that the electronic (audio electronic) has good sound quality  
"price" - customers find that the electronic is well-priced and value for money   
"cable" and "battery" - though lower in the word count list, it can be likely be said that some customers find that the electronics to have good cables and good battery life  

**3 Star Ratings**  
Word cloud:  
![image](https://github.com/user-attachments/assets/d95a1063-9f0d-4a83-9e82-1755d48f125d)

Top 10 words:  
<img width="125" alt="Screenshot 2024-11-15 at 6 11 51 PM" src="https://github.com/user-attachments/assets/1df29ea9-7001-423c-b8e0-8305f7f6e3e8">

Pie chart:  
![image](https://github.com/user-attachments/assets/9cff7fe4-2e66-49a1-9710-314b4c59eb2b)

Bar chart:  
![image](https://github.com/user-attachments/assets/6dc2deaf-2449-4bf7-a5eb-4f99c9869e2e)

**Sentiment Analysis for mid rated reviews**  
From the findings, it can be inferred that with mid ratings come neutral and both positive and negative sentiments on the products. These words have high word count and we can assume that:  

"sound" - customers find that the electronic (audio electronic) has good enough sound quality  
"work" - customers find that the electronic works as intended  
"quality" - customers find that the electronic is of good/bad quality  
"time" - though lower in the word count list, it can be likely be said that some customers have opinions on the time taken for delivery  

**1-2 Star Ratings**  
Word cloud:  
![image](https://github.com/user-attachments/assets/716cedd2-9821-4a8d-96f5-26f489ba4fe8)

Top 10 words:  
<img width="122" alt="Screenshot 2024-11-15 at 6 06 00 PM" src="https://github.com/user-attachments/assets/38b23976-2d95-47f1-93be-0b64302e2459">

Pie chart:  
![image](https://github.com/user-attachments/assets/6573b892-fe1a-484a-8683-40e550fbf277)

Bar chart:   
![image](https://github.com/user-attachments/assets/dabef8f7-9ff2-4feb-927a-59d4aed38bd2)  

**Sentiment Analysis for low rated reviews**  
From the findings, it can be inferred that with low ratings come negative sentiments on the products. These words have high word count and we can assume that:  

"work" - customers find that the electronic does not work or works poorly
"sound" - customers find that the electronic (audio electronic) has poor sound quality  
"quality" - customers find that the electronic is of poor quality  
"time", "use" and "month" - though lower in the word count list, it can be likely be said that some customers find that the delivery was very slow or that they had poor experience using the product  

## Identify common issues and suggestions from customer feedback  
The sentiment analysis across different rating categories reveals distinct patterns in customer feedback that highlight both positive attributes and common issues with the electronics.  

For high rating reviews, customers are generally satisfied with the product's sound quality, pricing, and overall value for money, indicating that these attributes meet or exceed expectations. Positive mentions of cable and battery life, though less frequent, suggest that these features also contribute to customer satisfaction.  

For mid rating reviews, they offer a blend of positive and neutral feedback. Customers note that the electronics generally work as expected and have adequate sound quality. However, comments on quality and delivery time reflect mixed sentiments, indicating areas where customer expectations may be met inconsistently, leading to moderate satisfaction.  

For low rating reviews, they emphasize issues with the electronics' functionality, sound quality, and overall quality. High-frequency mentions of terms like work and quality reveal dissatisfaction, with customers indicating that the products either do not work as expected or lack durability. Additionally, mentions of time, use, and month in this category suggest complaints regarding delivery delays or poor experience with the product over time.  


Overall, this analysis highlights key areas for improvement, such as enhancing product durability, refining audio quality for consistency, and addressing delivery timelines. Addressing these issues could help reduce negative feedback and improve customer satisfaction across all rating categories.  

