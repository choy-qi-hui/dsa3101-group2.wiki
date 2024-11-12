# What are the key factors influencing customer purchasing behavior?
## EDA
------ deb this part is for u thank u ! --------



## Customer segments
In order to improve our performance, enhance customer satisfaction and increase revenue, we need to know our customer base well. Previously, we have identified the following key factors that influence customer purchasing behaviour: 

- Affordability of products 
    - Availability of discounts for customers 
    - Pricing of products 
- Convenience of purchasing process
    - Whether it is easy for customers to feel incentivized to add products to cart and check out 
    - Efficiency in delivery process to reach customers as soon as possible 
- Necessity of item 
    - Shipping speed: Whether the customer would be willing to pay to receive the item faster 
- Level of concern over quality 
    - Duration the customer spends on a product page assessing the item, checking reviews 
- Level of hesitation in decision-making
    - Duration of items being left in carts but not being checked out 
    - Likelihood of refunding items after purchase
- Category of product
    - Whether it is a perishable necessity e.g. groceries or seasonal items like clothing etc. 
- Engagement potential of marketing channels and promotions 
   - Customers' preferred form of promotional outreach and advertisements 
   - Period of sales and special events  


By setting thresholds on different metrics we derived from the key factors, we have identified 8 customer segments, namely: urgent, impulse, indecisive, category driven, price sensitive/discount hunters, engaged customers, monetarily high value customers and frequency high value customers. Each customer can potentially fall into more than one of these categories (i.e. a customer can be both an indecisive and price sensitive). 

### 1. Urgent customers
Urgent customers are more inclined to pay for express shipping and tend to complete purchases quickly without leaving items in their carts over extended periods of time. About 23% of our customers fall into this category. 

Metrics:
- paid for express shipping for over half of their orders ('Express Shipping' >= 0.5) 
- items in their cart will be checked out within 20 mins on average ('Time in Cart' <= 20)   

We chose to omit Prime members from this category as Prime membership already includes express shipping by default, hence customers would not need to pay additional costs for express shipping. 


### 2. Impulsive customers
This group of customers exhibit fast purchasing behaviour with limited product evaluation before checking out, and are more likely to refund their purchases due to post-purchase regret. About 36% of our customers fall into this category. 

Metrics:
- items in their cart will be checked out within 20 mins on average ('Time in Cart' <= 20)  
- only looks at the product page for 2.5 mins or less on average before adding an item to cart ('Time on Page' <= 2.5)
- do not check product reviews before purchasing an item ('Check Review' == 0) 
- have a high refund rate of more than 0.05 ('Refund Rate' > 0.05)


### 3. Indecisive customers
Indecisive customers are more cautious, with a tendency to delay making their purchases or even abandon their carts altogether. They hesitate before finalizing purchases, and will make more informed purchasing decisions by relying on other customer feedback. About 13% of our customers fall into this category. 

Metrics:
- High cart abandonment rate of more than 0.75 i.e. more likely to abandon their carts without checking out ('Cart Abandonment Rate' >= 0.75)
- check product reviews before purchasing an item ('Check Review' == 1)
- looks at the product page for 7 mins or more on average before adding an item to cart ('Time on Page' >= 7)
- items in their cart will be checked out after 30 mins on average ('Time in Cart' >= 30) 


### 4. Category-driven customers
These customers have a preferred product category they like to purchase from on Amazon, and they purchase from this category more than half of the time. About 13% of our customers fall into this category. 

Metrics: 
- has a particular category that appears in more than 50% of all items bought by the customer ('Category' not null) 


### 5. Price-sensitive customers
This group of customers prioritize affordability and will attempt to maximize savings while shopping by utilizing discounts as often as they can. About 70% of our customers fall into this category. 

Metrics: 
- More than 40% of their total items were bought with discounts ('Pct Discount' >= 0.4)


### 6. Engaged customers
Engaged customers demonstrate a higher likelihood of purchasing after interacting with at least one type of promotion or advertisement (either by email, display ads, video ads, search engine ads or social media ads), making them highly responsive to various advertising formats. About 87% of our customers fall into this category. 

Metrics:
As long as they fulfill any one or more of the following:
- Likely to make a purchase after receiving a promotional email ('Email CTC' >= 0.02) 
- Likely to make a purchase after viewing a display ad ('Display Ad CTC' >= 0.01)
- Likely to make a purchase after watching a video ad ('Display Ad CTC' >= 0.005)
- Likely to make a purchase after viewing a search engine ad ('Search Engine Ad CTC' >= 0.02)
- Likely to make a purchase after viewing a social media ad ('Social Media Ad CTC' >= 0.01)


### 7. High value customers (Monetary) 
This group of high value customers are huge spenders that have an Average Order Value (AOV) of $65 and above. They contribute significantly to revenue generation due to their large spending that is much greater than the average customer. About 25% of our customers fall into this category.  

Metrics: 
- Has a high score (i.e. 3) for Monetary in their RFM score (RFM == "_ _ 3", where the _ can be any number from 1 to 3 for Recency and Frequency)


### 8. High value customers (Frequency) 
This group of high value customers are very frequent shoppers that make purchases at least once a week on Amazon. Their consistent purchasing behaviour provides a reliable source of revenue. About 25% of our customers fall into this category.  

Metrics: 
- Has a high score (i.e. 3) for Frequency in their RFM score (RFM == "_ 3 _", where the _ can be any number from 1 to 3 for Recency and Monetary)

Note that a customer can be both high value for frequency and monetary. 


# How can we improve customer retention and lifetime value?



# What are the most effective marketing channels and campaigns? 
