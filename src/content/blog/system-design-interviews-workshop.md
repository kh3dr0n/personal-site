---
title: "System design interviews: a workshop"
description: The slides from a workshop I ran on system design interviews, with the building blocks, a YouTube case study and two exercises to do in groups.
date: 2026-12-14
tags: [system-design, interviews]
draft: false
---

A while ago I ran a workshop on system design interviews. The deck sat in my Google Drive since then, so I'm sharing it here in case it helps someone preparing for one.

<iframe src="https://docs.google.com/presentation/d/1Wyod87fuQWQDHVcsvuy1k290rvELMNS2dBMgOAUU1KQ/embed?start=false&loop=false" title="System design interviews workshop slides" loading="lazy" allowfullscreen></iframe>

If the embed doesn't load, [open the slides in Google Slides](https://docs.google.com/presentation/d/1Wyod87fuQWQDHVcsvuy1k290rvELMNS2dBMgOAUU1KQ/edit?usp=sharing).

## What's in it

The workshop had one rule: raise your hand if you don't understand something. It ran in five parts.

1. **Introduction.** What people already knew about system design, and how a simple app grows from one server into a web tier and a data tier.
2. **Building blocks.** The parts most designs are made of: load balancers, caches (and their TTL, consistency and expiration policies), message queues, database replication, sharding and how it differs from partitioning, rate limiting, blob stores, distributed search, key-value stores, consistent hashing and chain replication (CRAQ).
3. **Case study: YouTube.** Requirements, the building blocks it needs, a high-level design, the API, and then the parts that make the real thing harder, like adaptive streaming, where popular videos are served from, and recommendations.
4. **Interactive workshop 1: an analytics tool.**
5. **Interactive workshop 2: a video upload service.**

Most of the diagrams in the building blocks and YouTube parts come from the books and courses listed at the end. The two workshops are mine, and they were the most fun part, because the room had to design something together.

## The interview, in short

Before drawing anything, ask questions. What features are we building? How many users are there, and how fast is that expected to grow over the next few months and the next year? What does the company already run that we could reuse? The answers decide which building blocks you need, and the interviewer wants to see you ask.

## Workshop 1: an analytics tool

> We're a small e-commerce company that sells Pokémon cards (or anything). Sometimes we get spikes of orders, and we want to track them and see some analytics about our users. The only requirement: it has to be a standalone solution.

The starting point is two boxes: something that ingests analytics events sent by the website, and something that displays the data to the people who look at it. Then the scenario changes three times:

1. **Very limited budget and resources.** What's the simplest thing that works?
2. **Pokémon cards turn out to sell really well.** The tracking system is now slow, and everything takes long. How do you improve it?
3. **We start selling a lot more and handle millions of users.** Adjust the system to handle that scale of data and queries.

The answer we ended up with at the last step puts Kafka in front of ingestion and stores the events in a columnar database (ClickHouse, sharded and replicated), which reads only the columns a query needs. If you want to see how a columnar database works inside, I wrote a tutorial where you [build a small one in Go](/tutorials/build-a-columnar-database/).

## Workshop 2: a video upload service

> We're a company with an AI video service that makes videos look nicer with some MAGIC AI 🪄.

Two things to design:

- a **fast** API key validation service, which every request goes through;
- a **scalable** video processing pipeline, from upload to the processed video.

For the keys, the design we drew keeps them in a cache in front of the user database, with a small service that refills the cache from a queue when keys change, so a request almost never waits on the database. For the videos, the upload service stores the file in blob storage and puts a message on a queue; workers pick it up, run the magic, save the result back to blob storage and the metadata to a database, and queue an email to the customer when it's done.

## Resources

- *System Design Interview: An Insider's Guide*, volumes 1 and 2, by Alex Xu
- [ByteByteGo](https://bytebytego.com)
- [Educative: Scalability and System Design path](https://www.educative.io/path/scalability-system-design)
- [How Figma scaled to multiple databases](https://www.figma.com/blog/how-figma-scaled-to-multiple-databases/)
- [How Figma's databases team lived to tell the scale](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)
- [Sharding Postgres at Notion](https://www.notion.com/blog/sharding-postgres-at-notion)
- [The great re-shard (Notion)](https://www.notion.com/blog/the-great-re-shard)
- [Crack the system design interview (Tian Pan)](https://tianpan.co/notes/2016-02-13-crack-the-system-design-interview)
- [System design animations, including consistent hashing](https://mikoashu.github.io/system-design-animations/)
- [3FS performance journal, on CRAQ](https://maknee.github.io/blog/2025/3FS-Performance-Journal-1/)
