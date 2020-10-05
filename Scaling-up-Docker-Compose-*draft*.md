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

# Jun Run This S@#$%!

I promote Just Run This Stuff/Zero-configuration approaches.   
The development version of a software system should out-of-the-box without extra configuration steps.  
Reasonable defaults shouldn't block the ability of granular configuration.  
For some of the recent Microservices local deployment process looks like:
1. `git pull git@github.com:example/example.git`
2. `make start`

In this post, I'll show how to use docker-compose in the situation  
when you have multiple repositories and docker-compose.yml file per repository.

# What do We have?
* Multi-repository project
* A docker-compose file per repository
* docker-compose.yml contains multiple services definitions
* All docker-compose files has the same version, otherwise docker-compose will throw the error 
```docker-compose -f ./project1/docker-compose.yml -f ./project2/docker-compose.yml ps
ERROR: Version mismatch: file ./project1/docker-compose.yml specifies version 3.0 but extension file ./project2/docker-compose.yml uses version 3.4
```
```
# This snippet sets `version: '3.4'` for every */docker-compose.yml within current directory
ls */docker-compose.yml \
    | xargs -n1 -i'{}' sed -i -E "s/version.+/version: '3.4'/gi" {}
```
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

One of the possible solutions is to keep copy-paste `*/docker-compose.yml` file into  
one gigantic `docker-compose.yml` file. But I'm not going for this.  
All microservices self-contained and able to run  
from a repository directory with `docker-compose up -d` command.
But docker-compose will create separate networks, container namespaces.  
This makes impediments to our developer experience and seamless communication between containers. 

docker-compose cli is able to consume an unlimited number of `docker-compose.yml` files.  
We will use that to build a simple wrapper script around docker-compose.

```
#!/usr/bin/env bash
# "$@" <- double quotes are crucial here. 
# Otherwise white spaces in the parameter will be rebuilt and 
# extra parameters won't work if you pass any to the wrapper script

docker-compose $(ls */docker-compose.yml | sed 's/^/ -f /gi') "$@"
```

# Did I mention that everybody MUST follow conventions?
It would be too easy right?
Unfortunately, the script above won't work  
if you have build directories volumes attached to any described services.


# docker-compose.override.yml
...