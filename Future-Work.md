- Areas for further research
- Potential enhancements to the current solution

# Clustering Techniques for Efficient Short-Distance Delivery
To increase the number of short-distance deliveries by clustering, the goal is to strategically group deliveries that would otherwise be handled separately over long distances. By applying clustering strategies, we are able to minimize the average travel distance per delivery, converting what would have been long-distance deliveries into a series of short-distance ones within clusters.he choice of clustering algorithm depends on the characteristics of your data and the specific goals of your delivery optimization. Here’s a guide to help you select an appropriate clustering method, along with the types of columns that would be useful for clustering delivery data.

## We suggested 2 ways of clustering, depending on future delivery characteristics

### 1. K-Means Clustering
**Best For:** A large number of delivery points and want a fixed number of clusters.  
**How It Works:** K-Means groups data points into a predefined number of clusters by minimizing the distance between points within each cluster.  
**Advantages:** Fast and efficient, works well if delivery points are spread out in a way that allows natural grouping.  
**Drawbacks:** Required to specify the number of clusters beforehand. Not ideal for clusters of varying density or irregularly shaped clusters.  
**Columns Needed:**  
Latitude and Longitude: For geospatial clustering.  
Distance (optional): If you want to prioritize clustering by approximate delivery distance rather than exact location.  
Delivery Volume (optional): To balance workload across clusters, if you aim to manage the number of orders per cluster.  
**Why Use It:** K-Means is simple, fast, and can quickly group deliveries into geographically proximate clusters. It’s effective when you have a large number of orders in a city or regional area and want a fixed number of clusters.

### 2. DBSCAN (Density-Based Spatial Clustering of Applications with Noise)
**Best For:** When delivery points are unevenly distributed and you want to form clusters based on density rather than a fixed number.  
**How It Works:** DBSCAN groups points that are within a certain distance of each other (based on a specified radius). It allows for "noise" points that don’t belong to any cluster.  
**Advantages:** Ideal for clusters of varying shapes and sizes, and it automatically detects the number of clusters.  
**Drawbacks:** Not ideal for datasets with a uniform spread, as it may produce too many small clusters. Sensitive to parameter settings, especially the radius distance (eps).  
**Columns Needed:**  
Latitude and Longitude: Essential for determining proximity.  
Traffic Level (optional): To account for areas with high traffic, as it may make sense to avoid clustering in high-density traffic zones.  
Delivery Deadline (optional): To prioritize clustering deliveries that are time-sensitive within the same area.  
**Why Use It:** DBSCAN is a good choice if your delivery points are not uniformly distributed and have natural clusters (e.g., a mix of urban and suburban areas). It can handle varying densities and doesn’t require you to predefine the number of clusters.

# Improving customer value 
For some of our more significant customer segments from the analysis done previously, we will now give recommendations on how to improve their value. 

### For High Value customers 
Currently, 77% of our customers that belong in the High Value segment are also Amazon Prime members. In order to further incentivize this valuable group of customers to continue spending more and spending frequently, we will be recognizing them for their contributions and reward them accordingly. We plan to do this by offering a tiered rewards system within Prime membership itself, such as splitting it into Basic, Silver and Gold Prime membership. Each tier offers a different range of perks, from standard benefits to exclusive ones for those in higher tiers.   
For example, members can only be upgraded to Silver if they spend above $150 per month and purchase at least once a week. Similarly, gold tier can only be unlocked if members spend above $300 per month and purchase at least once a week.  

For Basic Prime members, they will still retain access to all current available benefits for Prime members. As for Silver members, possible rewards include exclusive Birthday discounts and monthly store credits of $10 to participating stores. Gold members will be eligible for all perks from tiers below it, and will have early access to sale promotions which can guarantee them availability of items, as well as access to free Same-Day delivery without having to hit the minimum spend threshold. 


### For Impatient customers 

We want these customers to continue checking out their carts fast and make quick impulse purchases, but not ask for refunds as often. 
87% of impulsive customers are also easily engaged by ads -> Display more popup ads for impulsive customers, especially those with countdown timers that alert them of limited time deals that are ending soon to invoke a sense of urgency in them and encourage them to checkout these products asap before the timer runs out on the deals
Amazon US currently only accepts Apple Pay, Visa Checkout and Masterpass -> Most popular mobile wallets in North America as of 2024 are Apple Pay, Google Pay and Paypal. Of the 3, Amazon currently only offers support for Apple pay. By expanding support to other mobile wallet options like Paypal and Google Pay which reduces the time-consuming steps in the payment procedure, it offers a more seamless checkout process for impulsive buyers to act on their buying instinct. Customers incentivised to check out their carts more easily because of the hassle-free payment process. 

Reduce refund window: currently Amazon has a relatively long 30-day refund window, can shrink to a medium-length refund window of 2 weeks to allow enough time for customers to inspect item but keeps refunds limited to genuine issues, rather than post-purchase regret
