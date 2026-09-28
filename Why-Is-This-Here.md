# Why Is This Here?

Every row and tooltip explains why an item is being kept, and the verdict comes in three kinds:

- **Keep**: the addon found a reason to hold it.
- **Can go**: nothing keeps it; a sell, auction or destroy task may offer it.
- **Your call**: the addon can't decide for you and says why.

`/icanteven why` prints a read-only summary grouped into Can go, Your call and Worth keeping. `/icanteven explain <name>` prints everything the addon knows about one item.

## Reasons you will see

| Reason | Verdict |
|---|---|
| Appearance already collected / not collected | Can go / Keep (equip it once) |
| Collectible learned / not learned (toys, mounts, pets, recipes) | Can go / Keep (use it) |
| Pet collected to its limit | Can go |
| Starts a quest you haven't done / already done / in progress | Keep / Can go / Keep |
| Material one of your crafters uses / no crafter uses | Keep / Can go |
| Lumber for crafting house decor | Keep |
| Decor for your house (add it to the House Chest), house plans, housing dye | Keep (use it) |
| Upgrade for a character / wearable but not an upgrade / below what you wear and can't be upgraded | Keep / Your call / Can go |
| Gear token for a class one of your characters plays | Keep |
| In an equipment set | Keep |
| Set bonus: completes a set / an old class set replaced by the one you wear | Your call / Can go |
| From the current expansion | Keep |
| Utility item you carry (Jeeves, repair bots, gadgets) | Keep, stays in the bags |
| Legendary: many players keep these | Keep, asks twice before selling |
| Heirloom copy the journal already has | Can go (destroy) |
| Deck card | Can go (auction) |
| Junk, spent consumable | Can go |
| Vendor refused it / the auction house refused it | remembered; other channels |
| Your decision (sell, auction, destroy, keep, use, defer) | as decided |
| No clear reason found | Your call |

## Rules you can set

Per item: **Protect**, **Ignore**, **Never Sell**, and keep reasons: Keepsake, Keep for an alt, Keep for an event, Investment (with a reminder), Keep for now (asks again when you wear something better in that slot).

## Time held

Items record when they were first seen in each place, so the addon can say "held 71 days" and prefer old, untouched items when it suggests what can go.
