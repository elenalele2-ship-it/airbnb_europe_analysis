---
layout: post
title: "Cleaning, part 2: relevance first, then completeness"
date: 2026-12-14
categories: [airbnb, cleaning]
lang: en
---

## Goal

After the first post, the comments on Reddit changed my mind: you don't drop a column just because it has a lot of NULLs. Today I started again from the original 89 columns with a new rule: **relevance first, then completeness**. A column stays if it answers a stakeholder question, links the tables together, or helps clean other columns.

## What I did

For the Python code, which I still don't master, Codex's help was essential, and Claude gave me a hand too. The decisions on what to keep and what to drop are mine.

**Cut 1: from 89 to 76 columns.** I removed the scraping metadata, URLs and images, and Host Name for privacy. ID stays, because it's the key.

**Cut 2: column by column.** This time I understood that percentages alone are useless: even a small amount of data, if you dig into it properly, can reveal interesting niches. And maybe it's exactly these niches that drive other things? Who knows.

Dropped:
- **Geolocation**: a duplicate, Latitude and Longitude are enough.
- **Square Feet**: not so much because of the NULLs, but because the values that are there aren't reliable. At least 25% are 0, ok. But if you do the maths properly, you see a mix of square feet, square metres and maybe other units: values typed by hand, maybe wrong. The maximum, for example, is about 12,000 m².
- **Host About**: free text with the host's personal data.
- **Jurisdiction Names**: filled in only for Paris and Amsterdam, repeats the city and contains errors ("Arkansas State" on a London listing).

**The discovery: some columns only exist in certain countries.**

| Column | Where it's filled in |
|---|---|
| Experiences Offered | UK and Ireland |
| Has Availability | Italy and UK |
| Host Acceptance Rate | Italy and UK |
| License | Spain |
| Neighbourhood Group Cleansed | Berlin, Barcelona, Madrid, Venice |

I kept them as "local" columns. Outside those countries a NULL doesn't mean "no", it means "not collected". That's why I narrowed the licence question to Spain only.

**Long texts.** Summary, Description, House Rules and the other text fields stay: they go into a separate table, `listing_text`, linked by ID.

**Cities.** City is typed by hand, with about 2,926 different values. For cities I'll use Market, which is much cleaner: the messy part is a tail of 257 rows out of 282,444.

## A mistake I made

I calculated the correlation between Host Acceptance Rate and Host Response Rate and got **1.0**: too good to be true. Host Acceptance Rate was text with a "%" sign, so `corr()` silently ignored it and compared Host Response Rate with itself.

**Lesson:** before a correlation, check the data type.

## Result

From 89 to 72 columns, but this time every choice has a reason, not just a percentage.

I also have the data model for SQL, in 6 tables:
- `hosts`: one row per host;
- `listings`: linked to `hosts` by Host ID;
- `prices`, `locations`, `reviews`, `listing_text`: linked to `listings` by ID.

**Next step:** I start with `hosts`. First I create it, then I clean it. I'm splitting the dataset into tables and cleaning them one at a time to work with lighter files: my computer has 8 GB of memory and on Colab I often have trouble loading the full file. A sample of the data will come with the SQL tables.
