# Run Docker via Docker Image on DockerHub
Install Docker. Specific instructions found in Canvas.

Ensure Docker engine has started up before continuing to the next step.

In your command prompt, use the docker pull command `docker pull gridten/techtacularproj` to download the Docker image. 

Start the container from the image using `docker run -p 8888:8888 gridten/techtacularproj`. 

![image](https://github.com/user-attachments/assets/0d8e3e8f-073f-4226-a70f-8502135750ae)

Copy the token from the output (underlined in red in the screenshot above). It will be used to login to the local host webpage. 

Head to `http://localhost:8888/login`. 

![image](https://github.com/user-attachments/assets/76fcfb98-1df8-4f26-88ef-75f8253f94fc)

Input the token copied from the command prompt into the login page to access all our files and data. 

# Run Docker via Downloading Docker Project

Install Docker. Specific instructions found in Canvas.

Ensure Docker engine has started up before continuing to the next step.

Download our entire Docker project by downloading the docker folder from https://drive.google.com/drive/folders/1i-bJM3qT-W6Slf4lo10aOOir15ghRt6Z?usp=sharing 

![image](https://github.com/user-attachments/assets/ac4d25f5-7234-495f-a593-d572a27f6269)

Google drive will automatically convert the download into a zipped file.

Extract all from the zipped file.

![image](https://github.com/user-attachments/assets/297c946c-7ec7-4b8f-906c-612956fe4dc1)

Open the folder until you see this page.

![image](https://github.com/user-attachments/assets/49def3f2-add4-4aab-af97-7aef9a539729)

Next, copy the file path.

![image](https://github.com/user-attachments/assets/4979492d-6ba6-4f07-beac-47f719adea69)

Paste this file path on the command prompt with "cd " infront to change your working directory.

![image](https://github.com/user-attachments/assets/ad3cd171-c26f-48d3-b1ad-1f5f9bd59d5d)

Use the docker build container command `docker-compose up --build` to start a Docker container with our Docker image. 

![image](https://github.com/user-attachments/assets/b2b7a333-cbc0-4346-b2cf-bab91d20ecd3)

Copy the token from the output (underlined in yellow in the screenshot above). It will be used to login to the local host webpage. 

Head to `http://localhost:8888/login`. 

![image](https://github.com/user-attachments/assets/76fcfb98-1df8-4f26-88ef-75f8253f94fc)

Input the token copied from the command prompt into the login page to access all our files and data. 

# API Usage
We used OpenAI and Tavily Search API in our LLM optional bonus quesition. More information can be found in [this](https://github.com/choy-qi-hui/dsa3101-group2/wiki/LLM-Optional-Bonus-Question#how-can-we-use-llms-to-enable-natural-language-based-product-search-and-discovery) section.


