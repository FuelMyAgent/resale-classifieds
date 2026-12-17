---
description: "Find upcoming US estate, moving, garage and tag sales by city from EstateSales.NET, with dates, city and distance"
argument-hint: "<city>, <state> [; <city>, <state> ...] [dates] [include auctions]"
---

Find estate and garage sales using the `estate-sale-finder` skill from this plugin for: $ARGUMENTS

Work out the cities with their state codes, the dates and the sale types. Always send `locations`, `saleTypes`, the cap and `includeSourceAddress: false`, as the skill's contract says. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the dataset and `SUMMARY` record, leave out sales that have ended, keep the user's dates, and present the sales sorted by start date with city, state, distance, the sale link, the fetched time and the Apify cost line. Never show street addresses or ZIP codes. If the city is missing, ask for it.
