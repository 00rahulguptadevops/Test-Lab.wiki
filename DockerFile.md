# What is Dockerfile

A Dockerfile is a text document used to indicate to Docker a base image, the Docker settings you need, and a list of commands you would like to have executed to prepare and start your new container.

* It describes step-by-step instructions of all the commands you need to run to assemble a Docker Image.
* The docker build command processes this file generating a Docker Image in your Local Image Cache, which you can then start-up using the docker run command, or push to a permanent Image Repository.

## Create a Dockerfile

Creating a Dockerfile is as easy as creating a new file named “Dockerfile” with your text editor of choice and defining some instructions. The name of the file

# First Dockerfile
I am using this repo https://github.com/opstree/spring3hibernate.git for dockerfile demo

## Dockerfile

![](https://github.com/00rahulguptadevops/Test-Lab/blob/master/image/img1.png)


The first thing you will do when you start creating your Dockerfile is in indicate the base image. Your base image can be any existing Docker image but typically you will start with an operating system image or a specific application framework. Docker image I am using maven.

                                                  `FROM <image name>`


FROM is the Dockerfile instruction to indicate the base image. For this Docker image we are using the officially published maven image on Docker Hub. Also notice the version of the Docker image we are using maven:3.3-jdk-8. From this version name you can see we will be using maven:3.3-jdk-8.




