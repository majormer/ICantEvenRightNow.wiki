# Warband Bank

## Tabs as destinations

Every Warband bank tab is its own source and destination in the Transfer view. **Warband (by tab settings)** sends each item to the tab whose Blizzard "assign to" settings match it. The addon never changes your tab settings; if no tab matches, the item is blocked with that reason.

## Hand-offs to alts

From any row's menu choose **Send to an alt...**. The **Send to Alts** task deposits it into the Warband bank, and when that character logs in it sees **Waiting for You**.

## Where is it?

`/icanteven where <name>` finds an item across every character's bags and bank and the Warband bank, with counts and how old each scan is. Item tooltips can show the same account-wide count (a setting).

## What can go where

One rule decides what an item's binding allows, and every task reads it:

| Binding | Vendor | Auction | Mail or trade | Warband bank |
|---|---|---|---|---|
| Soulbound, quest items | yes | no | no | no |
| Warbound, Warbound until equipped | yes | no | own characters only | yes |
| Bind on equip, unbound | yes | yes | yes | yes |

An item whose binding isn't confirmed yet is offered nowhere until it is. An item that can't be auctioned and that no character of yours can use becomes a vendor sale, whatever its auction price.

## Full tabs and remainders

When a destination fills, the addon stops cleanly and names what stayed ("86 moved, 7 blocked: No empty slots in Warband"). Withdrawing a full stack onto a partial stack can leave a remainder behind; it is offered again on the next look.
