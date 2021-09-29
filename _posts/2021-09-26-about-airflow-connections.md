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

## GCP

For a google cloud platform, there are tons of services one can use. Unlike AWS where one only needs an AWS IAM account or role to connect, for GCP, you need a service account but also the appropriate API and services made available for a project. Take google sheets for example. It's actually not part of Google Cloud Platform, per say, until you make this service available in your project by enabling APIs and services.

But that's not all. If you are trying to get a service account of a particular project to access a google sheet that is private, you need to include the service account email to the 'share' component. So unlike AWS, a Google Project Service Account isn't all. You need to allocate and enable the services you need as well as give appropriate access to the account that will be using such APIs or services. Surprisingly, you actually need something called 'scopes' to actually enable the service account connect id to perform actions. For example for Google Sheets there are several scopes you can chose from.

 - https://www.googleapis.com/auth/spreadsheets.readonly
 - https://www.googleapis.com/auth/spreadsheets	
 - https://www.googleapis.com/auth/drive.readonly	
 - https://www.googleapis.com/auth/drive.file	
 - https://www.googleapis.com/auth/drive	

 In the above scopes, you can chose whether the connecting service account only has a 'readonly' access so as to limit what it can do.

 To setup GCP account, you need to create the service account then gain the 'credentials.json' There are several options one can authenticate GCP account. The simplest way in my opinion is to enter this credentials.json contents into 'Keyfile JSON' and enter the scopes in the 'Scopes' section. One thing to note for the scopes section is that each scope is separated with commas. But you don't need to wrap quotation marks around the scopes. That will result in misreading the scope and hence your gcp connection will most likely not work. I know this because I spent 3 hours trying to figure out what went wrong... only to find that I had to erase my double quotation marks ("") surrounding each scope.

# Conclusion

Well... this was a very short post about my own experience as well as a simple text guide (simple, not detailed) for future reference. Wish you all luck!
