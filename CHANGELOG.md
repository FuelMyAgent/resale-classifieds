# Changelog

## 1.0.3 (2026-12-31)

- Works with one shared Apify connector. In the Claude app (chat and Cowork) you add the FuelMyAgent connector once, `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`, and sign in to Apify; on a Team or Enterprise plan an owner adds it once for the organization and each member presses Connect. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. The README's set-up step says how. In Claude Code and the other apps nothing changes: the plugin brings its Apify server as before.
- Every skill has a new section, "How to start an Actor": it starts each Actor with the Actor's own tool where the plugin's server is connected, and otherwise with `call-actor` on any connected Apify connector. The texts no longer depend on one named server or on the plugin's Connectors tab.
- The skills tell your AI to use only this plugin's Actors: never to search the Apify Store for another Actor and never to run another publisher's Actor, even when a connector's own instructions say to search the Store first. When no connected tool can start an Actor, they give you the FuelMyAgent connector link.
- A run started with `call-actor` gets a spending limit (`maxTotalChargeUsd`): its estimate plus the price of two more results. With an Actor's own tool, the input fields that cap the work are always sent.
- When Apify refuses a spending limit below an Actor's lowest allowed one, the skill starts the run once more at that limit. A run that returned everything asked for is complete, even when it says it stopped at the maximum charge limit. The reason why a run's own usage figures are never quoted as its cost now holds for every account.
- Each run is started once. A skill reads a run that has started with `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, and never starts the Actor again to read, wait for or check it. Several inputs still mean several runs, and a failed run may be tried once more.
- Skill descriptions also match "use Apify" and "with Apify". 6 descriptions were shortened to make room; their trigger phrases, names and prices are unchanged.

## 1.0.2 (2026-12-29)

Corrections from the first live test: all 14 Actors were run once with the plugin's inputs, and all returned a row.

- Saved watches for rare books work now. viaLibri gives every listing a new `listingId` on each search, so a re-run showed every book as new. Watches use `marketplaceListingId`, which stays the same. A watch saved earlier is converted on its next run.
- Rare-book searches check the author, title and year of each row, because viaLibri matches words anywhere in a listing. For first editions, the skill adds the publication year and reads 40 rows, since the cheapest-first order starts with modern reprints.
- Swappa: iPhones can be looked up by model name. The iPhone 14 Pro page is confirmed; other iPhone addresses are tried with a cap of 5 and checked. Other phones still need a pasted page.
- Places: Wallapop and the estate-sale finder return rows far from the city asked for. The skills now filter them (Wallapop by city or region, estate sales by distance) and say how many were left out.
- Bonanza and Gumtree can put promoted listings first, so the first row is no longer taken as the cheapest.
- Kijiji's posting date is shown when the Actor returns it. Ricardo and Kijiji condition codes, Vestiaire Collective's loose matching, and LiveAuctioneers lots with no bid are described.
- LiveAuctioneers past results are confirmed.
- Actors, prices and the server address are unchanged.

## 1.0.1 (2026-12-23)

- Every FuelMyAgent plugin now installs from one marketplace, `FuelMyAgent/fuelmyagent`. In Claude Code it takes one command: `claude plugin install resale-classifieds --marketplace FuelMyAgent/fuelmyagent`. The README has the new steps for the Claude app (a link opens it with the marketplace filled in), Codex, GitHub Copilot CLI, Factory Droid and Augment too. A plugin installed as `resale-classifieds@fuelmyagent-resale` keeps working and updating. To switch, first run `claude plugin marketplace remove fuelmyagent-resale`, which removes that copy, and then the new command. The server may ask you to sign in to Apify again.
- Corrected install commands in the README: Grok Build needs `--trust` and installs nothing without it, Qwen Code no longer asks you to pick the plugin from a list, and Factory Droid gets the marketplace name it knows. Hermes Agent now installs and enables the plugin with one command.
- The skills, commands and prices are unchanged.

## 1.0.0 (2026-12-17)

- First release under FuelMyAgent, wrapping 14 Apify Actors through Apify's hosted MCP server (`resale-listings`).
- Local classifieds: Craigslist (26 US metros) and OfferUp (US), Kijiji (Canada), Gumtree (UK and Australia), Trade Me (New Zealand), Wallapop (Spain), Ricardo (Switzerland) and Chợ Tốt (Vietnam), plus the Bonanza online marketplace.
- Used phone prices on Swappa by storage, carrier and condition grade, from the documented iPhone 15 page or a Swappa product page the user pastes.
- Designer and streetwear resale on Grailed (active listings and sold prices) and Vestiaire Collective (luxury listings).
- LiveAuctioneers upcoming lots with estimates and leading bids, and past price results from `status=archive` searches.
- Rare, antiquarian and first-edition book listings from viaLibri, with prices converted into the user's currency and the seller's own price beside them.
- Upcoming US estate, moving, garage and tag sales by city from EstateSales.NET, showing city and state only (no street addresses or ZIP codes).
- Resale price checks with this plugin's own comparable rules, a median from 5 comparables, a middle half from 10, kinds of price kept apart, and where the user's price falls.
- Saved resale watches that report new listings, price changes, reserved items, auction updates and new sales between runs.
- Nine skills (classifieds-search, resale-price-check, used-device-prices, fashion-resale, collectibles-auctions, rare-book-search, estate-sale-finder, resale-watch, resale-cost-estimate), nine commands (find-secondhand, resale-price, used-phones, designer-resale, auction-lots, rare-books, estate-sales, watch-resale, resale-report) and the resale-report-writer agent.
- Finds and compares only: never buys, bids, makes offers, reserves, signs in, messages sellers or enters personal or payment details. Every price shows its kind and when it was fetched, and that it is a listing snapshot, not an offer or a valuation. Seller names, usernames, profile links, phone numbers, descriptions, street addresses and coordinates are kept out of answers, CSV files, watch files and reports, and detail modes that add seller data stay off.
- Every skill names the Actor as the plugin author's paid Actor, shows the estimate and waits for a yes before the first paid run in a conversation.
- Actor inputs, outputs and prices were read from the live Apify listings on 2026-12-17; no Actor was run through the plugin before release. Chợ Tốt URL forms were confirmed on the site with read-only requests; Kijiji, LiveAuctioneers, Swappa and Ricardo blocked the check, so their forms come from the Actors' READMEs. Mourjan and comparis.ch were reviewed and left out.
