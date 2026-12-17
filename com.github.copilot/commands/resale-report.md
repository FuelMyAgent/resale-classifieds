---
description: "Build a resale market report for an item (listings across sources, price ranges by kind, sold prices or auction results) and save it as Markdown and CSV"
argument-hint: "<item> [in <place>[, <place> ...]] [budget in USD]"
---

Build a resale market report for: $ARGUMENTS

Plan the parts with this plugin's skills: current listings per place or source with the `classifieds-search`, `used-device-prices`, `fashion-resale` or `rare-book-search` skill, price ranges from the same rows with the `resale-price-check` method, Grailed sold prices for fashion, and LiveAuctioneers price results with the `collectibles-auctions` skill for collectibles. Show the run plan as a table (part, Actor, rows, runs, estimated cost) with the total, say that the Actors are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes; never exceed the budget the user gives. After the runs finish, write `resale-report-<subject>-<YYYY-MM-DD>.md` (summary, price ranges per source and kind with sample sizes, sold prices or auction results, notable listings, what was not covered, fetched times, Apify cost) and `resale-<subject>-<YYYY-MM-DD>.csv` in the working folder, or as downloadable files in chat. Finish with the key figures and the file paths. For an unattended or scheduled report, hand the approved plan and budget to the `resale-report-writer` agent.
