# Instructions for running the Docker container
Install docker. Specific instructions found in canvas.

Ensure docker engine has started up before continuing to the next step.

In your command prompt, use the docker pull command `docker pull gridten/techtacularproj` to download the Docker image. 

Start the container from the image using `docker run -p 8888:8888 gridten/techtacularproj`. 

![image](https://github.com/user-attachments/assets/0d8e3e8f-073f-4226-a70f-8502135750ae)

Copy the token from the output. It will be used to login to the local host webpage. 

Head to `http://localhost:8888/login`. 

![image](https://github.com/user-attachments/assets/76fcfb98-1df8-4f26-88ef-75f8253f94fc)

Input the token copied from the command prompt into the login page to access all our files and data. 


# API Usage
We used OpenAI and Tavily Search API in our LLM optional bonus quesition. More information can be found in [this](https://github.com/choy-qi-hui/dsa3101-group2/wiki/LLM-Optional-Bonus-Question#how-can-we-use-llms-to-enable-natural-language-based-product-search-and-discovery) section.


