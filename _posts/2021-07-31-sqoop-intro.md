---
layout: post
title: Sqoop Intro
date: 2021-07-31
subtitle: Introduction to Sqoop
tags: tech, education, learning, data engineering
---

# What is Sqoop??

Sqoop is bascially a CLI to transfer data between RDB (relational databases) and hadoop.

As of June, 2021, sqoop has been moved to Apache Attic... meaning that the project has been discontinued.

In the act of handling data transfer (import/export), sqoop actually kicks off MapReduce jobs to handle them. Therefore, you can specify how many mappers it can use to do so and so on.

## Importing data

You can connect to the appropriate database and actually move the table straight into Hive directly. Also along with the below code, you can use a '-m' to specify mappers.

below code shows how to move data from database to hadoop (hdfs). Also, you must grant privileges to the appropriate user that is approaching the database with sqoop.

```
$ sqoop import --connect jdbc:mysql://localhost/movielens --driver com.mysql.jdbc.Driver --table movies
```

below code shows how to import data directly into hive

```
$ sqoop import --connect jdbc:mysql://localhost/movielens --driver com.mysql.jdbc.Driver --table movies --hive-import
```

### Incremental imports

To receive data the has been updated since the last import, you can use such mechanisms. 

```
--check-column
```

and

```
--last-value
```

with above parameters, sqoop allows one to move data incrementally.

## Exporting data

Before exporting data, you must create a table aforehand with the appropriate columns for the incoming data. In the parameters, you can specify the delimiters with ASCII code. For example below code uses ASCII '\0001'

```
$ sqoop export --connect jdbc:mysql://localhost/movielens -m 1 --driver com.mysql.jdbc.Driver --table exported_movies -export-dir /apps/hive/warehouse/movies --input-fields-terminated-by '\0001'
```

(Plus, columns must be in the correct order of the incoming data)
