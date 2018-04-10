# Welcome to IEEE UP SB's Docker workshop!

## Before we begin...

This workshop will introduce you to the wonders of Docker and the concept of containerization! To make sure that you can follow along with all of the hands-on examples, please make sure that you have Docker installed and properly configured on your computer.

Here are some links with a guide on how to install Docker:

[Install Docker](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1) (notice the left sidebar where you can select your OS)

[Install docker-compose](https://docs.docker.com/compose/install/)

### ⚠️ WARNING ⚠️

Installing Docker on Windows is *technically* possible. My personal experience with it has been fairly awful. I've legit seen a computer get bricked by Docker on Windows. Also it screws up your virtualization engines, which means you might not be able to have both VMs and Docker running at the same time.

An alternative would be to spin up a linux VM and install Docker there. Does it defeat the purpose? Not... really. We'll cover that in the workshop 😉

### Common problems

#### You get permission errors and can only run docker with sudo

Solution: Add yourself to the ```docker``` group on linux (steps below)

Copy these lines to a terminal
```
sudo gpasswd -a $USER docker
newgrp docker
```

Confirm that it worked: 
```
docker run hello-world
```

#### You have Docker on Windows and nothing works!

God help your cursed soul...

## On the menu

We'll cover the following topics in this workshop

+ What is Docker?
+ What is a container?
+ Isn't that just a Virtual Machine? I've been conned!
+ Docker basics
+ Docker-compose



