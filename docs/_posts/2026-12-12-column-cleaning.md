---
layout: post
title: "Cleaning, part 1: which columns to keep"
date: 2026-12-12
categories: [airbnb, cleaning]
lang: en
---

> **My mentor is an AI (but the code is mine).**
> I work alongside Claude: my idea is that it can be a strong ally for my goal, learning as much as possible by doing. The rules are clear: no ready-made code. I write the Python, run the notebook and share the outputs. I throw out ideas, Claude scales them back and points out things I hadn't seen. In short, it's a senior colleague I can pester endlessly: it never complains, and I'm pretty sure it won't kill me.
> One more thing: I'm a doubting Thomas. If I don't see it, I don't believe it, so I check everything it suggests.

## Goal

I chose to analyse Airbnb data to broaden my portfolio with a new topic.

Source: [Airbnb Global Listings](https://www.kaggle.com/datasets/joebeachcapital/airbnb) on Kaggle, with data collected by [Inside Airbnb](http://insideairbnb.com/). License: the original Inside Airbnb data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The dataset has 282,000 rows and 89 columns: too heavy to handle comfortably on my MacBook. So I split it and work only on the European data.

The first question was: where do I start? The goal of this phase is to decide which columns to keep.

## What I did

I loaded the dataset, checked that the data types matched what each column describes, and counted the null values. Five issues came up:

- columns with different names that contain the same data;
- personal data;
- fields with very long text;
- URLs and images;
- almost empty columns.

**URLs and images: dropped.** They don't help answer the business questions. Claude prepared the list of the 8 columns for me to paste into the code. Before dropping them I checked: the listing link is always `airbnb.com/rooms/` + ID, so nothing is lost.

**Personal data: dropped** for privacy.

**Almost empty columns: let the numbers decide.** I calculated in Python the percentage of non-null values for each column and set two rules:

- **Below 5%, the column goes.** Has Availability, License, Square Feet and Host Acceptance Rate are almost empty: any average calculated on them would be unreliable. I was sorry to lose Square Feet, since floor area would have been interesting, but with 3% of the data you can't go far.
- **Between 5% and 30%, keep it only if it answers a question.** Weekly and Monthly Price only exist when the host offers a discount: Price, 98% complete, is enough for the analysis. Jurisdiction Names is administrative data that answers no question. Neighbourhood Group Cleansed is filled in only for some cities, so it doesn't allow comparisons; Neighbourhood Cleansed, 100% complete, does the same job.

## A mistake I made

The idea behind the percentage table was good, but as a beginner I didn't know how to build it in Python. I tried with ChatGPT, the code was wrong, and in the end I had Gemini fix it.

**What I learned: Python takes practice.** I'm comfortable in SQL, but in Python even a simple table takes more steps. I still need a hand with this part, and that's fine: it's exactly what I want to learn with this project.

## Result

From 89 to 72 columns.

**A surprise along the way.** To see where Neighbourhood Group was filled in, I grouped the data by City. Result: almost 3,000 different "cities", including postcodes, small villages and even names in Korean (파리 is Paris!). Hosts type City by hand. Lesson: never trust a free-text field without checking it. I'll fix it in the location phase.
