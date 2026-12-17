# Changelog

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
