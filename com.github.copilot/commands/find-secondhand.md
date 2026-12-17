---
description: "Search and compare second-hand listings on local classifieds by keyword and place, with asking price, condition and when each price was fetched"
argument-hint: "<item> [under <price>] in <city | region | country>"
---

Search second-hand listings using the `classifieds-search` skill from this plugin for: $ARGUMENTS

Work out the item, the place and any price, condition or sort wishes. Choose the sites with the skill's routing file (Craigslist and OfferUp in the US, Kijiji in Canada, Gumtree in the UK and Australia, Trade Me in New Zealand, Wallapop in Spain, Ricardo in Switzerland, Chợ Tốt in Vietnam, Bonanza online) and say what is not covered. Send the search field, the place and the cap in every input, since several Actors bill a sample search without them. Before the first paid run in this conversation, name the Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for every run to finish, read the datasets and status messages, apply the user's limits to every source, and present the summary and listings table with each price's kind, the fetched time, the note that prices are listing snapshots and not offers or valuations, and the Apify cost line. Never buy, make offers or contact a seller, and never show seller names, phone numbers or descriptions. If the item or place is missing, ask for it.
