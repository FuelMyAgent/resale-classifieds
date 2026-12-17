---
description: "Find and compare rare, antiquarian and first-edition book listings on viaLibri, with converted asking prices and fetched times"
argument-hint: "<author> <title> [first edition | signed | year] [in <currency>]"
---

Search rare book listings using the `rare-book-search` skill from this plugin for: $ARGUMENTS

Work out the author, title, edition words and currency. Send the query with `listingTypes: ["used"]`, the currency, an explicit `sort` (`price.asc` for the cheapest) and the cap, as the skill's contract says. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the dataset and `OUTPUT` record, and present the price summary and table with a few words on edition, binding and condition per copy, the seller's own price beside the converted one, the fetched time, the note that edition claims are the booksellers' and not verified, and the Apify cost line. Never show bookseller names or copy descriptions. If the title is missing, ask for it.
