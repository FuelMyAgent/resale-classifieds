# Resale & Classifieds: Second-Hand and Collectibles Price Finder

Find and compare second-hand and collectibles prices from your AI agent. Ask for an item and a place and get current listings from the right local classifieds side by side, with the asking price, condition, place, a link to the listing and the time each price was fetched. Compare used phone prices on Swappa by condition grade, check what designer pieces sell for on Grailed and list for on Vestiaire Collective, look up upcoming LiveAuctioneers lots and past auction price results, find rare and first-edition books from many booksellers on viaLibri, list upcoming US estate and garage sales, check whether a price is in line with comparable listings (median, middle half and sample size), and save a search to see new listings and price drops next time. The plugin covers **local classifieds** on Craigslist and OfferUp (US), Kijiji (Canada), Gumtree (UK and Australia), Trade Me (New Zealand), Wallapop (Spain), Ricardo (Switzerland) and Chợ Tốt (Vietnam), the **Bonanza** marketplace, **Swappa**, **Grailed**, **Vestiaire Collective**, **LiveAuctioneers**, **viaLibri** and **EstateSales.NET**.

It works in Claude (chat, Cowork and Claude Code) and installs as a native plugin in OpenAI Codex, Gemini CLI, GitHub Copilot, Grok, Cursor, Hermes Agent and OpenCode, with the skills usable in many more agents (see [Other AI agents](#other-ai-agents-codex-gemini-cli-copilot-and-more)). There are no developer accounts to set up. Searches run as pay-per-result Apify Actors on your own Apify account, and you only pay for results that come back plus a start fee per run.

The Actors are published on Apify Store by the plugin's author (FuelMyAgent; the Store lists the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid when they run. Before the first paid run in a conversation, the agent names the Actor, shows the estimated cost and waits for your yes. You can also search every site by hand on its own pages, without Apify.

## Find and compare only: no buying, bidding or messaging

This plugin **finds and compares**. It never buys, bids, makes or answers an offer, reserves an item, adds to a cart or watchlist, registers for an auction, signs in to any site, or messages a seller, shop, auction house, bookseller or estate-sale organizer. It never enters or asks for names, addresses, phone numbers, email addresses, ID numbers, or card or bank details. When you want to buy, bid or ask a question, the agent gives you the listing link and you act on the site yourself.

Every price it shows carries **its kind** and **when it was fetched**, and a plain statement that it is a **listing snapshot, not an offer, an appraisal or a valuation**. Kinds of price are never mixed: asking prices, current bids, buy-now prices, Grailed sold prices, LiveAuctioneers price results and auction estimates are labelled and summarized separately. Items sell and prices change, so confirm on the listing.

**Seller names and phone numbers are never shown.** Most of these sites are used by private people. The agent shows a seller only by type (private, trade, dealer, business) when the site says so, never copies a seller's description, and shows a city or region, never a street address or coordinates.

## What you can ask

- "Used standing desk under 200 dollars in Seattle." / "Cheapest PS5 on Gumtree in Manchester."
- "Secondhand road bike in Barcelona." / "Nespresso Vertuo on Ricardo." / "iPhone 13 listings in Ho Chi Minh City."
- "Used furniture on Kijiji in Toronto" (paste a Kijiji search link for any other search).
- "Used unlocked iPhone 15 prices on Swappa by condition" (any iPhone by name; paste the Swappa page for other phones).
- "What do Margiela Tabi boots sell for on Grailed?" / "Chanel Classic Flap prices on Vestiaire Collective."
- "What have Rolex Submariner 16610s sold for at auction?" / "Upcoming Tiffany lamp auctions."
- "Cheapest listed first edition of The Great Gatsby." / "Signed Hemingway books for sale, in pounds."
- "Estate sales in Columbus, Ohio this weekend."
- "Is 300 dollars a fair price for a used Herman Miller Aeron in Seattle?" / "What should I ask for my iPhone 13?"
- "Watch for Aeron chairs under 500 in Seattle and tell me what changed next week."
- "Build a resale report on the Nintendo Switch OLED in the US."
- "What would a price check cost?"

The agent picks the sites that cover the place and item, runs them, waits for the results and shows one comparison, with the Apify cost worked out from the published prices. It says which sites were searched and which places are not covered, so the cheapest item it shows is the cheapest in the rows returned, not a claim about the whole market.

## Sources covered

Every source below is an Apify Actor published by FuelMyAgent under the `muhammadafzal` account. Prices are in [Pricing](#pricing).

**Local classifieds and marketplaces** (`classifieds-search`, `resale-price-check`)

| Place | Site | Actor | What it adds |
|---|---|---|---|
| United States, 26 metro areas | Craigslist | `craigslist-scraper` | asking price, neighborhood, posting date, by metro, category and keyword |
| United States (area set by OfferUp) | OfferUp | `offerup-us-marketplace-scraper` | asking price and location by keyword |
| Canada | Kijiji | `kijiji-ca-scraper` | asking price in CAD, private or professional seller, from a Kijiji search link |
| United Kingdom, Australia | Gumtree | `gumtree-scraper-au-uk-nz-za` | asking price with currency, seller type, condition attributes, price filters |
| New Zealand | Trade Me | `gumtree-scraper-au-uk-nz-za` | price as shown on Trade Me, location |
| Spain | Wallapop | `wallapop-listings-scraper` | asking price in EUR, city, shipping, reserved, refurbished and warranty flags, newest or cheapest first |
| Switzerland | Ricardo | `ricardo-ch-scraper` | fixed-price and auction listings in CHF, condition, auction end |
| Vietnam | Chợ Tốt | `chotot-com-scraper` | asking price in VND, district and city, business seller flag |
| Online | Bonanza | `bonanza-marketplace-scraper` | listings with shipping cost |

**Phones, fashion, auctions, books and estate sales**

| Need | Site | Actor | Skill |
|---|---|---|---|
| Used phones by storage, carrier and condition grade, from a Swappa product page (US) | Swappa | `swappa-listings-scraper` | `used-device-prices` |
| Designer and streetwear listings and **sold prices** | Grailed | `grailed-fashion-scraper` | `fashion-resale` |
| Luxury bags, watches, jewelry and fashion | Vestiaire Collective | `vestiaire-collective-scraper` | `fashion-resale` |
| Art, antiques, jewelry, watches and collectibles: upcoming lots and **past price results** | LiveAuctioneers | `liveauctioneers-scraper` | `collectibles-auctions` |
| Rare, antiquarian, first-edition and signed books from many booksellers | viaLibri | `vialibri-books-scraper` | `rare-book-search` |
| Upcoming US estate, moving, garage and tag sales by city | EstateSales.NET | `estate-sale-garage-sale-finder` | `estate-sale-finder` |

Sold prices exist only on Grailed and LiveAuctioneers; every other source gives current listing prices (asking prices, except Ricardo auction rows, Trade Me rows and viaLibri auction rows, whose price kind is not documented), and the agent says so.

Not covered: local classifieds in other countries (for example Germany, France, Italy, Ireland, India, Latin America, Japan or South Africa) and US cities outside Craigslist's 26 metros except through OfferUp's unchosen area; eBay, Facebook Marketplace, Vinted, Depop, Poshmark and Mercari; sold prices outside Grailed and LiveAuctioneers; price history; the items and prices inside estate sales; authentication, appraisal, IMEI or blacklist checks and edition verification. The agent says so instead of guessing. Mourjan (UAE jobs, property and cars, with seller phone numbers collected by default) and comparis.ch (Swiss cars and property, with seller names, phones and emails by default) were reviewed and left out.

## How to set it up

1. Install the plugin. In Claude Code (2.1.292 or newer), one command adds the FuelMyAgent marketplace and installs it:

   ```bash
   claude plugin install resale-classifieds --marketplace FuelMyAgent/fuelmyagent
   ```

   On an older version, run `claude plugin marketplace add FuelMyAgent/fuelmyagent`, then `claude plugin install resale-classifieds@fuelmyagent`. Claude Code downloads plugins with Git, so Git must be installed.

   If you installed the plugin earlier from this repository, remove that copy first so it does not load twice; the [changelog](CHANGELOG.md) has the command.

   In the Claude app (chat and Cowork), [open the plugin in Claude](https://claude.ai/customize/plugins/new?marketplace=FuelMyAgent%2Ffuelmyagent&plugin=resale-classifieds). The **Add marketplace** window comes up with the address filled in: press **Sync**, then **Add** on the plugin. To do it by hand, open **Customize > Plugins**, choose **Add > Add marketplace > Add from a repository** and enter `FuelMyAgent/fuelmyagent`, then choose the plugin and press **Add**.
2. Connect Apify. In Claude Code the plugin brings its own **resale-listings** server; connect it with `/mcp` as described below this list. In the Claude app (chat and Cowork), add the FuelMyAgent connector once: open **Customize > Connectors**, choose **Add custom connector**, name it `FuelMyAgent` and paste `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`. On a Team or Enterprise plan, an owner adds it once for the organization in **Organization settings > Connectors**, and each member then presses **Connect**. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. Both are Apify's official MCP server (`mcp.apify.com`): the plugin's server is limited to its 14 Actors. The FuelMyAgent connector has no such limit: it can start any Actor on Apify, and the plugin's skills tell your AI to use only FuelMyAgent's. A browser window opens for you to sign in or create a free Apify account. Free accounts include monthly usage credit, so you can try it without adding a card. Claude may note that the server is not a separately registered directory connector; that is expected, because it is Apify's hosted server rather than one FuelMyAgent runs. If the plugin's page in Claude shows an Apify connector under **Connectors**, its **Connect** button may lead to Apify's general connector, which cannot start these Actors: add the FuelMyAgent connector as described above.

   In the browser, click your account on the page **Sign in with Apify**, then **Allow access** on the next page. Both pages ask for full access to your Apify account. This access goes to your AI app, not to FuelMyAgent, and you can remove it at any time in Apify, under **Settings > API & Integrations**. With Claude Code, the second page has an orange notice that Apify has not verified the application. It is about Claude Code, not about this plugin.
3. Ask for second-hand listings, a price check, used phone prices, fashion resale, auction lots, rare books, estate sales or a resale report.

In Claude Code, connect the server with `/mcp`: choose **resale-listings**, then **Authenticate**. Before the sign-in, `/mcp` can show "couldn't load tools" beside it; that is normal. `/resale-classifieds:find-secondhand standing desk in Seattle` runs a search directly.

## Other AI agents: Codex, Gemini CLI, Copilot and more

The skills and the **resale-listings** server are the same in every app; only the manifest each app reads differs. Every app signs you in to Apify in the browser, and searches are billed to your own Apify account exactly as in Claude.

| App | Install | What loads |
|---|---|---|
| Claude (chat, Cowork, Claude Code) | [How to set it up](#how-to-set-it-up) | skills, commands, resale-report-writer agent, resale-listings server |
| OpenAI Codex (CLI and app) | [OpenAI Codex](#openai-codex) | skills, resale-listings server |
| Gemini CLI (and Qwen Code) | [Gemini CLI](#gemini-cli) | skills, commands, resale-report-writer subagent, resale-listings server |
| GitHub Copilot CLI and VS Code | [GitHub Copilot](#github-copilot-cli-and-vs-code) | skills, commands, resale-report-writer agent, resale-listings server |
| Grok Build | [Grok Build](#grok-build) | skills, commands, resale-report-writer agent, resale-listings server |
| Cursor and Grok Bot | [Grok Bot and Cursor](#grok-bot-and-cursor) | skills, commands, resale-report-writer agent, resale-listings server |
| Hermes Agent | [Hermes Agent](#hermes-agent) | skills, resale-listings server |
| OpenCode | [OpenCode](#opencode) | skills, commands, resale-report-writer subagent, resale-listings server |
| Antigravity, Kiro, Devin, Factory Droid, Augment, Junie, Mistral Vibe | [More agents](#more-agents) | skills and resale-listings server, plus commands and agent where the app supports them |
| Any other agent with skills support | [More agents](#more-agents) | skills, plus the server URL added by hand |

Version 1.0.1 passes the plugin validators of Claude Code 2.1.354 and Hermes Agent 1.0.3. On 2026-12-23 the install commands for Claude Code, Codex, GitHub Copilot CLI, Grok Build and Qwen Code were run, and the plugin installed in each. The commands for the other apps follow each app's published plugin format and were not run for this release.

### OpenAI Codex

Needs Codex CLI 0.142 or newer (`codex update`). The Codex app uses the same settings, so the plugin appears there too.

```bash
codex plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
codex plugin add resale-classifieds@fuelmyagent
```

```bash
codex mcp login resale-listings
```

The last command opens Apify's sign-in page in your browser. You can also call a skill by name, for example `$classifieds-search`. Codex loads the skills and the resale-listings server, but not the commands or the resale-report-writer agent, so ask for a resale report in plain words there.

### Gemini CLI

```bash
gemini extensions install https://github.com/FuelMyAgent/resale-classifieds
```

When Gemini CLI first connects to the resale-listings server it opens Apify's sign-in page in your browser; if it does not, run `/mcp auth resale-listings` inside Gemini CLI. The extension adds the skills, the `/find-secondhand`, `/resale-price`, `/used-phones`, `/designer-resale`, `/auction-lots`, `/rare-books`, `/estate-sales`, `/watch-resale` and `/resale-report` commands and the resale-report-writer subagent. Update it later with `gemini extensions update resale-classifieds`.

Qwen Code installs the same extension: `qwen extensions install FuelMyAgent/resale-classifieds:resale-classifieds`.

### GitHub Copilot CLI and VS Code

```bash
copilot plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
copilot plugin install resale-classifieds@fuelmyagent
```

In a Copilot CLI session, run `/mcp auth resale-listings` to sign in to Apify. The plugin adds the skills, the nine commands, the resale-report-writer agent and the resale-listings server.

In VS Code, turn on the `chat.plugins.enabled` setting, run **Chat: Install Plugin from Source** from the Command Palette and enter `FuelMyAgent/resale-classifieds`.

### Grok Build

```bash
grok plugin install FuelMyAgent/resale-classifieds --trust
```

`--trust` confirms that you trust the plugin; without it, Grok installs nothing. Then open `/mcps`, select **resale-listings** and press `i` to sign in to Apify.

### Grok Bot and Cursor

The plugin is not listed in their marketplaces yet. Once it is, add it from the marketplace and sign in to Apify when the resale-listings server asks.

On grok.com you can use the Actors today without the skills: open Connectors, add a custom connector and paste the server URL below.

### Hermes Agent

Needs Hermes 0.21.6 or newer, which loads Agent Plugins packages (a root `plugin.json`).

```bash
hermes plugins install FuelMyAgent/resale-classifieds --enable
```

The package declares the resale-listings server, but Hermes signs in to a remote server only when your own configuration asks for it. Register the server under the same name with browser sign-in, so Hermes uses your Apify account for it. Run this in a terminal, not from a script, because Hermes starts the sign-in only when it can talk to you:

```bash
hermes mcp add resale-listings --auth oauth --url "https://mcp.apify.com/?tools=muhammadafzal/craigslist-scraper,muhammadafzal/offerup-us-marketplace-scraper,muhammadafzal/kijiji-ca-scraper,muhammadafzal/gumtree-scraper-au-uk-nz-za,muhammadafzal/wallapop-listings-scraper,muhammadafzal/ricardo-ch-scraper,muhammadafzal/chotot-com-scraper,muhammadafzal/bonanza-marketplace-scraper,muhammadafzal/swappa-listings-scraper,muhammadafzal/grailed-fashion-scraper,muhammadafzal/vestiaire-collective-scraper,muhammadafzal/liveauctioneers-scraper,muhammadafzal/vialibri-books-scraper,muhammadafzal/estate-sale-garage-sale-finder"
```

Hermes opens Apify's consent page in your browser. After you allow access it lists the server's tools (the 14 Actors plus the run, dataset and record tools); press Enter to enable them all. `hermes mcp test resale-listings` confirms the connection, and `hermes mcp login resale-listings` signs in again later if the access is ever revoked.

Every search is a paid Actor run on your Apify account, so the package marks the server `untrusted`: Hermes asks before each call and refuses them in unattended runs. Your own server entry replaces the package's entry, including that setting; add `trust: untrusted` under `mcp_servers.resale-listings` in `~/.hermes/config.yaml` to keep the prompts.

To install only one skill instead of the whole package: `hermes skills install FuelMyAgent/resale-classifieds/skills/classifieds-search`. The resale-listings server still has to be added as above. The other skills read reference files kept in the `classifieds-search` folder (for example `../classifieds-search/references/price-table.md`), so install the whole package when you can.

### OpenCode

OpenCode has no plugin bundle, so the skills, the server and the extras are added separately:

```bash
npx skills add FuelMyAgent/resale-classifieds -a opencode -g
```

```bash
opencode mcp add resale-listings --url "https://mcp.apify.com/?tools=muhammadafzal/craigslist-scraper,muhammadafzal/offerup-us-marketplace-scraper,muhammadafzal/kijiji-ca-scraper,muhammadafzal/gumtree-scraper-au-uk-nz-za,muhammadafzal/wallapop-listings-scraper,muhammadafzal/ricardo-ch-scraper,muhammadafzal/chotot-com-scraper,muhammadafzal/bonanza-marketplace-scraper,muhammadafzal/swappa-listings-scraper,muhammadafzal/grailed-fashion-scraper,muhammadafzal/vestiaire-collective-scraper,muhammadafzal/liveauctioneers-scraper,muhammadafzal/vialibri-books-scraper,muhammadafzal/estate-sale-garage-sale-finder"
```

```bash
opencode mcp auth resale-listings
```

For the commands and the resale-report-writer subagent, copy the `opencode/commands` and `opencode/agents` folders of this repository into `~/.config/opencode/`.

### More agents

| App | How to install |
|---|---|
| Google Antigravity | `agy plugin install https://github.com/FuelMyAgent/resale-classifieds` |
| Kiro | Powers panel, **Add Custom Power**, **Import power from GitHub**, then `https://github.com/FuelMyAgent/resale-classifieds` |
| Devin (formerly Windsurf) | `devin plugins install FuelMyAgent/resale-classifieds` |
| Factory Droid | `droid plugin marketplace add FuelMyAgent/fuelmyagent`, then `droid plugin install resale-classifieds@fuelmyagent --scope user` |
| Augment (Auggie CLI) | `auggie plugin marketplace add FuelMyAgent/fuelmyagent`, then enable the plugin in `/plugins` |
| JetBrains Junie CLI | `/extensions marketplace add FuelMyAgent/resale-classifieds`, then `/extensions install resale-classifieds` |
| Mistral Vibe | clone this repository into `~/.vibe/plugins/resale-classifieds`, run `/reload-plugins`, then `/mcp login resale-listings` |
| Cline, Kilo Code, Amp, Goose and other agents that read Agent Skills | `npx skills add FuelMyAgent/resale-classifieds` installs the skills; then add the server URL below as a remote MCP server with OAuth in that app |

### Server URL

Any MCP client can use the Actors directly by adding this URL as a remote (streamable HTTP) server with OAuth:

```
https://mcp.apify.com/?tools=muhammadafzal/craigslist-scraper,muhammadafzal/offerup-us-marketplace-scraper,muhammadafzal/kijiji-ca-scraper,muhammadafzal/gumtree-scraper-au-uk-nz-za,muhammadafzal/wallapop-listings-scraper,muhammadafzal/ricardo-ch-scraper,muhammadafzal/chotot-com-scraper,muhammadafzal/bonanza-marketplace-scraper,muhammadafzal/swappa-listings-scraper,muhammadafzal/grailed-fashion-scraper,muhammadafzal/vestiaire-collective-scraper,muhammadafzal/liveauctioneers-scraper,muhammadafzal/vialibri-books-scraper,muhammadafzal/estate-sale-garage-sale-finder
```

## Pricing

The plugin itself is free. Each result is billed by Apify on your account at the Actor's pay-per-event price, plus a start fee per run. Prices below are the Apify Store prices on the FREE tier as of 2026-12-17; paid Apify plans pay the same or less (on the top tiers, about 20 percent less per result for most Actors, about 25 percent less for Vestiaire Collective and about 30 percent less for OfferUp and Bonanza). The start fee is the total per run at the Actor's default memory. A search that finds nothing normally charges only the start fee.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| Craigslist | `craigslist-scraper` | USD 0.003001 | USD 0.006251 | 20 listings: about USD 0.07 |
| OfferUp | `offerup-us-marketplace-scraper` | USD 0.01 | USD 0.005 | 20 listings: about USD 0.21 |
| Kijiji | `kijiji-ca-scraper` | USD 0.005001 | USD 0.007807 | 20 listings: about USD 0.11 |
| Gumtree and Trade Me | `gumtree-scraper-au-uk-nz-za` | USD 0.006001 | USD 0.006251 | 20 listings: about USD 0.13 |
| Wallapop | `wallapop-listings-scraper` | USD 0.019 | USD 0.005 | 20 listings: about USD 0.39 |
| Ricardo | `ricardo-ch-scraper` | USD 0.005001 (concise mode) | USD 0.013781 | 20 listings: about USD 0.11 |
| Chợ Tốt | `chotot-com-scraper` | USD 0.012011 | USD 0.006735 | 20 listings: about USD 0.25 |
| Bonanza | `bonanza-marketplace-scraper` | USD 0.018 | USD 0.005 | 20 listings: about USD 0.37 |
| Swappa | `swappa-listings-scraper` | USD 0.02 | USD 0.005 | 20 listings: about USD 0.41 |
| Grailed | `grailed-fashion-scraper` | USD 0.005001 | USD 0.006251 | 20 listings: about USD 0.11 |
| Vestiaire Collective | `vestiaire-collective-scraper` | USD 0.021 | USD 0.10 | 10 products: about USD 0.31 |
| LiveAuctioneers | `liveauctioneers-scraper` | USD 0.005001 | USD 0.006251 | 20 lots: about USD 0.11 |
| viaLibri | `vialibri-books-scraper` | USD 0.00352 | USD 0.006251 | 20 listings: about USD 0.08 |
| EstateSales.NET | `estate-sale-garage-sale-finder` | USD 0.015 | USD 0.006251 | 25 sales: about USD 0.38 |

A price check from 40 comparable listings on one site costs about USD 0.13 (Craigslist) to 0.81 (Swappa); 40 Grailed sold prices about USD 0.21; 20 LiveAuctioneers price results about USD 0.11, or 0.21 with 20 upcoming lots; a resale report for a game console across three US sources about USD 1.26. Before the first paid run in a conversation, and again before anything estimated above USD 0.50, the agent tells you the estimate and waits for your yes. Ask "what will this cost" to get an estimate without running anything.

## Data and privacy

- Your request (an item, a city or region, a price, a listing or search link) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public pages of the sites listed in [Sources covered](#sources-covered). No Actor signs in to an account, and the plugin never sends names, contact, ID or payment details anywhere.
- Results are stored in your Apify account's datasets for your plan's retention period, where you can download them as CSV, Excel or JSON. The plugin stores nothing itself and sends nothing to any other service. The `/resale-report` command, the `resale-report-writer` agent and saved watches write their files only to your working folder.
- **Prices are snapshots.** Every price shows its kind and when it was fetched, and is a listing snapshot, not an offer, appraisal or valuation. Asking prices, bids, buy-now prices, sold prices, auction results and estimates are labelled and never mixed. A price-check figure summarizes a capped sample from one or two sites; it is not a valuation.
- **People in the data.** Most of these sites are used by private people. Several Actors return seller names, usernames or profile links (Ricardo in detailed mode, Chợ Tốt, Wallapop, Swappa, Grailed, Vestiaire Collective, and Gumtree, OfferUp and Bonanza with details), Craigslist returns the full ad text, which can hold a phone number, and Wallapop and Chợ Tốt return approximate coordinates. The skills never put seller names, usernames, profile links, phone numbers, emails, descriptions, street addresses, private sellers' postal codes or coordinates into answers, CSV files, watch files or reports; shop, auction-house and bookseller names are left out too. Detail modes that add seller data stay off, Ricardo runs in concise mode, and the estate-sale finder never fetches street addresses and shows city and state only. The plugin does not look up or track people. Fields an Actor returns still land in the run's dataset in your Apify account.
- **Kijiji's terms.** Kijiji's own terms restrict automated collection without its written permission, as the Kijiji Actor's README says; the agent tells you before the first Kijiji run so you can decide whether your use is permitted.
- **Not advice.** The plugin gives listing evidence, not appraisals, authentication, grading, IMEI or blacklist checks, edition verification or investment advice. Edition and signature claims on viaLibri are the booksellers'; condition grades are each site's own.
- Listings, photos, descriptions and auction results belong to the sites and sellers that publish them: use them for your own research.
- You authorize Apify through OAuth in your app's connector or MCP settings. The plugin itself holds no Apify account details.
- Questions and requests: https://github.com/FuelMyAgent/resale-classifieds/issues

## Frequently asked questions

**Is this an official tool of these sites?** No. The plugin and the Actors are independent and not affiliated with Craigslist, OfferUp, Kijiji, Gumtree, Trade Me, Wallapop, Ricardo, Chợ Tốt, Bonanza, Swappa, Grailed, Vestiaire Collective, LiveAuctioneers, viaLibri, EstateSales.NET, or with Apify.

**Can it buy, bid or message a seller for me?** No. It finds and compares only. It gives you the listing link, and you contact the seller, bid or buy on the site yourself.

**Is the price check what my item is worth?** No. It is what comparable items were listed for, sold for or reached at auction in the sample at the time shown, with the sample size. Asking prices are often above selling prices, and condition, completeness and authenticity are not fully visible in the rows.

**Where do sold prices come from?** Only Grailed (fashion) and LiveAuctioneers (auction price results). Swappa, Vestiaire Collective, viaLibri and the classifieds sites return current listing prices: asking prices, except Ricardo auction rows, Trade Me rows and viaLibri auction rows, whose price kind is not documented. The agent labels each one.

**Why is the price different on the site?** Listings change, items sell, and auctions move. The agent shows when each price was fetched; the site is always the final word. None of the sources documents whether prices include fees, taxes or a buyer's premium; Bonanza's price excludes shipping.

**Can it search Kijiji by keyword?** Kijiji's Actor takes only search links, and its keyword link form is not documented. Paste a Kijiji search link from your browser for the best result; otherwise the agent searches a documented category and city and filters by title, and says so.

**Can I choose the area on OfferUp?** No. The Actor has no place input; OfferUp sets the area. The agent keeps only rows in your place and says how many were outside it.

**Do I need API keys?** No. Apify signs you in through your browser, and the Actors need no other keys.

## Skills and commands in this plugin

- **classifieds-search**: second-hand listings on local classifieds by item and place, with asking price, condition, place and fetched time.
- **resale-price-check**: an item's price against comparable listings, sold prices or auction results, with median, middle half, sample size and where your price falls.
- **used-device-prices**: used phone asking prices on Swappa by storage, carrier and condition grade, from a Swappa product page.
- **fashion-resale**: designer and streetwear listings and sold prices on Grailed, and luxury listings on Vestiaire Collective.
- **collectibles-auctions**: upcoming LiveAuctioneers lots with estimates and bids, and past price results.
- **rare-book-search**: rare, antiquarian and first-edition book listings from many booksellers on viaLibri.
- **estate-sale-finder**: upcoming US estate, moving, garage and tag sales by city.
- **resale-watch**: a saved search re-run later to show new listings, price drops, auction updates and new sales.
- **resale-cost-estimate**: the Apify cost of any of the above before running it.
- **/resale-classifieds:find-secondhand**, **/resale-classifieds:resale-price**, **/resale-classifieds:used-phones**, **/resale-classifieds:designer-resale**, **/resale-classifieds:auction-lots**, **/resale-classifieds:rare-books**, **/resale-classifieds:estate-sales**, **/resale-classifieds:watch-resale** and **/resale-classifieds:resale-report** commands (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode; without the prefix outside Claude).
- **resale-report-writer** agent (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode): unattended resale reports and watch re-runs within the budget you approve (USD 3 by default, never above USD 10 without an explicit budget), with a Markdown report and a listings CSV on disk.

Codex and Hermes Agent load the skills and the resale-listings server only; there, ask for a resale report in plain words. In Codex the skills can also be called by name, for example `$classifieds-search`.

## Source and support

Source: https://github.com/FuelMyAgent/resale-classifieds. Changes in each version: [CHANGELOG.md](CHANGELOG.md). Issues and feature requests: https://github.com/FuelMyAgent/resale-classifieds/issues. The Actors are published on Apify Store under the `muhammadafzal` account.

**Live test, 2026-12-29.** Each of the 14 Actors was run through Apify's MCP server with this plugin's input and a cap of one row (LiveAuctioneers twice: upcoming lots and past results). All 15 runs succeeded and returned a row with the fields the skills read. The runs confirmed the Kijiji category link, the LiveAuctioneers `status=archive` link, Swappa's iPhone 14 Pro page and a Chợ Tốt city link. They also led to the corrections listed under 1.0.2 in the changelog. One row per Actor does not test larger runs, other regions (Gumtree Australia, Trade Me) or every filter, and Ricardo's keyword search was tested, not its links. With the switches the plugin sends, the rows from Kijiji, Gumtree, OfferUp, Bonanza, Ricardo and Wallapop held no seller name, and the estate sale held no street address.

Before that, on 2026-12-17: every Actor's input schema, output fields and price were read from its live Apify listing that day (and, where the listing returned only a README summary, from the Actor's full public README and build schema on the Apify API). Search URL forms were checked on the sites themselves with read-only requests that day: Chợ Tốt's keyword, city and category-and-city forms (`/mua-ban?q=`, `/mua-ban-<city>?q=`, `/mua-ban-<category>-<city>?q=`) and its `&page=` pages were confirmed; Kijiji answered with HTTP 429, and LiveAuctioneers, Swappa and Ricardo served bot challenges, so their URL forms come from the Actors' READMEs alone. Known gaps from that reading: Kijiji documents no keyword link; Swappa documents one product page and one filter (`carrier=unlocked`), so for devices other than iPhones the user pastes the Swappa product page, and its tests used phone pages only; OfferUp has no place input; Gumtree's `location` filter is a text match after extraction, Trade Me's price kind is undocumented and `za` returns nothing; Ricardo does not say whether an auction price is the current bid or the start price; LiveAuctioneers does not say whether a price result includes the buyer's premium; Grailed accepts up to 1,000 rows but its largest documented run returned 100; Vestiaire Collective always returns seller names (never shown) and takes 30 seconds to over 2 minutes for a few products; viaLibri does not document what an auction row's price is; the estate-sale finder has no date filter and its date format is not fixed. The plugin passes the plugin validators of Claude Code 2.1.345 and Hermes Agent 1.0.3.
