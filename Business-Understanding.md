# Context
Our dataset comes from Amazon, so we have approached this project from the perspective of a Data Science team at Amazon. Below, we outline key questions related to **Customer Lifecycle** and **Business Challenges** that guided our approach and analysis.   

# Customer Lifecycle
What are the stages that most of our customers go through?
1. Customer Acquisition (Customer registers an account with Amazon)
2. Conversion to active customer (Customer makes their first purchase)
3. Recurring purchases (Customer remains active)
4. Customer interaction with Amazon starts dropping (Risk of churning)
5. Re-engagement of customer to retain him/her (Retention strategies)
6. Customer stops purchasing for a prolonged period (Customer churned)

# Business Problem 
**How might we maximise profit?**

- (Subgroup A Q1) What are the key factors influencing customer purchasing behavior?
    - What are some key factors that influence customer purchasing behaviour?
    - How can we measure these key factors?
    - How should we categorise our customers into different baskets based on these key factors?
    - Based on the categories and the measurement of the key factors of our customers, how can we increase interaction with our customers and improve customer value?
- (Subgroup A Q2) How can we improve customer retention and value? 
    - What does it mean for a customer to have churned from Amazon?
    - How should we identify customers that are about to churn?
    - What is the overall churn rate of our customers? What is the churn rate of each category of our customers?
    - What are some possible reasons for churning?
    - What are some possible solutions to save these customers?
    - What are the current retention strategies?
    - How do we measure the effectiveness of each retention strategy?
- (Subgroup A Q3) What are the most effective marketing channels and campaigns?
    - How do we measure effectiveness?
    - How should we interpret the results of our marketing channels and campaigns?


- (Subgroup B Q1) How can we optimize inventory levels to minimize costs while ensuring product availability? 
    - What are the sales trend throughout the year?
    - What key factors influence product sales?
    - Which demand forecasting model would be the most suitable for predicting product sales over different time frames (e.g., monthly, annually)?
    - What metrics should we use to evaluate the accuracy of our demand forecasts?
    - What aspects should we take into account when developing our inventory optimization algorithm?
    - What safety stock levels should we maintain to mitigate stockouts?
- (Subgroup B Q2) What pricing strategies can we implement to maximise revenue?
    - What are the price elasticity for different product categories and how does it change over time?
    - How does price elasticity help achieve optimal revenue?
    - What dynamic pricing models can optimise revenue in real-time?
    - How can we implement dynamic pricing strategies that adjust to demand and competition?
    - What metrics can we use to evaluate the predicted price of our dynamic pricing model?
- (Subgroup B Q3) How can we improve the efficiency of our supply chain?
    - How reliable are our suppliers in terms of on-time delivery?
    - Which stages in the order fulfilment process experience the most significant delays or bottlenecks?
    - How can we reduce the time between order placement and product shipment?
    - What is the average processing time for orders, and how does it vary by product category?
    - What is the average transportation time for each delivery route, and are there more efficient alternatives?
    - Are there regions where delivery delays are common, and how can we address these specific challenges?


# Key Stakeholders and their Needs 
1. **E-Commerce Specialists**
  - Aim: Enhancing customer experience, product availability and sales
  - Interests
    - What are the key factors influencing customer purchasing behaviour? (A1)
    - How can we improve customer retention rates? (A2)
    - How can we optimise inventory levels to ensure product availability? (B1)
2. **Marketing Team**
  - Aim: Boosting campaign effectiveness, driving traffic and increasing sales
  - Interests
    - What are the key factors influencing customer purchasing behaviour? (A1)
    - What are the most effective marketing channels and campaigns? (A3)
3. **Business Analysts**
  - Aim: Maximise profits, minimise cost and financial stability
  - Interests
    - How to improve customer value? (A2)
    - How can we optimise inventory levels to minimise costs? (B1)
    - What pricing strategies can we implement to maximise revenue? (B2)
    - How can we improve the efficiency of our supply chain? (B3)
# Success Criteria
**Group A KPIs**
  - Churn rate reduction
    - Current annual churn rate ~ 4.5%
    - Reducing current churn rate by at least 10% in the following year
  - Revenue growth from marketing channel ads
    - Increase in revenue generated from marketing channel ads by at least 10% in the next year

**Group B KPIs**
  - Demand Forecasting Model
    - Predicts sales quantity for each product-region combination, helping to reduce understocking and overstocking of products by at least 85%  
  - Inventory Optimisation System
    - Have more than 50% reduction in total costs after implementing the inventory optimisation algorithm.
  - Delivery Efficiency
    - Predict a 20% Overall Reduction in Average Delivery Time from the combined impact of improvements across agent assignment, traffic scheduling, clustering, and distance tools optimisation
    - Targeting a 15-20% reduction in Delivery Time Variance, ensuring more reliable delivery times under varying conditions