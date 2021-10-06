---
layout: post
title: About Scrapy
date: 2021-10-06
subtitle: Python's crawling framework
tags: fun, side-project, python, crawling, scrapy
---

# Introduction

I started using scrapy to create my crawler for the side project. Since I wanted to create a powerful crawler that can go about the web and collect all related webpages for my ankylos search engine, Python's scrapy seemed a good choice.

# About Scrapy

## What it is

Scrapy is a Python framework for crawling/scraping. Since it has internal engines and asynchronous processes using Twisted, an event-driven network programming engine, it's easier to collect data and process them.

## Installation

If the appropriate prerequisites are met, all you need is a pip installation `$ pip3 install scrapy`.

I highly recommend separating the Python environment in advance, but this applies to all Python projects. Use pipenv if you are unsure which to use. Despite some blackboxes, it has great functionalities such as lock files, dependency management etc.

## Basic Usage

The most basic usage of scrapy starts with `scrapy.Spider`. Beneath is an example code from the Scrapy site.

```python
import scrapy

class BlogSpider(scrapy.Spider):
    name = 'blogspider'
    start_urls = ['https://www.zyte.com/blog/']

    def parse(self, response):
        for title in response.css('.oxy-post-title'):
            yield {'title': title.css('::text').get()}

        for next_page in response.css('a.next'):
            yield response.follow(next_page, self.parse)
```

### Scrapy 'Spider'

To explain some code, `BlogSpider` is basically inheriting from `scrapy.Spider`. A Spider is basically a worker that moves around with the given rules. In the above example, this spider has been given `https://www.zyte.com/blog/` as it's starting point or `start_url`. This Spider's name, by the way, is 'blogspider' according to `name = 'blogspider'`.

When this Spider crawls with this url, it gains other urls. Each url is then passed on to the `parse` function. You can change which callback function is called and set different rules for which callback functions to be called. But this is for more advanced usages.

### Parse Function

The `parse` function receives the url and starts parsing. Remember that scrapy is asynchronous? Well, it is. So after sending the url, or a scrapy Response instance to this callback `parse` function, it continues to collect other urls and continues to send them or parse them with this function. This means that you can have multiple parsing operations happening at the same time. This can be set in settings.py, CLI, etc.

An important thing to notice in this parsing operation is that this function either returns a Python dictionary or a `response.follow` which is simply a scrapy Request object that repeats this process. Well, what does this mean? It means that for each `title` from a list of html elements with the CSS selector `.oxy-post-title` will yield an Item and for each `next_page` from a list of html elements with the CSS selector `a.next` will yield a scrapy Request object. Simply put, the parsing function returns either or at least one of these two. Or I believe you can return both Item and Request.

### Scrapy Scheduler

If a scrapy Item or a dictionary is returned, this means that you have retrieved the information you wanted. If a scrapy Request is returned, this means that you will use the results of this Request to again parse the results. Since scrapy has a LIFO method for crawling and has a scheduler that is in charge of deciding which urls to crawl, this scrapy Request object will be sent to the scheduler.

### Item Pipelines

This isn't everything to scrapy. After you return an Item, you can simply chose to get the output in a JSON line file or a `.jl` file. In this file, each line is a JSON. But what if the item you returned, the python dictionary you returned perhaps doesn't have the info or content you presumed it had?

To sort these validation, cleaning etc. processes, scrapy has a pipeline that handles such 'problems'. Basically, an Item pipeline is a way you can insert data to clean it. For example, you can chose to discard items that don't have anything in the `title` key.

Furthermore, you setup methods such as `open_spider` or `close_spider` that is triggered when each spider starts or ends. By the way, to remind readers, a spider is basically a worker that handles each website and has codes for crawling or scraping processing. So if one wants, one can connect a database on `open_spider` and insert appropriate data then on `close_spider`, one can close the database connections.


## Debugging using scrapy shell

It is quite hard to debug scrapy since it has to crawl all these websites. Even using print statements or items to view what is going on may actually seem very tedious. To cover these difficulties, one can use a scrapy shell. This scrapy shell can be triggered with `scrapy shell url_to_debug`. With this, you open up a scrapy shell with different objects you can test and debug on an interactive shell for scrapy.


## Scrapy structure

There is this image from the book I'm reading on Python Web Scraping and Crawling. 

![scrapy-structure]({% post_images/scrapy-structure.jpg %})

Although it is asynchronous in sending requests and getting urls etc., one thing to be cautious is when parsing, or processing data with pipelines and such, the synchronous tasks such as connecting to databases, inserting or executing queries on databases can block the process and slow the entire process down.

# Conclusion

Although quite a short text, my introduction to and about scrapy is a general text to those wondering if they can and should use Python to crawl. Scrapy is a great project and at the time of writing this post, it is currently at version number 2.5.x.

