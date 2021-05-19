# Multi-Stage Builds

Multi-stage builds are a method of organizing a Dockerfile to minimize the size of the final container, improve run time performance, allow for better organization of Docker commands and files, and provide a standardized method of running build actions. A multi-stage build is done by creating different sections of a Dockerfile , each referencing a different base image. This allows a multi-stage build to fulfill a function previously filled by using multiple docker files, copying files between containers, or running different pipelines.


## Creating a Multistage Dockerfile

With multi-stage builds, you use multiple FROM statements in your Dockerfile. Each FROM instruction can use a different base, and each of them begins a new stage of the build. You can selectively copy artifacts from one stage to another, leaving behind everything you don’t want in the final image. To show how this works, let’s adapt the Dockerfile from the previous section to use multi-stage builds.


We can have the same tiny image without much complexity as in builder pattern.

Here i am using this https://github.com/opstree/spring3hibernate.git repository as a example.

Inside spring3hibernate you'll find the following dockerfile


we told Docker that this image is a stage. We will be able to reference it in other stages. We can copy specific files and folders from this image with the command COPY --from=<Stage Name> 

Our Multi stage Dockerfile is starting to take shape. We need to add the tomcat stage, and we are done.

The COPY --from=builder tells Docker to precisely copy the files inside the /usr/src/mymaven/target/Spring3HibernateApp.war  inside our tomcat  container.


