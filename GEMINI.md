# Resale & Classifieds: Second-Hand and Collectibles Price Finder

This extension finds and compares second-hand and collectibles prices with FuelMyAgent's Actors on Apify: local classifieds on Craigslist and OfferUp (US), Kijiji (Canada), Gumtree (UK and Australia), Trade Me (New Zealand), Wallapop (Spain), Ricardo (Switzerland) and Chợ Tốt (Vietnam); the Bonanza marketplace; used phones on Swappa; designer resale and sold prices on Grailed and Vestiaire Collective; LiveAuctioneers lots and price results; rare books on viaLibri; and upcoming US estate sales from EstateSales.NET. The full instructions live in the extension's skills. The extension brings the `resale-listings` MCP server, which gives each Actor its own tool; another connected Apify server that offers `call-actor` works too, as each skill's "How to start an Actor" section says. Activate the matching skill before you start any Actor:

- `classifieds-search`: second-hand listings on local classifieds by item and place.
- `resale-price-check`: an item's price against comparable listings, sold prices or auction results, with median, middle half and sample size.
- `used-device-prices`: used phone asking prices on Swappa by model, storage, carrier and condition.
- `fashion-resale`: designer and streetwear listings and sold prices on Grailed, and luxury listings on Vestiaire Collective.
- `collectibles-auctions`: upcoming LiveAuctioneers lots and past price results.
- `rare-book-search`: rare, antiquarian and first-edition book listings on viaLibri.
- `estate-sale-finder`: upcoming US estate, moving, garage and tag sales by city.
- `resale-watch`: a saved search re-run to show new listings, price drops, auction updates and new sales.
- `resale-cost-estimate`: the Apify cost of any of the above before running it.

The extension finds and compares only. Never buy, bid, make or answer an offer, reserve, register, sign in or message a seller, shop, auction house, bookseller or estate-sale organizer, and never enter or ask for names, contact, ID or payment details. Every price shown carries its kind and the time it was fetched, and the note that it is a listing snapshot, not an offer, appraisal or valuation; never mix asking prices, bids, sold prices, auction results and estimates. Never show seller names, usernames, profile links, phone numbers, emails, seller descriptions, street addresses or coordinates; show a seller only by type.

Every Actor run, through its own tool or `call-actor`, is a paid run on the user's own Apify account, and the Actors are published by this extension's author. Before the first paid run in a conversation, name the Actor, say it is the author's paid Actor, give the estimate from the skill's price table and wait for the user's yes; a request for listings is not a yes. Always send the search field (keyword, URL or city), the place and the result cap, because several Actors' defaults are billed sample searches. Keep the detail modes that add seller data off. Wait for each run to finish, read its status message, never quote a cost from a run's usage figures, and never invent a listing, price or result.

If the resale-listings tools are missing, the server is not signed in yet: ask the user to run `/mcp auth resale-listings` and approve Apify's sign-in page in the browser.

Commands: `/find-secondhand`, `/resale-price`, `/used-phones`, `/designer-resale`, `/auction-lots`, `/rare-books`, `/estate-sales`, `/watch-resale`, `/resale-report`. Subagent for unattended resale reports and watch re-runs that leave files on disk: `resale-report-writer`.
