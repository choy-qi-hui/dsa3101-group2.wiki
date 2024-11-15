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