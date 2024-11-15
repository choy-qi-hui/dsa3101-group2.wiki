# What are the key factors influencing customer purchasing behavior?
In order to improve our performance, enhance customer satisfaction and increase revenue, we need to know our customer base well. We have listed down the following questions we want to find out about our customers and how we are measuring it on the **customer level**:

- How urgent do our customers need the product purchased? 
    - over 50% of transactions paid for express shipping (0 = No, 1 = Yes)
- How important are discounts to our customers? 
    - % of transactions that uses discounts (value between 0 and 1)
- How important is the quality of the product to our customers? 
    - Whether customer checks product review of products purchased (0 = No, 1 = Yes)
    - Time spent before adding product to cart (in minutes)
- How much consideration does our customers put in before purchasing an item after queuing it into cart?
    - Time spent between adding to cart and purchase (in minutes)
    - Number of similar products reviewed (Currently not tracked but can be considered under future work)
- What is the proportion of products our customers are interested in that were actually purchased?
    - % of products added to cart that was not purchased (Value between 0 and 1)
- How often do our customers refund items?
    - % of products refunded (Value between 0 and 1)
- Do customers only purchase from 1 category or multiple categories?
    - Category name if over 50% of products bought belong to this category else null
- How reactive are our customers to different marketing channel ads?
    - % of successful purchases out of total view count for each marketing channel ads (eg. Customer A opens 100 ads from youtube, but only bought 5 products => success rate for youtube = 0.05)

## Exploratory Data Analysis (EDA)
The monthly revenue graph shows a general increase from 2018 to 2021 but revenue stagnates after 2021. 
![month rev](https://github.com/user-attachments/assets/a3c2cfe9-b457-458f-bcb7-4e4882910b6d)

Revenue growth graph for the first 10 months across 2019 to 2022. Note that only the first 10 months are used as there is no data after October 2022. There is a large growth of revenue from 2019 to 2020, probably due to the coronavirus where more people are staying home and purchasing via ecommerce platforms. Revenue growth is negative in 2022. 
![sales](https://github.com/user-attachments/assets/e66cf22e-2fa2-45c0-ae08-9f9064d9da25)

65% of customers are Prime Users.
![1](https://github.com/user-attachments/assets/e0e67f3b-61f2-457f-b586-f2ed698f0779)

Cart abandonment rate peaks around 0.72. It has a slightly left skewed distribution graph. 
![cart](https://github.com/user-attachments/assets/024734c8-d25a-4173-aff9-d16c309b7467)

51.0% of customers check reviews.
![rev](https://github.com/user-attachments/assets/97876f7f-16d0-495d-b009-293e5b86432e)

89.5% of customers have used free trial. 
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

## Customer Segments

By setting thresholds on different metrics we measured from the questions, we have identified 8 customer segments, namely: urgent, impulse, indecisive, category driven, price sensitive/discount hunters, engaged customers, monetarily high value customers and frequency high value customers. Each customer can potentially fall into more than one of these categories (i.e. a customer can be both an indecisive and price sensitive). 

### 1. Urgent Customers
Urgent customers are more inclined to pay for express shipping and tend to complete purchases quickly without leaving items in their carts over extended periods of time. About 23% of our customers fall into this category. 

**Metrics:**
- Paid for express shipping for over half of their orders ('Express Shipping' == 1) 
- Items in their cart will be checked out within 20 mins on average ('Time in Cart' <= 20)   

We chose to omit Prime members from this category as Prime membership already includes express shipping by default, hence customers would not need to pay additional costs for express shipping. 


### 2. Impulsive Customers
This group of customers exhibit fast purchasing behaviour with limited product evaluation before checking out, and are more likely to refund their purchases due to post-purchase regret. About 36% of our customers fall into this category. 

**Metrics:**
- Items in their cart will be checked out within 20 mins on average ('Time in Cart' <= 20)  
- Only looks at the product page for 2.5 mins or less on average before adding an item to cart ('Time on Page' <= 2.5)
- Do not check product reviews before purchasing an item ('Check Review' == 0) 
- Have a high refund rate of more than 0.05 ('Refund Rate' > 0.05)


### 3. Indecisive Customers
Indecisive customers are more cautious, with a tendency to delay making their purchases or even abandon their carts altogether. They hesitate before finalizing purchases, and will make more informed purchasing decisions by relying on other customer feedback. About 13% of our customers fall into this category. 

**Metrics:**
- High cart abandonment rate of more than 0.75 i.e. more likely to abandon their carts without checking out ('Cart Abandonment Rate' >= 0.75)
- Check product reviews before purchasing an item ('Check Review' == 1)
- Looks at the product page for 7 mins or more on average before adding an item to cart ('Time on Page' >= 7)
- Items in their cart will be checked out after 30 mins on average ('Time in Cart' >= 30) 


### 4. Category-driven Customers
These customers have a preferred product category they like to purchase from on Amazon, and they purchase from this category more than half of the time. About 13% of our customers fall into this category. 

**Metrics:** 
- Has a particular category that appears in more than 50% of all items bought by the customer ('Category' not null) 


### 5. Price-sensitive Customers
This group of customers prioritize affordability and will attempt to maximize savings while shopping by utilizing discounts as often as they can. About 70% of our customers fall into this category. 

**Metrics:**  
- More than 40% of their total items were bought with discounts ('Pct Discount' >= 0.4)


### 6. Engaged Customers
Engaged customers demonstrate a higher likelihood of purchasing after interacting with at least one type of promotion or advertisement (either by email, display ads, video ads, search engine ads or social media ads), making them highly responsive to various advertising formats. About 87% of our customers fall into this category. 

**Metrics:**  
As long as they fulfill any one or more of the following:
- Likely to make a purchase after receiving a promotional email ('Email CTC' >= 0.02) 
- Likely to make a purchase after viewing a display ad ('Display Ad CTC' >= 0.01)
- Likely to make a purchase after watching a video ad ('Display Ad CTC' >= 0.005)
- Likely to make a purchase after viewing a search engine ad ('Search Engine Ad CTC' >= 0.02)
- Likely to make a purchase after viewing a social media ad ('Social Media Ad CTC' >= 0.01)


### 7. High value customers (Monetary) 
This group of high value customers are huge spenders that have an Average Order Value (AOV) of $65 and above. They contribute significantly to revenue generation due to their large spending that is much greater than the average customer. About 25% of our customers fall into this category.  

**Metrics:**  
- Has a high score (i.e. 3) for Monetary in their RFM score (RFM == "_ _ 3", where the _ can be any number from 1 to 3 for Recency and Frequency)


### 8. High Value Customers (Frequency) 
This group of high value customers are very frequent shoppers that make purchases at least once a week on Amazon. Their consistent purchasing behaviour provides a reliable source of revenue. About 25% of our customers fall into this category.  

**Metrics:**  
- Has a high score (i.e. 3) for Frequency in their RFM score (RFM == "_ 3 _", where the _ can be any number from 1 to 3 for Recency and Monetary)

Note that a customer can be both high value for frequency and monetary. 


# How can we improve customer retention and lifetime value?

## Churn Rates  
We will use the score for Recency (i.e. the first number in the RFM score) to determine if a customer is:
- **"Active":** customer's most recent purchase was less than a month ago (Recency == 3)
- **"At Risk":** customer's most recent purchase was within the past year (Recency == 2)
- **"Churned":** customer's most recent purchase was over a year ago (Recency == 1)

Each customer segment has their own distinct behaviors, thus we analyzed their churn rate information as a stepping stone to improve our operations and minimize customer attrition amongst the at-risk customers. Here are the churn rates for each segment: 
 
![image](https://github.com/user-attachments/assets/5494f400-f7a7-4a98-9c4e-fc3108bdde1f)  
As for the overall churn over the 4 years, about 61% of our current customers are active, 22% are at risk and 17% have churned. 

We identified the top 3 categories of buyers with the highest churn rate and decent size: Urgent buyers, Indecisive buyers and Impulsive buyers. 

1. **Urgent Customers** (Churn rate: 28%)    
Urgent customers prioritize speed and convenience, and are more dependent on the punctuality of the delivery of their items, hence same-day and next-day deliveries are preferred as it allows them to obtain what they need quickly without having to go through the uncertain and time-consuming process of heading down to a physical store. However, despite offering convenience, such express shipping options might not be as reliable since it can easily be affected by a multitude of logistical challenges e.g. traffic levels, weather conditions, inventory shortages etc. When we fail to deliver to these customers within their expected timeframe, it can lead to dissatisfaction and loss of trust in turning to us for purchases, and hence churn. As this group of customers have the highest churn rate, we want to increase delivery reliability first to reduce current high churn rates.
[Optimising delivery time to reduce churn rate for urgent customers here](https://github.com/choy-qi-hui/dsa3101-group2/wiki/Recommendations#optimization-strategies-in-supplier-performance--delivery-time)

2. **Indecisive Customers** (Churn rate: 23%)
These customers are likely to do extensive research and take considerations seriously before making their purchases. They may tend to browse extensively for different product options, and look at product descriptions and reviews more thoroughly. However, this can potentially result in [decision paralysis](https://www.linkedin.com/pulse/overcoming-decision-paralysis-buying-property-saira-b-sarwar/) where they become overwhelmed from all the options and are afraid of making a wrong decision in purchasing the product. The more customers hesitate in buying a product, the more likely they are to abandon their carts altogether ([source](https://blog.salsita.ai/stop-losing-sales-how-conversational-commerce-tackles-choice-paralysis/)). Over time, this pattern of hesitation in customers can lead to churn. 
[Recommendation system to reduce churn rate for indecisive customers here](https://github.com/choy-qi-hui/dsa3101-group2/wiki/Optional-Bonus-Questions#why-should-we-implement-a-product-recommendation-system)

3. **Impulsive Customers** (Churn rate: 13%)
Purchases made by impulsive customers are often driven by emotion or promotional tactics, without consideration on whether they actually need these items. However, impulsive purchases can often result in [buyer's remorse](https://www.forbes.com/sites/traversmark/2024/02/28/a-psychologist-reveals-4-ways-to-avoid-post-purchase-remorse/), where customers start regretting their purchases after the excitement wears off, and thus higher refund rates. The frustration from refunds and being hit with post-purchase regret can lead to these customers churning. 
[Recommendation system to reduce churn rate for impulsive customers here](https://github.com/choy-qi-hui/dsa3101-group2/wiki/Optional-Bonus-Questions#why-should-we-implement-a-product-recommendation-system)


## Current Retention Strategies 

For current retention strategies, we have looked into two strategies, event sales discounts and Amazon Prime membership.

### Event Sales Discounts

#### 1. General trends in number of purchases  

We began by examining overall trends in the number of purchases through a time series graph, highlighting periods in which there were events that Amazon had historically held sales during, as stated by websites [Amazon Ads](https://advertising.amazon.com/library/guides/global-shopping-events#01) and [Sales Backer](https://www.salesbacker.com/blog/170/The_Amazon_Shopping_Events_Calendar__When_and_How_to_Make_the_Most_of_Amazon_Events#).

For clarity and better plot visibility, the number of purchases was split by:  
- January to April  
- May to August  
- September to December  

**January to April**  

![image](https://github.com/user-attachments/assets/4310f236-803d-46aa-9248-ca65212f0dd3)

Sales in this date range:  
1 Jan: New Year's Day  
3 - 13 Feb: Super Bowl  
14 Feb: Valentine's Day  
8 Mar: International Women's Day  
17 Mar: St. Patrick's Day  
10 - 20 Mar: March Madness  
25 Mar - 22 Apr: Easter  
1 Apr: April Fools' Day  

**1 Jan: New Year's Day**  
- Insights: No significant increase in number of purchases
- Plausible reasoning: From research, seems like people have already made their purchases at the end of the year from many event sales (Christmas Day, Last day of the year, etc.), hence may cause cooling off of purchasing items on New Year's Day. [Amazon encourages sellers to focus on maximising year-end sales](https://sell.amazon.com.sg/blog/maximize-sales-year-end), shows the acknowledgement of the year end sale's importance.
  
**3-13 Feb: Super Bowl**  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Some spikes in number of purchases, but since the sale lasts for some time, hard to conclude since any spike in number of purchases during this event will be spread across a few days. Possible that some days garnered more purchases due to better sales on more desirable items.

**14 Feb: Valentine's Day**  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Since it is likely that gifts bought on the day of the event itself will not arrive on the same day. It is more reasonable that the sale started earlier than 14 Feb, as can be seen by an increase right before Valentine's Day, followed by a significant dip on the day itself.

**8 Mar: International Women's Day**  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Not that big of an event for customers to consider purchasing items just because there is a sale

**17 Mar: St. Patrick's Day**  
- Insights: No significant increase in number of purchases for 2018 and 2019. Significant increase in number of purchases for 2021, slight increase in number of purchases for 2020 and 2022.
- Plausible reasoning: Ramp up in sales from 2020 onwards. There were [abnormally large discounts in the 2021 event](https://www.buyandship.today/en/blog/2021/03/15/st-patricks-day-2021-sales-directory-deals-promo-codes/) after realisation of customers being receptive to St. Patrick's Day sales in 2020. Also coincides with March Madness sales.

**10 - 20 Mar: March Madness**  
- Insights: No significant increase in number of purchases for 2018 and 2019. Significant increase in number of purchases for 2021, some days of increased number of purchases for 2020 and 2022. There is a consistent increase in number of purchases on 13 - 14 March for years 2020, 2021, 2022.
- Plausible reasoning: March Madness only became a bigger event from 2021 onwards. 13 - 14 March may be the start date of St. Patrick's Day sales, as many event sales start at an earlier date. For a possible justification of general increase in number of purchases, it also coincides with other events that can have sales for specific items such as:  
St. Patrick's Day (17 March): Festive items  
Spring Equinox (20 March): Home, gardening, outdoor items  
National Nutrition Month (March): Health, wellness and fitness items  
National Women's History Month (March): History and educational items  
National Puppy Day: Pet supplies and accessory items  

**25 Mar - 2 Apr: Easter**  
- Insights: Some spikes in number of purchases within the range
- Plausible reasoning: Very large event period variation. Upon splitting by exact dates of Easter sale by each year, still could not find a consistent trend to support a conclude that any spike in purchases is due to Easter. Spikes can be due to other sales and events. Coincides with April Fools' Day.

**1 Apr: April Fools' Day**   
- Insights: Significant increase in number of purchases for 2018, 2019, 2020, 2022. No significant increase in number of purchases for 2021.
- Plausible reasoning: 2021 has seen significant number of increases in purchases in March, such as on St. Patrick's Day and March Madness. Customers have already purchases items they wanted in that sale, less people incentivised by any April Fools' Day sales.


**May to August**   

![image](https://github.com/user-attachments/assets/78ac2d5d-899e-4528-a0cf-345963a60b25)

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

**5 May: Cinco de Mayo**  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Not that big of an event for customers to consider purchasing items just because of sales

**8 - 13 May: Mother's Day**   
- Insights: No significant increase in number of purchases
- Plausible reasoning: Sales will be focused on Mother's Day gifts such as women's wellness goods and gift hampers, not every customer will be inclined to buy such items. Also can be due to gifts being bought in advance as sales will likely start earlier, which is harder to track.

**25 - 31 May: Memorial Day**  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Not that big of an event for customers to consider purchasing items just because of sales.

**9 June: Children's Day**    
- Insights: No significant increase in number of purchases
- Plausible reasoning: Can be due to gifts being bought in advance as sales will likely start earlier, which is harder to track. Furthermore, sales will be focused on children's gifts and snacks, not everyone will be interested in such goods.

**16 - 21 June: Father's Day**  
- Insights: No significant increase in number of purchases, except for a significant spike in purchases on 21 June 2021.
- Plausible reasoning: Coincides with Amazon Prime Day 2021, which is a much larger sale. Unlikely it is due to Father's Day related item sales.

**21 - 22 June Amazon Prime Day 2021**  
- Insights: Very significant increase in number of purchases in 2021
- Plausible reasoning: Amazon Prime Day is one of the biggest sales of the year, many people delayed their purchases waiting for this sale, many may also make impulse purchases as the deals are available on a [first-come-first-served basis](https://www.cnbc.com/2021/06/18/amazon-prime-day-starts-soon-here-are-the-top-deals.html)

**4 July: Fourth of July**  
- Insights: No significant increase in number of purchases
- Plausible reasoning: It is more of a celebratory event rather than an event that customers would keep in mind to look out for sales. Any items bought for celebrations on the 4th of July will almost certainly be bought before the day itself.

**12 - 13 July: Amazon Prime Day 2022**  
- Insights: Largest increase in number of purchases in 2022 and in the whole dataset
- Plausible reasoning: Amazon Prime Day is one of the biggest sales of the year. The 2022 rendition was the [biggest Prime Day event](https://www.aboutamazon.sg/news/amazon-prime/the-history-of-prime-day-celebrating-9-years-of-amazons-biggest-deal-event) in Amazon's history.

**15 - 17 July: Amazon Prime Day 2018/2019 (16 - 17 July for 2018, 15 - 16 July for 2019)**  
- Insights: Significant increase in number of purchases in 2018 and 2019
- Plausible reasoning: Amazon Prime Day is one of the biggest sales of the year, similar trends to other years as stated above.


**September to December**  

![image](https://github.com/user-attachments/assets/4a857fd9-b060-428b-9384-b04926446b14)

Sales in this date range:  
1 Sep: Labor Day  
11 - 12 Oct: Amazon Prime Early Access Sale 2022 (Prime Big Deals Days)  
13 - 14 Oct: Amazon Prime Day 2020  
31 Oct: Halloween  
22-28 Nov: Thanksgiving  
23 Nov - 2nd Dec: Black Friday & Cyber Monday  
24 - 25 Dec: Christmas Eve & Christmas Day

**1 Sep: Labor Day**  
- Insights: No significant increase in number of purchases
- Plausible reasoning: Labor Day is more of a day of rest and relaxation for workers, rather than a day to look out for sales, will not expect that large of an event sale

**11 - 12 Oct: Amazon Prime Early Access Sale 2022 (Prime Big Deals Days)**  
- Insights: Significant increase in number of purchases
- Plausible reasoning: It is an [occasion promoting Black Friday caliber deals](https://advertising.amazon.com/library/guides/2022-prime-early-access-sale-tips), will expect very good discounts that will incentivise more customers to purchase during this period. It also provides [early access to holiday deals](https://press.aboutamazon.com/2022/9/introducing-amazons-prime-early-access-sale-a-new-holiday-shopping-event-for-members-to-save-big-october-11-and-october-12).

**13 - 14 Oct: Amazon Prime Day 2020**  
- Insights: Very significant increase in number of purchases
- Plausible reasoning: As similar to other Prime Days, it is the [largest sale event](https://www.cnbc.com/2020/10/15/amazon-announces-prime-day-2020-results.html) in Amazon. Since it was pushed back due to Covid, many more people may seek our virtual ways to purchase their necessities due to social distancing measures

**31 Oct: Halloween**  
- Insights: No increase in number of purchases, even a slight dip in number of purchases for most years
- Plausible reasoning: It is more of a celebratory event rather than an event that customers would keep in mind to look out for sales. Any items bought for Halloween trick-or-treating or decorations will almost certainly be bought before the day itself.

**22-28 Nov: Thanksgiving**  
- Insights: Significant increase in number of purchases, but only in the later half of the event
- Plausible reasoning: Coincides with Black Friday & Cyber Monday sales, the increase only happens once the later event starts. Though Thanksgiving sales may have contributed to increase in number of purchases, it is likely that the spike is mainly due to the Black Friday & Cyber Monday sales which are much bigger

**23 Nov - 2nd Dec: Black Friday & Cyber Monday**  
- Insights: 2 significant spike increases in number of purchases for all years
- Plausible reasoning: The initial increase was for Black Friday, and the later spike is due to Cyber Monday. The deals may have been better on the first day for first-come-first-served discounts, and the last day for event clearance discounts

**24 - 25 Dec: Christmas Eve & Christmas Day**  
- Insights: No significant increase in number of purchases on both event days
- Plausible reasoning: Likely that people are travelling to family events or spending time with family, not looking out for sales and deals. Any Christmas gifts will be bought in advance of the event. This can be seen in an increase in sales around 15 Dec for all years, which could have been the peak period to buy gifts

**Summary of some common trends from sales impact**:  
- Promotional campaigns should be spread out over time to maintain high effectiveness
- Promotional campaigns should happen before the holiday rather than on the day of the holiday


#### 2. General Trends in Number of Customers

To verify that more customers coming back for the events, rather than the same individuals buying additional items, we examined overall trends but now by the number of customers through a time series graph.  

**January to April**   
![image](https://github.com/user-attachments/assets/439af3f5-6337-4e0f-9621-7e49dc32f212)

**May to August**  
![image](https://github.com/user-attachments/assets/c10d5773-928b-4146-9b6d-78d1dbaefef3)

**September to December**  
![image](https://github.com/user-attachments/assets/da8ead05-3d02-43bd-8f9a-91593f65c09d)

In conclusion, the spikes in the number of purchases and the number of customers generally coincide, indicating that these event periods attract more customers overall, rather than simply increasing the quantity of purchases per customer.  

#### 3. Trends of Churned Customers Returning for Events  

To find out how these events fared with churned customers, we will check for customers that have churned that came back during events, focusing on Amazon Prime Day and Black Friday & Cyber Monday, and comparing it with smaller events that did not have significant increases in number of purchases and number of customers. For ease of comparison, we have chosen Valentine's Day, Mother's Day, Memorial Day, Halloween and Christmas Day and Eve to represent the smaller events.  

For Black Friday and Cyber Monday, there is an average returning customer proportion of 5.25%  
![image](https://github.com/user-attachments/assets/94fceef4-7f65-47ab-a1d4-c97d6d3332cf)

For Amazon Prime Day, there is an average returning customer proportion of 2.88%  
![image](https://github.com/user-attachments/assets/93538f61-04fa-4cca-8ee6-f40b275dfe9d)

For smaller events, there is an average returning customer proportion of 2.94%  
![image](https://github.com/user-attachments/assets/1c34ba34-d1a6-4398-bbe0-4504babbe180)

By understanding the differences between the sales events, it is logical why the proportion of returning customers is lower for Amazon Prime Day. Since Amazon Prime Day discounts require an Amazon Prime membership to utilize the discounts, it primarily attracts frequent buyers who are already members. This discount exclusivity could naturally lead to a lower proportion of returning customers compared to other sales events like Black Friday and Cyber Monday, which may attract a wider customer audience without a membership requirement.  

In conclusion, Black Friday and Cyber Monday sales are the most effective retention strategies in regards to event sales, showing higher rates of returning customers overall. Meanwhile, many newer or occasional customers may not yet find the subscription cost of Prime justified until they expect to make more frequent purchases on Amazon.  

To support the reasoning outlined above, we checked for the proportion of purchases completed by Prime members during Amazon Prime Days:  
![image](https://github.com/user-attachments/assets/5e980dc5-5b7d-457f-8f65-5d300119bc47)  

With a high 93.43% of purchases being from Prime members during Amazon Prime Day sales, it further strengthens the reasoning outlines above as to why the return rate of churn customers is rather low for Amazon Prime Day.  

#### 4. Trends on Discount Usage
 
Offering discounts alone does not provide sufficient insight, so we wanted to explore this aspect further. Discounts can vary widely, and this variation in types of discounts undoubtedly influences customer purchasing decisions. We aimed to compare both the quantity and quality of discounts (e.g. 15% versus 50% discount) on regular non-event days versus large event sales days to determine whether this factor also impacts customer retention rates.  For the large event sales dates, we will be using Amazon Prime Days and Black Friday and Cyber Monday sales.  

Note: The percentages inside the pie chart are the proportions, while the percentages outside the pie chart are the discount amounts (e.g. 20% discount)  

These are the results for event days for quantity of discounts utilized:  
![image](https://github.com/user-attachments/assets/b467ee48-1e50-4977-a2d2-0dde59b43295)

These are the results for non-event days for quantity of discounts utilized:  
![image](https://github.com/user-attachments/assets/bacc5712-c05d-44fa-9c7c-bfabba181b8d)

These are the results for the discount distribution for event days:  
![image](https://github.com/user-attachments/assets/79c394be-4217-4b0a-a237-42ccb28f3c8c)

These are the results for the discount distribution for non-event days:  
![image](https://github.com/user-attachments/assets/0f0c3067-7294-4412-93f8-d91d963915c0)

From the results, it is shown that event days have greater quantity of purchases using discounts, and typically feature larger discounts such as 40% off compared to the usual no discount or 5% discount on regular non-event days. This is not surprising as these larger discounts will make purchasing items more attractive to customers, who will have a stronger incentive to purchase an item. There is a perceived value of a larger discount where customers feel like they are getting more for their money. Hence, with the combination of increased sense of value of purchasing with higher discounts and the fact that these sales are time-limited, drives customers to purchase more during sales events.  

**In final conclusion**, the retention strategy of having sales events, particularly large events such as Black Friday and Cyber Monday is an effective strategy that encourages customers to maintain their shopping habits and behaviors with Amazon.  However, this strategy is not as effective for smaller sales events.  

### Amazon Prime Membership  
#### 1. Amazon Prime Membership trial usage and continuation rate  

The next retention strategy would be the use of Amazon Prime Membership trial. Customers who take up this trial are more likely to stay active on Amazon so as to fully utilize the perks of the membership, such as free shipping, exclusive deals, and access to streaming services. By experiencing these benefits, the main goal is for the customer to become more invested in Amazon services and develop a habit of shopping on the platform. Ideally, this convinces customers to convert to full prime membership after the trial period ends and reinforce their shopping behavior and habits.   

We intend to check how effective this retention strategy is by analyzing the Prime continuation rate after trial. In this dataset, we assume that all free trial periods have ended for all customers. From the results, it was found that there was a Prime continuation rate of 72.63%, which is a relatively high rate of full membership conversions. 

**In final conclusion**, the retention strategy of offering free trial for Amazon Prime membership is an effective strategy that encourages customers to increase or maintain their shopping behaviors on the platform.  



# What are the most effective marketing channels and campaigns? 

## Marketing Channels
Cost, revenue and ROI data distribution retrieved from ChatGPT.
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

By costs, we see that email channel is extremely cost effective. Therefore, in spite of it having the lowest revenue, it is able to have the highest ROI costs. 

From our results, we propose the following directions for future marketing plans [here](https://github.com/choy-qi-hui/dsa3101-group2/wiki/Recommendations#market-strategy-optimization). 

## Marketing Campaigns  

For marketing campaigns, we will analyze the monetary amount earned from campaigns, visualized through a total purchase amount over a time series graph. We will be focusing on year 2021. 

**January to April 2021**  
![image](https://github.com/user-attachments/assets/7f79b198-c6df-47ce-b7b4-4eacb39abb06)


**May to August 2021**  
![image](https://github.com/user-attachments/assets/ea22d558-1680-4500-be05-5b18e6f7902c)


**September to December 2021**  
![image](https://github.com/user-attachments/assets/570cdd9e-9ec1-492e-af6b-fdcab620f042)


From the graph, we can tell that the total monetary purchase amounts closely mirror those for the number of purchases. While there was concern that a high number of purchases might involve very small monetary amounts, the data indicates that this is not the case.

It can be concluded that Amazon Prime Day and the Black Friday and Cyber Monday promotional campaigns have the most significant positive impact on sales. This is evident from the spikes in total purchase amounts during these two sales periods, further validated by the increase in the number of sales transactions shown in the section on retention strategies.  



