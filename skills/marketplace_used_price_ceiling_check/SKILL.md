# Price used items against the new and clearance ceiling

## Settle what is being priced

- Identify the exact item, variant, quantity and condition from the label, photos and the user before naming a price. When the count or variant is ambiguous, ask, or label every price as conditional on that answer instead of presenting options as settled.

- Adjust every comparable for size, model generation, condition and included parts. A bigger or newer unit listed for sale is an upper bound for a smaller or older one, not a comparable price.

## Check the ceiling before the asking prices

- Check the current new price in the user's country and, for a discontinued item, the last clearance price, before recommending a used price. The original retail price is not the ceiling when the item was later cleared for less.

- Search the retailer product page and a clearance or discontinued listing for that last price when the page has moved or gone. State the source and how current it is, and qualify a price you could only find in an old listing or search result.

- Keep a recommended used asking price below the lowest credible new or clearance price for the same item once delivery the buyer would pay and warranty they would lose are counted, unless sold evidence shows a scarcity or collectible premium. Discontinued on its own is not that evidence.

- Verify a lower new or clearance price the user supplies before defending an earlier recommendation, then reprice from it. The user finding the ceiling is a sign the check was skipped, not a detail to argue with.

## Treat unsold asking prices as a ceiling, not a value

- Look for recent sold prices first. When the platform shows no sold data, say so plainly and treat asking prices as the most a seller hoped for, not what the item is worth.

- Check how long each comparable listing has sat unsold when the platform shows it. A listing unsold for months is evidence its price is too high, so discount well below it instead of averaging it with others or matching the lowest one.

- Apply the same ceiling when assessing a used buy. A used asking price at or above the new price only makes sense with a clear reason, such as included extras or no new stock, and otherwise the offer belongs below the new price or the new item is the better buy.

## Present the price with its evidence

- Give a list price and the sale price to expect, with a lower faster-sale option when speed matters. Name the evidence behind each figure, such as sold prices, unsold asking prices and their age, or the new and clearance ceiling.

- Offer listing price choices only after the ceiling and sold checks are done, so the user is choosing between prices that have already passed them.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for Marketplace comparable listings, their prices, condition, location and listing age when shown.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [eBay](https://www.ebay.com/) for sold listing prices when the local marketplace shows only asking prices. Carry the exact model, variant and condition into `browser.browse` and verify the sold price and date there.

## Alternatives for better results

- When no sold price and no new or clearance price can be verified, present a wide range labelled as asking-price evidence only and let the user pick the speed tradeoff, rather than a single confident figure.
