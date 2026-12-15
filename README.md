# BlazeCraftProfit

Crafting costs and estimated auction profits inside the WoW Forever professions interface, using [Goldwright](https://www.curseforge.com/wow/addons/goldwright) prices.

The selected recipe shows two material costs: minimum auction prices and market value.
For auctionable items, each cost has two profits, selling the full craft at minimum or market value, after the AH fee.
Positive profit is green; negative profit is red. Hover the panel for full amounts and details.

![BlazeCraftProfit showing crafting costs and profits for Black Silk Pack](images/crafting.png)

Hover the table to see a per-ingredient breakdown of crafting costs. Minimum and market
values show the total cost for the quantity of each ingredient required by the recipe.

![BlazeCraftProfit tooltip showing the ingredient cost breakdown for Runecloth Bag](images/ingredient-breakdown.png)

Direct enchants show a compact cost display beside the target item slot. Craftable items
within Enchanting retain the full profit table.

![BlazeCraftProfit showing crafting costs beside the target slot for Enchant Weapon - Insight](images/enchant-cost.png)

Bind on Pickup items show a **Cannot be auctioned (BoP)** heading and crafting costs,
without profit columns.

![BlazeCraftProfit showing crafting costs for a Bind on Pickup item](images/bop-cost.png)

Vendor purchase prices take priority in both cost calculations. Opening a merchant records
money-only, unlimited-stock offers at their per-item price. Prices are saved per character,
including the discount offered on that visit. Until a price is learned, Goldwright prices apply.
Owned materials still count at their full price. For Bind on Pickup ingredients, each
missing price appears as **BoP** and is excluded from that column's cost and profit
calculations. Other missing required prices show **Unknown**.

Install alongside [**Goldwright**](https://www.curseforge.com/wow/addons/goldwright) and its appropriate price data. Without auction data, known
vendor material costs can still be shown, but auction-dependent values remain unknown.

Amounts are per craft, not per individual output item or the selected batch size.
Cooking profit estimates include the character's active Master Chef rank.
Each rank adds a 10% chance of one extra item. At rank 3/5, a recipe that
normally produces two items averages 2.30 per craft at the same material cost.
Profit includes the auction house's sales fee. Deposits and failed auctions are not included.
