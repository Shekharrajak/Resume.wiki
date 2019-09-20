# Pitch

What's a good way to Set up many development version(s) ? Developers need consistent isolated development environment, running exact same container(s) as what runs in production, automated test tools, package, ship & deliver. Let's touch features of docker to make it run Ruby programs/web apps.

# Description

### Outlines

*  First 5 minutes, I'll be talking about current developers need and present solution.
* Next 5 minutes, what is [docker](https://www.docker.com/) and how it can solve these problems.
* Next 10 minutes, I'll be demonstrating, how I use docker for the Ruby gem [daru-view](https://github.com/shekharrajak/daru-view) I created during [Google Summer of Code 2017](https://summerofcode.withgoogle.com/archive/2017/projects/5267803426783232/) under [SciRuby](http://sciruby.com/). 
* After 20 minutes I will have delivered the enough knowledge for the docker, and next 5 minutes I will let the audience know about the some advance features in docker that they can learn from various resources, to get the maximum power of docker. Q/A along with this.

### Contents

[Wikipedia says](https://en.wikipedia.org/wiki/Docker_(software)) : 

"Docker containers wrap up a piece of software in a complete filesystem that contains everything it needs to run: code, runtime, system tools, system libraries — anything you can install on a server. This guarantees that it will always execute the same, regardless of the environment it is running in." 

#### Basic terms of docker 

* [Docker Container](https://www.docker.com/what-container)
* [Docker Image](https://docs.docker.com/engine/reference/commandline/images/#list-image-digests)
* [Dockerfile](https://docs.docker.com/engine/reference/builder/)
* [Docker Compose](https://docs.docker.com/compose/)
* [Docker Repository and Docker Hub](https://docs.docker.com/docker-hub/repos/)
* [Docker Daemon, Docker Client and Docker Engine](https://docs.docker.com/engine/docker-overview/#docker-engine)
* [Docker Swarm](https://docs.docker.com/engine/swarm/)
* [Docker Machine](https://docs.docker.com/machine/)

#### Docker for Developers

* Reproducibility and Developer teams
* Isolation
* Security
* Environment Management
* Continuous Integration

##### Creating Custom Images and Containerizing Your Application

Sample dockerfile to **build** an image of an small ruby program. We will **run** the image and play with this container. Using Docker Compose in development adds an important constraint: your services are not on the same machine anymore.

##### Container Logs

Learn how you can see or capture the logs of  the container(s) and services. 

#### Docker for Ruby developers

In this section I will demonstrate, how you can setup a development version of real world software.
I will use [daru-view](https://github.com/shekharrajak/daru-view), and will setup the development version.  After creating an image and running it in a container, I will show volume sharing techniques as well. Audience will understand how I have created an consistent isolated container,  integrated CI which is easy and fast to ship.

#### Docker for Ruby Web applications

Since in [daru-view](https://github.com/shekharrajak/daru-view) is a data visualization gem, that can generate charts, map, table in IRuby notebook as well as any Ruby Web applications (Rails/Sinatra/Nanoc/Hanami), so I will modify my image and will use  [daru-view](https://github.com/shekharrajak/daru-view)  gem for plotting in different Ruby web apps. That means different environments in one system.

### Advance and new features of docker 

Now audience have understood the docker and they can learn many more powerful features of docker. I will share some good resources and let them know about docker swarm,  docker machine, Dealing with Logs, .



# Notes

### Technical requirements

Prior experience with docker is not a necessity but having some exposure to Ruby development, version control system, Unix System is recommended. 

At the starting talk basic developers need, basic docker features will be convered. So starting point anyone(entry/intermediate) can understand the docker concepts. Slowly moving to docker fo developers, expert Ruby developers will get ideas to use docker in their development system and how they can solve most of the development conflicts because of using having multiple environments.

### Why I'm the best person to speak on this subject

When I learnt docker, I solved most of the development problems by containerzing my app, which consists of around 7 microservices, tools like jenkins, kafka, tomcat server, svn server and database (mysql, mongo, redis, neo4j, cassandra). I have already used docker in different platforms and for different technologies like Spring boot app, Angular 4 App, Python, Ruby gems, Ruby Web applications. Hence I have faced many problems and learnt docker deeply to use it effectively. I want to share my this experience and knowledge to audience .