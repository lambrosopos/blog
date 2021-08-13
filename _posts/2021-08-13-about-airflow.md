---
layout: post
title: About Airflow
date: 2021-08-13
subtitle: Starting Airflow
tags: tech, python, airflow, data engineering
---

# Introduction

Airflow, developed first by airbnb, appeared to manage the vast amount of workflows.

Simply put, airflow is workflow management with code. By code, I mean python. So a python programmer can easily use airflow to control workflows.

# Characteristics

## Operators

As already mentioned above, airflow can be used with python. Making it easier to control the necessary jobs. Along with python code, airflow uses operators. Operators are simply put tools to help code. For example, there is a bash operator, postgres operator, google operator etc, which allows easier control. 

Basically they are tools that can be used like libraries.

## DAG

Directed Acyclic Graph is the form of workflow airflow uses. Thinking it as a graph is helpful, except for the fact that there is no circular flow. In other words, it is a one-way road except for the fact that multiple nodes can connect to one and vice versa.

This allows careful control since one can organize the nodes in such a way that a single node leads to many other nodes and other nodes lead to a single node. And during such flow, they can wait for other nodes to complete.

## Not exactly an ETL tool

Unlike what some people may think, airflow itself is not an ETL tool. It is only a workflow management tool, meaning it uses DAGs with code to control different operations.

One can use code to organize and construct code for ETL process which means that airflow when used in the right situation can be quite powerful.

By managing workflows, airflow is able to schedule itself in intervals or in conditions, allowing periodic runs while being able to keep the logs of all such runs.
