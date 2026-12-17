---
description: "Find designer and streetwear resale listings and sold prices on Grailed and Vestiaire Collective, with size, condition and fetched times"
argument-hint: "<designer> <item> [size] [menswear | womenswear] [sold | listings | both]"
---

Search fashion resale using the `fashion-resale` skill from this plugin for: $ARGUMENTS

Work out the designer and item, department, size, condition and whether the user wants current listings, sold prices or both. Use Grailed for active and sold listings (two runs for both) and Vestiaire Collective for luxury items, and say that sold prices come from Grailed only. Always send `query` and the cap, and `includeDescription: false` to Vestiaire Collective. Before the first paid run in this conversation, name the Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the datasets and summary records, and present sold-price figures and listings with each price's kind, the fetched time and the Apify cost line. Never show seller names or usernames, and never vouch for authenticity. If the item is missing, ask for it.
