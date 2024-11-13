
# Challenges faced and how they were overcome

## Data Access and Quality Issues 
It was difficult to obtain a comprehensive dataset for an actual e-commerce, especially Amazon, due to a lack of access to private information and privacy concerns. Without direct access to Amazon’s private customer data, our analysis had to rely on public datasets and available information. Most of the information we managed to find lacked quite some information that was necessary for a more thorough analysis of a customer's purchasing behaviour, such as their refund rates, Prime membership status etc. 

To overcome this, we ended up having to carry out simulation and feature engineering to create more relevant features that can help to capture important information on our customers. For instance, we generated synthetic variables like estimated average refund rates or Prime membership status for customers using published information on e-commerce customer behavior and Amazon. 

## Ensuring interpretability of results 
Prior to this project, most of our members had some form of experience with data processing, modelling and other technicalities required in a data science project. However, we found it a challenge to translate our technical findings into insights that are more interpretable for potential stakeholders and senior management. When constructing our presentation and explanations, we tried to constantly remind ourselves to always relate back to our business objectives and simplify complex concepts by reducing statistics and technical jargons. We also referred to and learnt from external marketing companies and how they structured their presentation slides, in order to craft better slides that could emphasize on our key findings. 


# Insights gained during the project
Through this project, we gained better insight on how a real-world data science project would be like, and the importance of balancing technical and business considerations when working through such a project on e-commerce. We learnt that, while technical implementations and analysis are able to provide concrete findings, merely relying on these alone is insufficient unless coupled with the needs of the business in mind. 


# Reflections on the team's approach and process
Initially our approach to the entire project was more of a technical one rather than from a business perspective. We focused more on the mechanics behind data processing and model building without fully taking into account the context of our business and its objectives. For example, when creating our customer segmentation model, we were initially preoccupied with just blindly carrying out PCA and clustering to get clusters of our different customers, without giving much consideration to the context of our business and metrics we wanted to measure. Only after rethinking through our approach, we then scraped the idea of running machine learning models, and segmented our customers purely using identifiable metrics and implementing thresholds suitable for the context of our e-commerce. Ultimately, after consultations with our TAs and the professor, we re-evaluated our processes and redid our analysis to factor Amazon's business context into consideration. 

