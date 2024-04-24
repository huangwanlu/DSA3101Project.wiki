# Docker Containerisation

As seen in the sections before this, we have created so many files for both the backend and frontend side. Managing all these files can be very tedious and it might be hard to keep track of everything. Luckily for us, there is this concept of Docker which allows us to store all our necessary files and applications in containers, which eases the process of running our applications. The following files are all you need to run our applications using Docker. 

<img width="311" alt="Screenshot 2024-04-21 at 8 43 02 PM" src="https://github.com/huangwanlu/DSA3101Project/assets/126158997/98254ae4-6a72-40cb-a387-b0e1cb531c7f">
<img width="312" alt="Screenshot 2024-04-21 at 8 43 22 PM" src="https://github.com/huangwanlu/DSA3101Project/assets/126158997/9ff84a04-a4db-4b8a-be28-d64149c50bcf">

* `main_Dockerfile`: This file contains instructions for setting up the backend and FastAPI components of our application.
* `requirements.txt`: Here, we listed all the libraries our application needs to run the backend and FastAPI smoothly.
* `react_Dockerfile`: This file handles the frontend part of our application.
* `package.json`: It contains all the necessary packages for the frontend.
* `docker-compose.yaml`: Connects our backend and frontend Dockerfiles, allowing for seamless communication.

<img width="1083" alt="Screenshot 2024-04-22 at 10 20 07 AM" src="https://github.com/huangwanlu/DSA3101Project/assets/126158997/bf7afe5d-3a7b-434b-b491-6cddc0a69f38">
<img width="1079" alt="Screenshot 2024-04-22 at 10 22 21 AM" src="https://github.com/huangwanlu/DSA3101Project/assets/126158997/df9d953d-5680-4852-9de7-467402ded764">

The top image is the Dockerfile for our backend server while the bottom image is the Dockerfile for our frontend server. In the Dockerfiles, we specified which base images to use using the "FROM" instruction and set up the working directories using the "WORKDIR" instruction. This ensures that our commands and files are in the right place within the container. We also copied over necessary project files into the container, installed dependencies, and exposed the necessary ports for communication between containers.

After creating these 2 Dockerfiles, we created a docker-compose file, which contains instructions on building 2 containers for these Dockerfiles at the same time.

<img width="1082" alt="Screenshot 2024-04-22 at 10 32 44 AM" src="https://github.com/huangwanlu/DSA3101Project/assets/126158997/22016c16-a546-4afb-86a5-51c9fd431989">

Additionally, we also created our own custom network for the ease of communication between our two containers. Once the `docker-compose.yaml` file is set up, we are now ready to run our application by just typing `docker-compose up` in our terminal. This command build both containers at the same time, and runs them instantly. All we have to do now is visit our local host with the specified ports to get our application up and running!

Essentially, think of this docker process as opening a recipe book (docker compose file), which contains the recipes for cooking different meals (various Dockerfiles). once we open this book (running docker compose file), we are able to cook any meal we want (start up our web application). It's as simple as that!