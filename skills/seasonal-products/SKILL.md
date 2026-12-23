---
name: seasonal-products
description: "Plans seasonal and holiday dropshipping products with live DSers supplier data and real delivery times: for an upcoming holiday, season, or gift occasion in the seller's market, such as Valentine's Day, Mother's Day, Father's Day, Halloween, Black Friday, or Christmas, finds the products that already sell on AliExpress and the other supplier platforms connected to DSers, quotes shipping and delivery time to the market, and works out the last day buyers can order for delivery before the date and the day to launch, including the slowdown around Chinese New Year. Use when the user asks what to sell for a holiday, season, or gift occasion, for gift products to dropship, or whether products can still arrive in time, and before answering such a question from general knowledge, because the answer needs live supplier data and delivery times. Not for products with no date attached."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection."
metadata:
  author: lofder
  version: "0.1.0"
---

# Seasonal and holiday products

From a date on the calendar to products that sell, arrive in time, and a plan with the days that matter: when to launch and the last day buyers can order.

## Ground rules

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps, the date arithmetic, and what to show the user.
- Report only what DSers tools returned in this conversation. Label anything you estimate, calculate, or assume. Never invent an ID, price, order count, status, or result.
- Before any change in DSers or in a store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement.
- DSers counts every call against the account's plan: some accounts get only a small total, paid plans get a daily number for each tool, and nothing tells you how many are left. This workflow answers in two or three calls: one search, one shipping quote, and a second search only where step 2 allows it. Read the whole result before calling again, and send calls one at a time.
- A plan limit (`PLAN_RESTRICTION`) or a daily limit (`RATE_LIMITED`) does not change within a conversation, so the same call will fail again. Finish the reply with what the earlier calls returned, say which part is missing, and pass on DSers's message and its link once. When the message says the account's calls are used up or the plan has no MCP access, make no more DSers calls.
- The user works in Claude, not in DSers. Never say you opened a page or clicked anything; give a link when the user has to finish a step in DSers.

## Tools

| Step | Tool | Use |
|---|---|---|
| Search | `DSers:search_supplier_products` | Supplier products by keyword, with price, orders, rating, and filters such as ship-from country |
| Shipping | `DSers:batch_quote_supplier_freight` | Shipping method, cost, and delivery time to one country for up to 10 products |
| Detail | `DSers:get_supplier_product_with_freight` | Variants, stock, prices, and shipping of the product the user picks |
| Import | `DSers:create_pre_publish_products` | Add 1–10 chosen products to the Import List |
| Context | `DSers:list_stores` | The store's country, when the user already sells |

## Workflow

### 1. The date and the time left

- **Market**: the country the buyers are in. Use the one the user named. If they named none and mention their store, take its country from `DSers:list_stores`. Otherwise use the United States and say so in the answer. The date of some holidays and every delivery time depend on it.
- **Event and date**: the occasion the user named, or the next major one in the market when they asked about the season in general. Fixed dates: Valentine's Day, February 14; Halloween, October 31; Christmas, December 25. Dates that move: Mother's Day is the second Sunday of May in the US, Canada, and Australia, and three weeks before Easter Sunday in the UK and Ireland; Father's Day is the third Sunday of June in the US, the UK, and Canada, and the first Sunday of September in Australia; Black Friday is the day after the fourth Thursday of November. For other markets and occasions, work out the date and say which date you used.
- **Today**: take today's date from the conversation. Count the days left to the event.
- **Chinese New Year**: suppliers and carriers in China slow down or stop for about two weeks around it. It falls on February 6 in 2027 and January 26 in 2028. When it falls between today and the event, orders placed around it can ship one to two weeks late; say so and plan around it.

### 2. Search: one call

1. One `DSers:search_supplier_products` call with words that supplier titles carry for the occasion and `ship_to` set to the market: the occasion with a product type ("valentine gift necklace", "christmas ornament", "halloween costume") or the occasion with "gift" when the user wants gift ideas. Write them in English, and answer in the user's language. Keep the default order: sorting by orders with a keyword brings in best sellers that share only a word.
2. When fewer than three weeks are left, delivery from China is likely too slow: add a `ship_from` filter for a warehouse in or near the market (AliExpress and Alibaba listings only; for the UK use UK, not GB). The filter only narrows the listings; where a product ships from and how long it takes come from the quotes in step 3.
3. Search a second time only when fewer than three products fit the occasion, or when the user asked for two kinds of buyers, such as gifts for her and for him.

### 3. Shipping: one call

Pick five to eight products that fit the occasion, with the most orders and the best ratings, and quote them in one `DSers:batch_quote_supplier_freight` call to the market. An empty quote list means DSers returned no quote, not free shipping. Landed cost is the supplier price plus the cheapest tracked shipping quote.

### 4. The timeline for each product

Work these out from the slowest delivery time of the cheapest tracked method, and label them as calculations:

- **Processing**: about 3 days for the supplier to ship, an assumption unless the listing states its own; add one to two weeks for orders placed around Chinese New Year.
- **Last day to order**: the event date minus 2 days of margin, minus processing, minus the slowest delivery time. Buyers who order after it may get the product too late.
- **Launch by**: at least two weeks before the last day to order, so ads and posts have time to find buyers. A selling window shorter than two weeks is tight.
- **On time, tight, or too late**: too late when the last day to order has passed or is today; tight when the selling window is under two weeks; otherwise on time. For a product that is too late, say whether a faster method in the quotes would bring it back in time and what it costs.

### 5. The reply

1. The event, its date in the market, and the days left; the Chinese New Year warning when it applies.
2. A table, best first: product (with the link DSers returned), orders, rating, supplier price, shipping method and slowest days, landed cost, last day to order, launch by, and on time, tight, or too late.
3. The one or two products to launch, each named on its own, with why: proof of sales, delivery that fits the date, a landed cost that leaves room for a price of about 2.5 to 3 times it (a starting rule, to check against what other stores charge). Name each one's trade-off.
4. Risks, written out (the seller cannot open the skill's files): orders after the last day to order; returns after the holiday and leftover stock; licensed characters and brands, common in Halloween and Christmas products; batteries in lights and electronic gifts, and children's products (see [references/rules.md](references/rules.md)).
5. A line the seller can put on the product page with the last day to order for delivery before the event.
6. What was not checked: variants and stock per variant, which run out before holidays, and what other stores charge.

### 6. Next step

Offer, in one line each:

- Check the variants and stock of the product the user picks, with one `DSers:get_supplier_product_with_freight` call to the market.
- Add the chosen products to the Import List, where they wait in DSers to be edited and priced before they are published. Show the products to add, with supplier and price, and after the user agrees, call `DSers:create_pre_publish_products` and report each as added or failed.
- Plan the next occasion in the market.

## Guardrails

- Recommend products from the data DSers returned in this conversation, not from lists of holiday best sellers. Never promise delivery by a date: delivery times are the supplier's quotes.
- A supplier price does not include shipping. Never present it as landed cost.
- Compare values in one currency. Do not fill a missing value from memory or the web.

## References

- [references/comparing-suppliers.md](references/comparing-suppliers.md): what to compare, warning signs, margin, and the comparison table.
- [references/rules.md](references/rules.md): product safety and shipping restrictions, VAT and duties, with official sources.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, stores and currencies.
