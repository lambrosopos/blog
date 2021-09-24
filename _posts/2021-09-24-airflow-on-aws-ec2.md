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
