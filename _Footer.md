# Introduction 

Imagine you work in a bank. What do you think are some major challenges that banks face? For our group project, we worked closely with GXS bank, a bank which specialises in providing digital banking services tailored to the needs of Singapore’s everyday consumers and small businesses. They have communicated to us that one of their major challenges is dealing with and predicting customer churn. With a wide range of new technology available at our disposal, we aim to tackle this issue through a data driven approach. 

# Project Objectives

We have 2 main objectives for our project. Firstly, we aim to aid GXS in its churn prediction. Given various features of each customer, such as age, credit score and tenure, our project should help to predict whether that customer is likely to churn. Secondly, through the results generated, we intend to provide suggestions to GXS with regards to reducing churn activities. With all these model implementation running behind the scenes, we need something on our frontend to display these results and insights. We decided to also create a web application, packed with insights and information generated after running our model. As such, our secondary objective is to develop a user-friendly interface to allow users of our web application to comprehend and understand our visualisations easily, as well as to allow users to navigate through our web application with much ease. 

# Project Scope

With these broader objectives in mind, let's delve deeper into our project by looking at our project scope.

Firstly, to help with churn prediction, we implemented machine learning models to generate highly accurate predictions. This would allow GXS to intervene on their end and make necessary changes to retain their customers. Secondly, we decided that it would be crucial to identify the key features that lead to customer churn. By pinpointing the features that contribute most to churn, we are then able to generate unique insights and suggestions tailored to those particular features to help GXS with its customer retention. Lastly, to aid in user-experience, we have included various features in our web application, such as customised filtering of customer churn data and a wide range of visualisations to help users understand complex results easily.


# Project Requirements

We have defined 3 main requirements for our project, to ensure that the product that we have created is of high quality. Firstly, our product should be able to achieve a high level of accuracy in predicting customer churn. To ensure this, we have implemented many machine learning models and evaluated each model's performance in predicting churn by tapping on evaluation metrics like accuracy. Subsequently, we chose the model which generated the highest accuracy score. Secondly, our product should feature a user interface that is both intuitive and informative. It offers real-time churn prediction and addresses user requirements, facilitating simpler interpretation of intricate data and thereby supporting more informed decision-making. Finally, our product emphasises advanced data pre-processing techniques to streamline data preparation and enhance data quality for predictive modelling.

# Docker Containerisation

As seen in the sections before this, we have created so many files for both the backend and frontend side. Managing all these files can be very tedious and it might be hard to keep track of everything. Luckily for us, there is this concept of Docker which allows us to store all our necessary files and applications in containers, which eases the process of running our applications. The following files are all you need to run our applications using Docker. 

<img width="311" alt="Screenshot 2024-04-21 at 8 43 02 PM" src="https://github.com/huangwanlu/DSA3101Project/assets/126158997/98254ae4-6a72-40cb-a387-b0e1cb531c7f">
<img width="312" alt="Screenshot 2024-04-21 at 8 43 22 PM" src="https://github.com/huangwanlu/DSA3101Project/assets/126158997/9ff84a04-a4db-4b8a-be28-d64149c50bcf">

* main_Dockerfile: This file contains instructions for setting up the backend and FastAPI components of our application.
* requirements.txt: Here, we listed all the libraries our application needs to run the backend and FastAPI smoothly.
* react_Dockerfile: This file handles the frontend part of our application.
* package.json: It contains all the necessary packages for the frontend.
* docker-compose.yaml: Connects our backend and frontend Dockerfiles, allowing for seamless communication.

<img width="1083" alt="Screenshot 2024-04-22 at 10 20 07 AM" src="https://github.com/huangwanlu/DSA3101Project/assets/126158997/bf7afe5d-3a7b-434b-b491-6cddc0a69f38">
<img width="1079" alt="Screenshot 2024-04-22 at 10 22 21 AM" src="https://github.com/huangwanlu/DSA3101Project/assets/126158997/df9d953d-5680-4852-9de7-467402ded764">

The top image is the Dockerfile for our backend server while the bottom image is the Dockerfile for our frontend server. In the Dockerfiles, we specified which base images to use using the "FROM" instruction and set up the working directories using the "WORKDIR" instruction. This ensures that our commands and files are in the right place within the container. We also copied over necessary project files into the container, installed dependencies, and exposed the necessary ports for communication between containers.

After creating these 2 Dockerfiles, we created a docker-compose file, which contains instructions on building 2 containers for these Dockerfiles at the same time.

<img width="1082" alt="Screenshot 2024-04-22 at 10 32 44 AM" src="https://github.com/huangwanlu/DSA3101Project/assets/126158997/22016c16-a546-4afb-86a5-51c9fd431989">

Additionally, we also created our own custom network for the ease of communication between our two containers. Once the docker-compose.yaml file is set up, we are now ready to run our application by just typing "docker-compose up" in our terminal. This command build both containers at the same time, and runs them instantly. All we have to do now is visit our local host with the specified ports to get our application up and running!

Essentially, think of this docker process as opening a recipe book (docker compose file), which contains the recipes for cooking different meals (various Dockerfiles). once we open this book (running docker compose file), we are able to cook any meal we want (start up our web application). It's as simple as that!


