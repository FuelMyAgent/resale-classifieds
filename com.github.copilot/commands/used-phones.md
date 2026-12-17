---
description: "Compare used phone asking prices on Swappa by model, storage, carrier and condition grade, with fetched times"
argument-hint: "<swappa.com product page> | iPhone 15 [unlocked] [storage] [condition]"
---

Look up used phone prices using the `used-device-prices` skill from this plugin for: $ARGUMENTS

Work out the model, storage, carrier and condition. Use the documented unlocked iPhone 15 page, or for any other model ask the user to paste the model's swappa.com product page (never build one), and send `includeDetails: false`. Before the first paid run in this conversation, name the Actor, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait, read the dataset, group by condition grade and storage, and present the asking-price summary and table with the fetched time, the note that these are asking prices and not sold prices, offers or valuations, and the Apify cost line. Never show seller names. If the model is missing, ask for it.
