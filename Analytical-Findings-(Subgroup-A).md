# What are the key factors influencing customer purchasing behavior?
## EDA
65% of customers are Prime Users
![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAArwAAAH7CAYAAAAuD0wKAAAAOXRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjguMCwgaHR0cHM6Ly9tYXRwbG90bGliLm9yZy81sbWrAAAACXBIWXMAAA9hAAAPYQGoP6dpAABJy0lEQVR4nO3deVyU5f7/8TcgoICiuBaimCiCgIr7imkec19Sk1OoqbllJqlpuVaomZh53LcyzZPkklsuJ5f0+M3spCdFwgrUI5q74AYK6Pz+8OH8mkBlZGDw7vV8PHjIXNe9fO4ZvHhzz3Xf42AymUwCAAAADMrR3gUAAAAAeYnACwAAAEMj8AIAAMDQCLwAAAAwNAIvAAAADI3ACwAAAEMj8AIAAMDQCLwAAAAwNAIvAAAADI3ACzyhxowZI39/f82ZMyfb/oiICI0ZMyZfaomIiFCPHj3yZV/WMJlMGjNmjEJDQ9W2bdtslzl9+rT8/f2zfNWrV0+DBg3SkSNHHrmfMWPGqHHjxrYuv0C5/zzVr19fKSkpWfoPHDggf39/nT59Ot9qyu51Cw0NVe/evfXvf//7kevPnj1b/v7+un37dj5Um1WLFi0UGRn5wH5/f39FR0fnY0WAcRF4gSeYk5OTFi9erDNnzti7lAIpNjZWX331lXr37q1PP/30ocuOHDlS+/bt0759+7Rnzx7NnTtXt27d0ssvv6z4+PiHrjt27Fht2rTJlqUXWNevX9esWbPsXYbZyy+/bH7d9u7dq2XLlqlEiRJ69dVXtWfPnoeu27dvX+3bt0+urq75VC0AeyHwAk+wmjVrqmLFipo2bZq9SymQrl69Kklq0KCBypYt+9BlPTw8VLp0aZUuXVrlypVT3bp1NWfOHDk5OWnlypUPXbdo0aLy8vKyWd0F2YsvvqiYmBgdO3bM3qVIkooUKWJ+3cqWLauQkBBFR0erfPnyWrZs2UPXdXd3V+nSpfOnUAB2ReAFnmBOTk4aN26ctm/frv379z902ezePl23bp38/f2VmJgo6d5b8+3bt9eePXvUtm1bBQcHq3PnzoqPj9f+/fvVqVMn1ahRQy+88EK2gWfr1q1q3bq1goKC9Pzzz2v37t0W/YcPH1a/fv3UqFEj1axZUy+99JIOHTpk7r//tvjWrVvVoUMHNWzY8IHHk56erhkzZqhFixYKCgpSo0aNNGbMGF2+fFnSvber+/fvL0nq1auXWrRo8dDnJzseHh4qX768fv/994fW9+cpDS1atNB7772nxYsXq2nTpqpRo4YGDhyoa9euafny5Xr22WcVGhqqIUOG6Nq1axbHNGvWLLVr104hISEKCwtTdHS00tPTs63v5s2bqlGjhj766KMsff369VPHjh0lSceOHdOrr76qBg0aKCQkRG3bttWKFSusfj4k6fnnn1edOnUUFRX1yGUTExM1aNAg1alTR0FBQdnu19/fX8uWLdPs2bPVtGlT1apVS7169dLJkycfqz5JKlSokPz8/Myv2/3pGKtXr1bPnj0VFBSk69evZ5nSEBERoYEDB2r9+vVq2bKlQkJCFB4ert9//11btmxR69atzfXd37Z0b+rMsmXL1KlTJ9WsWVONGjXShAkTLF5bW/jmm2/0wgsvKDQ0VKGhoerZs6e+++47i2U2bNig7t27KzQ0VPXq1VNkZKTOnz9v7p89e7bq1KmjHTt2qEmTJho2bJgk6YcfftDLL7+sunXrqmbNmurSpYu+/vprm9YP2BOBF3jC1atXT23atNHkyZOVmZmZ6+0lJydrxYoVmjFjhj7//HNduXJFb731lubNm6eoqCitWLFCFy9e1OTJky3WO3PmjGJiYjR9+nStXbtW3t7eGjZsmM6ePStJOnHihHr37q07d+5o8eLFiomJUbly5dS3b19z4L5vwYIFeuONN/TVV189sM5x48bpn//8p4YNG6YtW7Zo6tSpOnDggF599VWZTCb17dtXM2bMkHTvl/yaNWusfi7S09N17tw5PfXUU1bXt3fvXp09e1afffaZPvjgA+3Zs0cDBw5UXFyclixZoqlTp2rXrl1avny5eZ13331XS5cuVe/evbV582aNHj1aq1ev1sSJE7Pdh7u7u1q0aKHt27dbtCcnJ+v7779Xp06dJEmDBg2Sh4eHVqxYoS1btqhPnz6aNm2atmzZYvVzIt177g8dOqTNmzc/cJnLly/rpZdeUkpKihYtWqTNmzerU6dOmjx5ssUxS9KqVauUlpamzz77TPPnz9cvv/yi999//7Fqu+/UqVNZXrelS5eqW7du+te//iV3d/ds1/vtt9+0e/duLVy4UAsWLNCxY8f0xhtvaMOGDZo9e7bmzZun2NhYzZ4927zO/Pnz9cEHH6hdu3bauHGjPvjgA+3bt09Dhw7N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JTR79mzNmDFDkvT555+refPmateunQoVKqRy5cpp5MiROnjwoJKSkszbady4sapVqyYHB4fHquPFF1/U7t27dfHiRUnS5cuX9f3336t79+7mZUqVKqVXX31VLi4u8vX1VXh4uL755huZTCZt2rRJDg4OGjVqlNzd3eXu7q5Ro0bp7t272rVrVy6eIQCwHnN4AaAAqVy5snr16qXevXuratWqatCggdq0aaMaNWpIko4fP67//e9/Cg4OtljPyclJp0+flo+PjySpQoUKuaqjRYsWKlGihL766isNGDBAW7dulY+Pj+rUqWNexs/Pz2IdHx8f3bp1S8nJyTp+/LhSUlIUEhJisczdu3d15syZXNUGANYi8AJAPnB2dlZaWlq2fdeuXZOrq6v58dixY9W/f3/t27dPe/fu1UsvvaR+/fopMjJShQsX1osvvqiJEyc+cn+5UahQIb3wwgtau3atBgwYoM2bN6tbt24Wy9y5c8fisclkkiQ5OjqqcOHCqly5sr7++utc1QEAtsCUBgDIB1WrVtXRo0eztKelpenIkSMKDAyUdO8MaEpKisqWLasXXnhBs2bN0sSJE7VixQpJUqVKlbJc+JWWlqYLFy7YvOYePXro1KlT2rJli44ePaouXbpY9J84ccLi8alTp+Tm5qbixYurUqVKSkpK0tWrV7MsAwD5jcALAPlg+PDh+u233zR58mRduHBBd+/eVWJiooYPHy6TyaS+fftKkjZv3qz27dvryJEjMplMunnzpo4ePapnnnlGktSnTx8dOXJEn3zyiVJTU5WcnKxx48apT58+unv3rk1r9vb2VtOmTTVhwgS1aNFCJUuWtOi/cOGCli1bptu3b+vkyZNatWqVnn/+eUlS+/btVbRoUU2aNElXrlxRenq6li1bpvbt21vMNQaA/EDgBYB8ULlyZa1atUoXL15Ut27dFBoaqkGDBql8+fJat26dypYtK0nq0KGDXnrpJQ0fPlw1atRQy5YtdenSJX300UeSpJCQEH388cfasGGD6tevr5YtWyojI0OLFy+Wo6Pth/QePXro+vXrWaYzSFJYWJjOnz+v5s2bq1OnTgoMDNTYsWMlSR4eHlqyZImuXr2qli1bqk6dOtq+fbuWLl1qnmcMAPnFwXR/0hUAAH/yxRdfaNmyZdq2bZvFHR8iIiJUqlQpzZw5047VAUDOcIYXAJCtI0eO6OOPP9bw4cMf+/ZmAFAQcJcGAEAWbdq00dWrV9WvXz+1adPG3uUAQK4wpQEAAACGxpQGAAAAGBqBFwAAAIZG4AUAAIChEXgBAABgaAReAAAAGBqBFwAAAIZG4AUAAIChEXgBAABgaAReAAAAGNr/Ay8vxesIpD82AAAAAElFTkSuQmCC)
Cart abandonment rate peaks around 0.72. It has a slightly left skewed distribution graph. 

51.0% of customers check reviews

89.5% of customers have used free trial 

Percentage of discounted items bought peaks around 0.4

Refund rate peaks around 0.2. It has a right skewed distribution graph.

Top 3 categories that appear in more than half of customers’ transactions are electronics, “health, household personal care” and “clothing, shoes and jewellery”.

Number of transactions with customers paying for express shipping peak at around 0.5.

All CTC values are right skewed. 

Time on page is a right skewed distribution and peaks around 2.

Most of our customers who make monthly orders have an average order value of 35 and above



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
