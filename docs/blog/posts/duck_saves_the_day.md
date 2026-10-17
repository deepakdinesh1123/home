---
date: 2026-10-17
authors:
  - deepak
categories:
  - tech
tags:
  - duckdb
  - django
description:
  - We were staring down a 3-day backend estimate to write slow Trino endpoints. Running DuckDB in the browser got it done in a single day while dramatically improving loading time and reactivity.
title: How DuckDB cut a 3-day dashboard build down to a single day
---

## Intro

After the release of a major feature the product and ops team wanted a dashboard to track the feature metrics and analyse what further actions were required. It was decided that we create a dashboard on one of our internal services to make it easier for them to view it and we got the designs of what the dashboard must look like and what actions it must support.

Since it was a critical feature they wanted the dashboard to be completed quickly, but as soon as the devs picked it up the problems became obvious.

<!-- more -->

## Problem

Building a dashboard seems very easy looking at Figma, but once you start you realise the problems.

### API contracts

The frontend and backend devs must first figure out the charting library that they are going to use and then negotiate API contracts. If the charting library requires data to be structured in a certain way, the backend dev has to make changes to send the response in that manner.

Most dashboards also require dropdowns and action APIs, adding to the growing list of endpoints that we need to create.

### Getting the data

Once the contracts are negotiated, the backend dev has to figure out how to fetch the data. The immediate plan was to create APIs that read data from Trino, since all our analytics data was already pushed to the data lake.

The problem? It would be painfully slow. Trino is great for running heavy analytical queries across massive datasets, but it is not built to serve interactive web dashboards. Every query comes with coordination and worker scheduling overhead, so even a basic query easily takes 5 to 10 seconds.

If someone on the product or ops team opened the dashboard and started changing date ranges or selecting different dropdown filters, every single click would fire off another query to Trino, leaving them staring at loading spinners. It would make the dashboard feel sluggish and frustrating to use.

### Integration

After the API is built, the backend dev has to deploy it on staging, and if there are any issues or schema mismatches the devs need to discuss and resolve them.


## DuckDB to the rescue

I had been exploring DuckDB to run queries directly inside the browser for one of my side projects ([dj-duckgraph](https://github.com/deepakdinesh1123/duckgraph) / [earlier post](duck_analytics.md)) to avoid the headache and cost of setting up an analytics backend. It turned out to be an excellent fit for our use case here as well.

If the frontend had all the required data in the browser, it could easily execute all the queries inside DuckDB without having to call multiple APIs or wait on slow Trino queries. The frontend devs could use any charting library they needed without worrying about the response format used by the backend.

We actually lucked out a bit because of Trino: we were already writing Parquet files to S3 to read them from Trino, so it turned out we already had the data in the exact columnar format DuckDB needs.

The initial backend estimate was around 2 days just to build, test, and wire up all the Trino endpoints. Instead, one of our devs spent a few hours creating a single API that returned the S3 paths of the Parquet files, and we wrapped up the entire implementation in just one day. 

More importantly, the dashboard's loading speed and reactivity improved significantly. Instead of waiting 5 to 10 seconds for Trino queries to finish on every single action, DuckDB-Wasm ran all aggregations directly in the browser in milliseconds. The initial dashboard load was much faster, and interacting with it felt instant—users could toggle filters, select dropdowns, and drill down into the data with zero lag or loading spinners.

That ended up saving us 2 full days of backend dev effort, delivered a snappy tool for the ops team, and allowed us to quickly move on to other burning issues.

## The Takeaway

Side projects and technical rabbit holes often feel completely detached from day-to-day work, but having already explored DuckDB-Wasm meant that when this requirement came up, we didn't default to the usual slow, expensive cycle. Spending a weekend tinkering with a new tool ended up saving the team days of dev time when it mattered most.
