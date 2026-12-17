---
description: "Find upcoming LiveAuctioneers lots or past price results for art, antiques, jewelry, watches and collectibles, with estimates, bids and fetched times"
argument-hint: "<object> [upcoming | results | both]"
---

Look up auction lots using the `collectibles-auctions` skill from this plugin for: $ARGUMENTS

Work out the object and whether the user wants upcoming lots, past price results or both (two runs). Use `searchQueries` for upcoming lots and a search URL with `status=archive` for past results, as the skill's contract says, and always send the cap. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the dataset and `OUTPUT` record, and present price results, estimates and leading bids kept apart and labelled, with the fetched time and the Apify cost line. Never bid, register or contact an auction house, and never appraise. If the object is missing, ask for it.
