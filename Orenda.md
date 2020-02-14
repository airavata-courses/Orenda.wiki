Welcome to the Orenda wiki!

# Getting Started

This document is a step-by-step guide to have the system up and running on your machines.

### Clone the project from Assignment_1 branch
```
git clone -b Assignment_1 https://github.com/airavata-courses/Orenda.git
```

### Pre-requisites (You can easily find the installation instructions at the provided link)
[After all installations, please add the appropriate folder to the path variable of your system as per requirements. You can find the instructions for the same in the links provided below.]

1. [NodeJS](https://nodejs.org/en/download/)
2. [Docker](https://www.docker.com/products/docker-desktop)
(If your Mac or Windows system does not meet the requirements of Docker Desktop, download the latest release of Docker Toolbox: 
[Docker Toolbox](https://github.com/docker/toolbox/releases))
3. [Python](https://www.python.org/downloads/)
4. [Java](https://java.com/en/download/manual.jsp)
5. [Spring Boot](https://spring.io/tools3/sts/all)
6. [Maven](https://maven.apache.org/download.cgi)

 
# Setting up kafka
```
Before setting up kafka, make sure you have docker running and none of the containers are using ports 9092,2181.
You can view running containers by using 'docker ps -a' command and stop the container by using 'docker stop <container id>' command.
start docker, open cmd/terminal in kafka directory of Orenda project and run the command given below:
->   docker-compose up
This should start kafka/zookeeper and create the required topics

```


# Setting up each micro-service

## 1. User Management

### Execute the service
```
Note: make sure nothing is running on localhost port 5009 on your system

 1. open cmd/terminal in userManagement directory
 2. run 'npm install' command to install required packages
 3. run 'node server.js' command to start the service
```

## 2. Data Retrieval

### Execute the service
```
 1. open Windows PowerShell/terminal in dataRetrieval directory
 2. Mac: run 'source venv/bin/activate' command to switch to virtual environment
    Windows: run 'venv\bin\activate' command to switch to virtual environment
 3. python -m pip install --user --upgrade pip
 4. run 'pip install -r requirements.txt' command to install required packages
 5. run 'python app.py' command to start the service
```

```
Note: If you come across an error that says "Cannot uninstall docutils", 
run 'pip install --ignore-installed docutils'
```


## 3. Data Modelling

### Execute the service
```
Note: make sure nothing is running on 127.0.0.0:8080 on your system
 1. open PowerShell/terminal in dataModelling directory
 2. Mac: run 'source venv/bin/activate' command to switch to virtual environment
    Windows: run 'venv\bin\activate' command to switch to virtual environment
 3. python -m pip install --user --upgrade pip
 4. run 'pip install --user -r requirements.txt' command to install required packages
 5. run 'python app.py' command to start the service
```

## 4. Data Analysis

### Execute the service
```
 1. open cmd/terminal in data_analysis directory
 2. run mvn clean && mvn spring-boot:run command to start the service
```

## 5. Session Management

### Execute the service
```
Note: make sure nothing is running on localhost port 8000 on your system
 1. open cmd/terminal in sessionManagement directory
 2. run 'npm install' command to install required packages
 3. run 'node server.js' command to start the service
```

## 6. API

### Execute the service
```
Note: make sure nothing is running on localhost port 5000 on your system
 1. open cmd/terminal in APIgateway directory
 2. run 'npm install' command to install required packages
 3. run 'node server.js' command to start the service
```


## 7.User Interface

### Execute the service
```
Note: make sure nothing is running on localhost port 4000 on your system
 1. open cmd/terminal in frontend directory
 2. run 'npm install' command to install required packages
 3. run 'npm audit fix' command to fix vulnerabilities
 4. run 'npm start' command to start the service
```

***
## Accessing the service after the setup is done
 * Now you can go to localhost:4000 to access the services from the User Interface
 * You can create an account by clicking sign up link and providing the necessary details
 * You can login with your credentials
 * You can submit a task by selecting a date and provided radar stations on the 'submit task' tab
 * After your task is submitted, you can view your results and pasts sessions on 'sessions' tab
 * Feel free to create issues [here](https://github.com/airavata-courses/Orenda/issues/new) related to errors and fixes with appropriate labels and brief description 
