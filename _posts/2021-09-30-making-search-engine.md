---
layout: post
title: Making Search Engine
date: 2021-09-24
subtitle: starting new side project
tags: fun, side-project, python, search-engine
---

# Introduction

After scrapping my bible school app side project due to changing demands, I decided to start a proper side project that I could work on for a long time.

I have always been interested in creating my own search engine where I can make my own search results page and use it instead of google and such.

# About Search Engine

According to [MOZ](https://moz.com/beginners-guide-to-seo/how-search-engines-operate), a search engine has 3 componenets: crawling, indexing, and ranking.

So, not only do I have to make a crawler going through the web looking for stuff, I need to index the results in a way that I can retrieve later efficiently. Then, there needs to be some sort of a ranking algorithm in order for the engine to decide which results will show up on the Search Engine Results Page (SERP).

## Crawling

The first step in making a search engine is probably crawling. A crawler that can go through the web and get website data. Without this, the database that will be made for this job will be quite useless. My plan is to make the search engine in Python mostly, so I will probably get to use Python's libraries such as selenium, requests, scrapy. Because I still am researching about the search engine and I even bought a book on Web Crawling and Scraping by Kato Kota(?) from wikibooks.

## Indexing

I still need to figure out how I will store the data. I will probably go around the web looking for search engine projects and how they have stored data. If possible, I would like to setup elasticsearch as well. Or some type of recommendation system such as the one duckduckgo or google has.

## Ranking

This will probably be the hardest part for me since I haven't used my algorithm skills for a while and am also a little rusty on my advanced data structures since I didn't get to use them for some time after starting work. I would like to develop a ranking system with the help of deep learning of machine learning, since it would be hard for myself to simply come up with a pattern that is common among 'good' websites.

# Research

I am currently performing research on how to actually conduct this big project. I bought some books that will help like 'deep learning for search engines', 'web crawling and scraping with python', 'elasticsearch'. Whether this search engine's search functionality will be made with elasticsearch's engine, or a new engine with some deep learning is a question I will need to answer in the future. For now, scrapy is the topic I am working on to see how to continue crawling throughout the web.

Since I need more than just a simple crawler that goes through certain domains, I am wondering what methods I can use. Also, I'm trying to look into apache lucene since Elasticsearch is also related to this apache project.

The side project search engine will be named 'ankylos' after the dinosaur Ankylosaurus.

# Conclusion

Well, that's it for my side project overview. I started a repo on github and am continuing to research about this topic. In the long run, I would like to be able to host my own search engine somewhere and perhaps make it open source...? I still haven't figured out the details.
