# Getting Started

## Install

1. Download the latest release from CurseForge, or the zip from GitHub Releases.
2. Extract it into your `Interface\AddOns` folder so the folder is named `ICantEvenRightNow`.
3. `/reload` or restart the game.

Upgrading keeps your rules, saved tasks and settings. A "What's new" card explains the changes, and `/icanteven migration` lists exactly what was carried over.

## The first five minutes

1. Type `/icanteven`. The addon asks one question: what is this character? A suggestion is already picked (Main, Leveling, Crafter or Utility). Skipping is safe; see [Characters and Roles](Characters-and-Roles).
2. Visit a bank. A small notice names the task that is ready ("Deposit Old Items: 23 ready"). Click Open.
3. Review the list. Every row says why the item is there and what will happen to it. Click **Select Movable**, then **Deposit**.
4. Visit a vendor and open **Sell Items That Can Go**. Selling stops at 12 items per click so every sale stays in the vendor's buyback; click again for the next batch.

## What "ready" means

Counts on Home only appear once the addon has the item details it needs. After a reload, or when a bank, vendor or auction house opens, you'll see "Getting ready... checking N items" first, then a stable result. Details that arrive late are flagged ("Rescan to include them") instead of changing the screen under you.

## Undo

Every move batch can be reversed with `/icanteven undo`, which pre-selects the reverse move for the latest batch. Vendor sales are limited to 12 per click precisely so the buyback tab can restore them.

## Other addons

The addon works alongside ElvUI, BetterBags, Auctionator and TSM. It never assumes it is the only thing moving or selling items, and it explains surprises that may come from elsewhere.
