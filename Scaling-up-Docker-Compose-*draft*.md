# Intro

In the Microservices Architecture era, modern software is built by multiple teams, repositories, projects.  
docker-compose is an awesome tool We've been using in our day to day work from day one.  
It's easy to start and support has a minimal, slick syntax to build and define services.  
The tool supports the` depend_on` parameter that helps you define dependencies between services.  
It covers 99% of use cases and does it well, doesn't require building complex pipelines for development environments.

In the project I'm working on, we have multiple teams and projects with own docker-compose.yml files.  
Unfortunately, We do not have a monolithic repository and building, supporting a development environment has become a nightmare.  
In some slow-going environments, hard to move everything into Kubernetes and Co,  
or We do not want to bring extra layers of complexity and costs to the development environment.

# TODO:
* add something about Docker Swarm
* Kubernetes doesn't build images and using shared folders is a bad idea. =>  
docker-compose is a lighter utility that supports   
build image -> build container -> run cycle

# TL;TR

You can go for Kubernetes, Helm, Microk8s, MiniKube in local development  
if you are starting from scratch.  
But if you are using docker-compose for a while,  
you can go for the proposed solution and use docker-compose as a daily driver or  
intermediate solution for jumping into Kubernetes' world.

Use `${PROJECT?_DIR:-.}` environment variable as a base directory  
for volumes and docker build context.  
Run the wrapper script instead of `docker-compose` CLI  
if your source code directory structure has only one level depth and  
`docker-compose.yml` files in a repository root.

```
#!/usr/bin/env bash
# "$@" <- double quotes are crucial here. 
# Otherwise white spaces in the parameter will be rebuilt and 
# extra parameters won't work if you pass any to the wrapper script
env $(
    for i in */docker-compose.yml; do 
        d=${i%/docker-compose.yml}; p=${d//-/_}; echo ${p^^}_DIR=./$d; 
    done
) \
    docker-compose \
        --project-directory=. \
        --compatibility \
        $(ls */docker-compose.yml | sed 's/^/ -f /gi') "$@"
```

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
* service names in one project don't overlap service names in another.  
Shareable stuff is an exception (mysql, redis, ...)
* All docker-compose files has the same version,  
otherwise docker-compose will throw the error 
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

docker-compose CLI is able to consume an unlimited number of `docker-compose.yml` files.  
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
if you have build directories volumes attached to any of the described services.
```docker-compose $(ls */docker-compose.yml | sed 's/^/ -f /gi') config
ERROR: build path project1/service1 either does not exist, is not accessible, or is not a valid URL.
```

The basic problem is that the build context for the docker-compose is a repository folder.  
We will use environment variables generated from the directory name and '.' as a fallback.
The '.' fallback is required because We want to keep the ability to run docker-compose  
on project bases in test pipelines for example.
```
for i in */docker-compose.yml; do 
    d=${i%/docker-compose.yml}; p=${d//-/_}; echo ${p^^}_DIR=./$d; 
done
```
A docker-compose.yml sample:
```
# project1/docker-compose.yml
version: '3.4'

services:
  service1:
    image: 888/service1
    build:
      context: ${PROJECT1_DIR:-.}/
      dockerfile: ./service1/Dockerfile
    volumes:
      - ${PROJECT1_DIR:-.}/service1:/app
```
The thing that will work:
```
#!/usr/bin/env bash
# "$@" <- double quotes are crucial here. 
# Otherwise white spaces in the parameter will be rebuilt and 
# extra parameters won't work if you pass any to the wrapper script
env $(
    for i in */docker-compose.yml; do 
        d=${i%/docker-compose.yml}; p=${d//-/_}; echo ${p^^}_DIR=./$d; 
    done
) \
    docker-compose \
        --project-directory=. \
        --compatibility \
        $(ls */docker-compose.yml | sed 's/^/ -f /gi') "$@"
```
`env` command populates docker-compose call with PROJECT1_DIR=./project1, PROJECT2_DIR=./project2, ...
Those variables will be used on the parsing step [Environment Variables: the .env file](https://docs.docker.com/compose/environment-variables/#the-env-file).
`--project-directory=.` - forces docker-compose to use ~/src folder for the project.  
`--compatibility` - flag is useful if you want to limit resources used by containers.  

# docker-compose.override.yml
...