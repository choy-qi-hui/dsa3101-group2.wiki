# What are the key factors influencing customer purchasing behavior?
## EDA
The monthly revenue graph shows a general increase from 2018 to 2021 but revenue stagnates after 2021. 
![month rev](https://github.com/user-attachments/assets/a3c2cfe9-b457-458f-bcb7-4e4882910b6d)

Revenue growth graph for the first 10 months across 2019 to 2022. Note that only the first 10 months are used as there is no data after October 2022. There is a large growth of revenue from 2019 to 2020, probably due to the coronavirus where more people are staying home and purchasing via ecommerce platforms. Revenue growth is negative in 2022. 
![sales](https://github.com/user-attachments/assets/e66cf22e-2fa2-45c0-ae08-9f9064d9da25)

65% of customers are Prime Users
![1](https://github.com/user-attachments/assets/e0e67f3b-61f2-457f-b586-f2ed698f0779)

Cart abandonment rate peaks around 0.72. It has a slightly left skewed distribution graph. 
![cart](https://github.com/user-attachments/assets/024734c8-d25a-4173-aff9-d16c309b7467)

51.0% of customers check reviews
![rev](https://github.com/user-attachments/assets/97876f7f-16d0-495d-b009-293e5b86432e)

89.5% of customers have used free trial 
![trial](https://github.com/user-attachments/assets/dec6aaee-1949-4d47-9e8c-4a7e500b65cc)

Percentage of discounted items bought peaks around 0.4
![disc](https://github.com/user-attachments/assets/c3f0226f-1f66-4c23-83d8-92f6de003de5)

Refund rate peaks around 0.2. It has a right skewed distribution graph.
![refund](https://github.com/user-attachments/assets/e0354204-cc00-4631-a3ab-72b539e86a7a)

Top 3 categories that appear in more than half of customers’ transactions are electronics, “health, household personal care” and “clothing, shoes and jewellery”.
![cat](https://github.com/user-attachments/assets/e469413f-3056-4265-80d5-d5d5ecd97301)

Number of transactions with customers paying for express shipping peak at around 0.5.
![express](https://github.com/user-attachments/assets/2f45c0f4-a80e-4f84-9b0b-c5d9691a4081)

All CTC values are right skewed. 
![ctc](https://github.com/user-attachments/assets/cf0ef2bf-65c7-4057-9ee1-61b57980aae9)

Time in cart is a right skewed distribution and peaks around 10.
![tic](https://github.com/user-attachments/assets/291e7a3b-ffde-4840-b7e7-c4cf8fab06d1)

Time on page is a right skewed distribution and peaks around 2.
![top](https://github.com/user-attachments/assets/4b280201-35bb-456f-b5fb-e74fdf60fea1)

Most of our customers who make monthly orders have an average order value of 35 and above.
![fm](https://github.com/user-attachments/assets/6b1d6c08-e7ec-478c-a4cf-57fff3ca78f0)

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

## Churn Rates
We will use the score for Recency (i.e. the first number in the RFM score) to determine if a customer is:
- "Active": customer's most recent purchase was less than a month ago (Recency == 3)
- "At Risk": customer's most recent purchase was within the past year (Recency == 2)
- "Churned": customer's most recent purchase was over a year ago (Recency == 1)

Each customer segment has their own distinct behaviors, thus we analyzed their churn rate information as a stepping stone to improve our operations and minimize customer attrition amongst the at-risk customers. Here are the churn rates for each segment: 
 
![image](https://github.com/user-attachments/assets/5494f400-f7a7-4a98-9c4e-fc3108bdde1f)  
As for the overall churn over the 4 years, about 61% of our current customers are active, 22% are at risk and 17% have churned. 

We identified the top 3 categories of buyers with the highest churn rate and decent size: Urgent buyers, Indecisive buyers and Impulsive buyers. 

1. **Urgent customers** (Churn rate: 28%)    
Urgent customers prioritize speed and convenience, and are more dependent on the punctuality of the delivery of their items, hence same-day and next-day deliveries are preferred as it allows them to obtain what they need quickly without having to go through the uncertain and time-consuming process of heading down to a physical store. However, despite offering convenience, such express shipping options might not be as reliable since it can easily be affected by a multitude of logistical challenges e.g. traffic levels, weather conditions, inventory shortages etc. When we fail to deliver to these customers within their expected timeframe, it can lead to dissatisfaction and loss of trust in turning to us for purchases, and hence churn. 

2. **Indecisive customers** (Churn rate: 23%)
These customers are likely to do extensive research and take considerations seriously before making their purchases. They may tend to browse extensively for different product options, and look at product descriptions and reviews more thoroughly. However, this can potentially result in [decision paralysis](https://www.linkedin.com/pulse/overcoming-decision-paralysis-buying-property-saira-b-sarwar/) where they become overwhelmed from all the options and are afraid of making a wrong decision in purchasing the product. The more customers hesitate in buying a product, the more likely they are to abandon their carts altogether ([source](https://blog.salsita.ai/stop-losing-sales-how-conversational-commerce-tackles-choice-paralysis/)). Over time, this pattern of hesitation in customers can lead to churn. 

3. **Impulsive customers** (Churn rate: 13%)
Purchases made by impulsive customers are often driven by emotion or promotional tactics, without consideration on whether they actually need these items. However, impulsive purchases can often result in [buyer's remorse](https://www.forbes.com/sites/traversmark/2024/02/28/a-psychologist-reveals-4-ways-to-avoid-post-purchase-remorse/), where customers start regretting their purchases after the excitement wears off, and thus higher refund rates. The frustration from refunds and being hit with post-purchase regret can lead to these customers churning. 



## Current retention strategies 

For current retention strategies, we have looked into two strategies, event sales discounts and Amazon Prime membership.

### Event sales discounts
For clarity and better plot visibility, the number of purchases was split by:  
- January to April  
- May to August  
- September to December  

**January to April**  
Sales in this date range:  
1 Jan: New Year's Day  
3 - 13 Feb: Super Bowl  
14 Feb: Valentine's Day  
8 Mar: International Women's Day  
17 Mar: St. Patrick's Day  
10 - 20 Mar: March Madness  
25 Mar - 22 Apr: Easter  
1 Apr: April Fools' Day  

1 Jan: New Year's Day
- Insights: No significant increase in number of purchases
- Plausible reasoning: From research, seems like people have already made their purchases at the end of the year from many event sales (Christmas Day, Last day of the year, etc.), hence may cause cooling off of purchasing items on New Year's Day. [Amazon encourages sellers to focus on maximising year-end sales](https://sell.amazon.com.sg/blog/maximize-sales-year-end), shows the acknowledgement of the year end sale's importance.
  
3-13 Feb: Super Bowl  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Some spikes in number of purchases, but since the sale lasts for some time, hard to conclude since any spike in number of purchases during this event will be spread across a few days. Possible that some days garnered more purchases due to better sales on more desirable items.

14 Feb: Valentine's Day  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Since it is likely that gifts bought on the day of the event itself will not arrive on the same day. It is more reasonable that the sale started earlier than 14 Feb, as can be seen by an increase right before Valentine's Day, followed by a significant dip on the day itself.

8 Mar: International Women's Day
- Insights: No significant increase in number of purchases
- Plausible reasoning: Not that big of an event for customers to consider purchasing items just because there is a sale

17 Mar: St. Patrick's Day
- Insights: No significant increase in number of purchases for 2018 and 2019. Significant increase in number of purchases for 2021, slight increase in number of purchases for 2020 and 2022.
- Plausible reasoning: Ramp up in sales from 2020 onwards. There were [abnormally large discounts in the 2021 event](https://www.buyandship.today/en/blog/2021/03/15/st-patricks-day-2021-sales-directory-deals-promo-codes/) after realisation of customers being receptive to St. Patrick's Day sales in 2020. Also coincides with March Madness sales.

10 - 20 Mar: March Madness  
- Insights: No significant increase in number of purchases for 2018 and 2019. Significant increase in number of purchases for 2021, some days of increased nunber of purchases for 2020 and 2022. There is a consistent increase in number of purchases on 13 - 14 March for years 2020, 2021, 2022.
- Plausible reasoning: March Madness only became a bigger event from 2021 onwards. 13 - 14 March may be the start date of St. Patrick's Day sales, as many event sales start at an earlier date. For a possible justification of general increase in number of purchases, it also coincides with other events that can have sales for specific items such as:  
St. Patrick's Day (17 March): Festive items  
Spring Equinox (20 March): Home, gardening, outdoor items  
National Nutrition Month (March): Health, wellness and fitness items  
National Women's History Month (March): History and educational items  
National Puppy Day: Pet supplies and accessory items  

25 Mar - 2 Apr: Easter  
- Insights: Some spikes in number of purchases within the range
- Plausible reasoning: Very large event period variation. Upon splitting by exact dates of Easter sale by each year, still could not find a consistent trend to support a conclude that any spike in purchases is due to Easter. Spikes can be due to other sales and events. Coincides with April Fools' Day.

1 Apr: April Fools' Day  
- Insights: Significant increase in number of purchases for 2018, 2019, 2020, 2022. No significant increase in number of purchases for 2021.
- Plausible reasoning: 2021 has seen significant number of increases in purchases in March, such as on St. Patrick's Day and March Madness. Customers have already purchases items they wanted in that sale, less people incentivised by any April Fools' Day sales.


**May to August**  
Sales in this date range:  
5 May: Cinco de Mayo  
8 - 13 May: Mother's Day  
25 - 31 May: Memorial Day  
9 June: Children's Day  
16 - 21 June: Father's Day  
21 - 22 June Amazon Prime Day 2021  
4 July: Fourth of July  
12 - 13 July: Amazon Prime Day 2022  
15 - 17 July: Amazon Prime Day 2018/ 2019  

5 May: Cinco de Mayo  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Not that big of an event for customers to consider purchasing items just because of sales

8 - 13 May: Mother's Day  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Sales will be focused on Mother's Day gifts such as women's wellness goods and gift hampers, not every customer will be inclined to buy such items. Also can be due to gifts being bought in advance as sales will likely start earlier, which is harder to track.

25 - 31 May: Memorial Day  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Not that big of an event for customers to consider purchasing items just because of sales.

9 June: Children's Day  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Can be due to gifts being bought in advance as sales will likely start earlier, which is harder to track. Furthermore, sales will be focused on children's gifts and snacks, not everyone will be interested in such goods.

16 - 21 June: Father's Day  
- Insights: No significant increase in number of purchases, except for a significant spike in purchases on 21 June 2021.
- Plausible reasoning: Coincides with Amazon Prime Day 2021, which is a much larger sale. Unlikely it is due to Father's Day related item sales.

21 - 22 June Amazon Prime Day 2021
- Insights: Very significant increase in number of purchases in 2021
- Plausible reasoning: Amazon Prime Day is one of the biggest sales of the year, many people delayed their purchases waiting for this sale, many may also make impulse purchases as the deals are available on a [first-come-first-served basis](https://www.cnbc.com/2021/06/18/amazon-prime-day-starts-soon-here-are-the-top-deals.html)

4 July: Fourth of July  
- Insights: No significant increase in number of purchases
- Plausible reasoning: It is more of a celebratory event rather than an event that customers would keep in mind to look out for sales. Any items bought for celebrations on the 4th of July will almost certainly be bought before the day itself.

12 - 13 July: Amazon Prime Day 2022
- Insights: Largest increase in number of purchases in 2022 and in the whole dataset
- Plausible reasoning: Amazon Prime Day is one of the biggest sales of the year. The 2022 rendition was the [biggest Prime Day event](https://www.aboutamazon.sg/news/amazon-prime/the-history-of-prime-day-celebrating-9-years-of-amazons-biggest-deal-event) in Amazon's history.

15 - 17 July: Amazon Prime Day 2018/2019 (16 - 17 July for 2018, 15 - 16 July for 2019)
- Insights: Significant increase in number of purchases in 2018 and 2019
- Plausible reasoning: Amazon Prime Day is one of the biggest sales of the year, similar trends to other years as stated above.


**September to December**  
Sales in this date range:  
1 Sep: Labor Day  
11 - 12 Oct: Amazon Prime Early Access Sale 2022 (Prime Big Deals Days)  
13 - 14 Oct: Amazon Prime Day 2020  
31 Oct: Halloween  
22-28 Nov: Thanksgiving  
23 Nov - 2nd Dec: Black Friday & Cyber Monday  
24 - 25 Dec: Christmas Eve & Christmas Day

1 Sep: Labor Day
- Insights: No significant increase in number of purchases
- Plausible reasoning: Labor Day is more of a day of rest and relaxation for workers, rather than a day to look out for sales, will not expect that large of an event sale

11 - 12 Oct: Amazon Prime Early Access Sale 2022 (Prime Big Deals Days)
- Insights: Significant increase in number of purchases
- Plausible reasoning: It is an [occasion promoting Black Friday caliber deals](https://advertising.amazon.com/library/guides/2022-prime-early-access-sale-tips), will expect very good discounts that will incentivise more customers to purchase during this period. It also provides [early access to holiday deals](https://press.aboutamazon.com/2022/9/introducing-amazons-prime-early-access-sale-a-new-holiday-shopping-event-for-members-to-save-big-october-11-and-october-12).

13 - 14 Oct: Amazon Prime Day 2020
- Insights: Very significant increase in number of purchases
- Plausible reasoning: As similar to other Prime Days, it is the [largest sale event](https://www.cnbc.com/2020/10/15/amazon-announces-prime-day-2020-results.html) in Amazon. Since it was pushed back due to Covid, many more people may seek our virtual ways to purchase their necessities due to social distancing measures

31 Oct: Halloween
- Insights: No increase in number of purchases, even a slight dip in number of purchases for most years
- Plausible reasoning: It is more of a celebratory event rather than an event that customers would keep in mind to look out for sales. Any items bought for Halloween trick-or-treating or decorations will almost certainly be bought before the day itself.

22-28 Nov: Thanksgiving
- Insights: Significant increase in number of purchases, but only in the later half of the event
- Plausible reasoning: Coincides with Black Friday & Cyber Monday sales, the increase only happens once the later event starts. Though Thanksgiving sales may have contributed to increase in number of purchases, it is likely that the spike is mainly due to the Black Friday & Cyber Monday sales which are much bigger

23 Nov - 2nd Dec: Black Friday & Cyber Monday
- Insights: 2 significant spike increases in number of purchases for all years
- Plausible reasoning: The initial increase was for Black Friday, and the later spike is due to Cyber Monday. The deals may have been better on the first day for first-come-first-served discounts, and the last day for event clearance discounts

24 - 25 Dec: Christmas Eve & Christmas Day
- Insights: No significant increase in number of purchases on both event days
- Plausible reasoning: Likely that people are travelling to family events or spending time with family, not looking out for sales and deals. Any Christmas gifts will be bought in advance of the event. This can be seen in an increase in sales around 15 Dec for all years, which could have been the peak period to buy gifts


# What are the most effective marketing channels and campaigns? 
To analyze the effectiveness of marketing channels, we look at the return on investment which is calculated by:

$$
\text{ROI} = \frac{\text{Revenue}}{\text{Cost of Investment}} \times 100
$$

A marketing channel with high effectiveness will have high ROI as it maximizes the returns of the platform while minimizing cost. In our research, we look at the following channels: Email, social media, display, search engine and video. Note that the display channel refers to online advertising in the form of banners, images. The video channel refers to online advertising in the form of videos. 

The most effective marketing channels by return on investment (ROI) would be email channel, followed by social media channel, display channel, search engine channel and video channel. 
![roi graph](https://github.com/user-attachments/assets/8f9d3107-5652-4c33-bfec-066d076536c6)

We will investigate the insights behind the ranking of ROI as follows:
The cost of the channels in ascending order: Email, social media, display, video, search engine

![cost graph](https://github.com/user-attachments/assets/267f2c84-313f-4ce5-a88a-ddeafa259800)

The revenue of the channels in ascending order: Email, social media, display, video, search engine
![rev graph](https://github.com/user-attachments/assets/2f311db4-8fed-4fb5-9261-e7f62de04fe4)

By revenue, we see that search engine channel outperforms the other channels, but due to its high costs, search engine channel does not have high ROI. If it is possible to reduce the costs associated with search engine channel, we believe it has the potential to significantly increase ROI. 

By costs, we seee that email channel is extremely cost effective. Therefore, in spite of it having the lowest revenue, it is able to have the highest ROI costs. 

From our results, we propose the following directions for future marketing plans. 
We want to focus on targeted, cost effective and high potential marketing. 
1. Targetted marketing refers to marketing via the preferred channel of more engaged customers. 
2. Cost effective marketing refers to marketing via the most cost effective platform of email channel for less engaged customers whom we do not have information regarding their preferred channel.
3. High potential marketing refers to working on optimizing cost effectiveness of our high potential search engine channel. In particular, high potential marketing can be broken down into short term and long term plans. 
3.1. High potential marketing short term plan includes further investigating the click rate on our search engines. We can consider surveys to find out the reason behind conversion or the lack thereof, for instance: Asking the customer for the reason behind clicking on the ad but not purchasing the item. 
3.2. High potential marketing long term plan includes tracking search engine marketing costs and allocate our marketing budget respectively should the costs of search engine marketing decrease. On top of that, we will work on optimizing our search engine marketing to reduce cost through methods like keyword optimization. Keyword optimization would entail refining our keyword strategy to focus on high converting and low cost keywords. We should also work on negative keywords to identify irrelevant keywords for which the ads will not be shown, reducing unnecessary cost. 