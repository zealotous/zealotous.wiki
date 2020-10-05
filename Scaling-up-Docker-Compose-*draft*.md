# Intro

In the Microservices Architecture era, modern software is built by multiple teams, repositories, projects.  
docker-compose is an awesome tool We've been using in our day to day work from day one.  
It's easy to start and support has a minimal, slick syntax to build and define services.
The tool supports the` depend_on` parameter that helps you define dependencies between services. 
It covers 99% of use cases and does it well.

In the project I'm working on, we have multiple teams and projects with own docker-compose.yml files.
Unfortunately, We do not have a monolithic repository and building, supporting a development environment has become a nightmare.
In some slow-going environments, hard to move everything into Kubernetes and Co,  
or We do not want to bring extra layers of complexity and costs to the development environment.

# JRTS@#$%!

I promote Just Run This Stuff/Zero-configuration approaches.   
The development version of a software system should out-of-the-box without extra configuration steps.  
Reasonable defaults shouldn't block the ability of granular configuration.  
For some of the recent Microservices local deployment process looks like:
1. `git pull git@github.com:example/example.git`
2. `make start`

In this post, I'll show how to use docker-compose in the situation  
when you have multiple repositories and docker-compose.yml file per repository.

# What do We have
* Multi-repository project
* A docker-compose file per repository
* docker-compose.yml contains multiple services definitions
* Source code directory looks like:
```
+~/src
|
|  project1
+--+-src/*
|  |
|  +-docker-compose.yml
|
|  project2
+--+-src/*
|  |
|  +-docker-compose.yml
...
```

# Did I mention that everybody MUST follow conventions?
...