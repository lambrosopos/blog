---
layout: post
title: Hive Intro
date: 2021-07-30
subtitle: Introduction to Hive
tags: tech, education, learning, data engineering
---

# What is Hive??

Let's you write standard sql queries that can be executed around an entire cluster. This means that even though it "looks" like sql, underneath, there are different operations performed.

For example using Hive on top of HDFS with MapReduce. Basically translating sql query into mappers and reducers, figuring out how to tie them together and execute them globally.

If you already know sql, it can be quite handy.

However it's not sql, it's HiveQL.

# Why Hive??

Interactive in nature -> type sql queries just like in a normal database.

Since it operates on top of a cluster, it is very scalable... able to work with "big data" on a cluster.

Makes queries with OLAP (Online Analytical Processing) more easier than, for example, writing Java code with MapReduce.

Highly optimized and highly extensible (user defined functions, JDBC/ODBC driver)

## Why not Hive??

High latency - not for OLTP... data are de-normalized. SQL is limited.

No transactions are available. No record-level updates, insert, deletes etc. (basically not a relational database).


# HiveQL

Pretty much similar to MySQL with some extensions.

For example, "views" allow complex queries to store results of a query... which allows subsequent queries can use as a table.

Allows you to specify how data is stored and partitioned.

## Example

```
CREATE VIEW topMovieIDs AS
SELECT movieID, count(movieID) AS ratingCount
FROM ratings
GROUP BY movieID
ORDER BY ratingsCount DESC;

SELECT n.title, ratingCount
FROM topMovieIDs t JOIN movie_names m ON t.movieID = m.movieID;
```

after running the above example, you have a view created with this code.

Thus if you execute this again, an error will occur since the view already exists.

Thus you can change the code to the following

```
CREATE VIEW IF NOT EXISTS topMovieIDs AS
...
```

Or simply delete the view thereafter with

```
DROP VIEW topMovieIDs;
```
