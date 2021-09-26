---
layout: post
title: Airflow on AWS EC2
date: 2021-09-24
subtitle: with docker-compose
tags: tech, python, airflow, data engineering
---

# Introduction

Setting up airflow on AWS EC2 with docker-compose isn't all that hard, if all that is required is indeed simply setting up airflow.

What one should take in mind is how to process the airflow logs, metadata and dag storage and how can one separate docker-compose build config/deployment and actual dags themselves.

In this short post, I will comment on how I setup my airflow environment.

# Setting up airflow with docker-compose

The very first airflow I met was 'python' airflow. Without knowing anything, I simply 'installed' airflow with Python PIP.

Then, I found out that airflow was more than a simple flask server. It was composed with airflow workers, airflow server, a flower, and celery, along with redis and postgresql for its database (that is from airflow basic setup in documentation).

After that, I started to mess around with setting up airflow environments and running DAGs (directed acyclic graph). As a data engineer just entering this field, it wasn't easy getting to know how airflow exactly 'works'. My job involved doing other things besides studying, so I only had little time to learn about this 'airflow', a workflow management tool.

Finally, I stumbled upon some medium articles and stackoverflow answers and managed to setup airflow with a docker container with help from 'puckel'. Running a docker environment with puckel was easy since all you had to do was simply run the docker image.

However, for me to manage an airflow environment for deployment, puckel's image wasn't going to cut it. I originally thought of running up a kubernetes environment... but with my current company developer pool (being myself only), I had to come up with something easier to manage. So I was able to start a docker-compose with the help from airflow documentation.

It was actually pretty easy. All you had to do was download the docker-compose.yaml file, setup a .env file, then just run it.

After experimenting for some time, I decided to seperate the metadata database which was a simple SQLite container. So I started an AWS RDS PostgreSQL (freetier) 12.6 and changed the yaml file. Then, I changed the default admin user/password that is created with 'airflow-init' command.

With these settings, I got an EC2 instance running with 4gb RAM and started docker-compose there.

Then, I decided to store the logs remotely on S3. So that was the next step. One of my colleagues managed to setup a remote logging on S3 by touching the airflow.cfg file (which should be edited and applied in airflow containers).

That's it. Quite simple actually, now if you don't have a HTTPS... which is probably going to be my next step... you should update the inbound network settings for the security group connected to EC2 and match it with the ports on docker-compose.yaml file (or you can edit the yaml so that the webserver listens on 80 or 8080).


