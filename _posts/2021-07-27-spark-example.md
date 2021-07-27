---
layout: post
title: Spark Example
date: 2021-07-27
subtitle: Simple spark notes
tags: tech, education, learning
---

Resilient Distributed Dataset (RDD)

Way of storing keys and values of informations.

## The SparkContext

You create RDD within the SparkContext environment where your driver program runs with.

You can also create one from a HiveContext or the following:
- JDBC
- Cassandra
- HBase
- Elasatisearch
- JSON, CSV... etc...

Once you have an RDD, a transoformation can be performed:
- map
- flatmap
- filter
- distinct
- sample
- union, intersection, subtract, cartesian

For example a map can be such

```
rdd = sc.parallelize([1, 2, 3, 4])
squaredRDD = rdd.map(lambda x: x*x)

#=> 1, 4, 9, 16
```

## RDD actions

There are different actions one can perform not just map and reduce

For example:
- collect: take an RDD and use it as an object
- count: tally
- countByValue: tally by unique values
- take: similar to taking a sample
- top
- etc...

In a driver program, nothing will actually begin until an action is called upon.

Spark will be thus creating a chain of dependencies until an action is created and only when an action is created, Spark will start to figure out the quickest path through the dependencies and start the job.

## Spark example script

```python
from pyspark import SparkConf, SparkContext

def loadMovieNames():
	movieNames = {}
	with open("ml-100k/u.item") as f:
		for line in f:
			fields = line.split('|')
			movieNames[int(fields[0])] = fields[1]
	return movieNames


def parseInput(line):
	fields = line.split()
	return (int(fields[1]), (float(fields[2]), 1.0))

if __name__ == "__main__":
	conf = SparkConf().setAppName("WorstMovies")
	sc = SparkContext(conf=conf)

	movieNames = loadMovieNames()

	lines = sc.textFile("hdfs:///user/maria_dev/ml-100k/u.data")

	movieRatings = lines.map(parseInput)

	ratingTotalsAndCount = movieRatings.reduceByKey(lambda movie1, movie2: (movie1[0] + movie2[0]))

	averageRatings = ratingTotalsAndCount.mapValues(lambda totalAndCount : totalAndCount[0] / totalAndCount[1])

	sortedMovies = averageRatings.sortBy(lambda x: x[1])

	results = sortedMovies.take(10)

	for result in results:
		print(movieNames[result[0]], result[1])
```
