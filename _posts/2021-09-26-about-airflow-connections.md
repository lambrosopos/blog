---
layout: post
title: Airflow Connections
date: 2021-09-24
subtitle: with AWS, Google Cloud Platform (Google Sheets)
tags: tech, python, airflow, data engineering
---

# Introduction

Setting up airflow connections can be quite a messy challenge. But once you get to know them, it's very, very simple.

To setup your AWS, GCP connection, you need an AWS account and a GCP account (I'm assuming you already have them).

## AWS

First you need to decided whether you want to connect with an IAM account or an AWS role.

For me, I used an IAM account with appropriate permissions. Upon creating this IAM account, you need AWS access key id and the AWS secret access key.
There are a few ways to store credentials in airflow. CLI or with the web interface. I used the web interface since it's easier... and you don't have to enter into the container environment... On the navigation menu there should be a 'connection' under 'Admin'.

If using Airflow 2.0, you should see a plus sign. After pressing on it, you can select the type of connection -> which will be 'Amazson Web Services'. Name your connection id or 'conn_id' which will be used in your dags to connect with AWS with the account.

Then on the 'extra' menu, paste in the AWS access key id and secret access key in JSON format. For example: { "aws_access_key_id": "XXXXXXX", "aws_secret_access_key": "XXXXXXX" }

That's it!

Then you get to use this connection with the connection id you entered.
