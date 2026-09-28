# Auction House

## Prices

Prices come from Auctionator or TSM when installed, or from **Price My Items** at an auction house (it looks up only items you own). Each price shows its source and age; old prices are marked, and gear prices only known for the base item are "approximate". When several sources know a price, the freshest wins, and a confirmed price beats an unconfirmed one of the same day.

Listings far above an item's usual price are marked **unconfirmed** and never counted as value; such items are blocked from listing with "set it yourself" until you enter a price you trust.

## Auction candidates

An item is a candidate when it can be auctioned (see [What can go where](Warband-Bank#what-can-go-where)) and nets noticeably more at auction than at a vendor. Candidates are flagged at vendors and never pre-selected for selling.

At a bank, the **Auction Candidates** card pulls them into your bags. At the auction house it lists them.

## One-button listing

Each row shows the price it will post at: the freshest trusted price undercut by 1% (at most 5g), never below the vendor price, in whole silver. **List 1 of N** posts the next selected item for 24 hours. The game allows one auction per click, so the rest stay selected; click again. Commodities list the whole stack; gear lists one item.

Every post is confirmed with the auction house. A refusal ("Warbound items can only be given to other characters in your Warband", "cannot auction an item with used charges") is reported as "Not listed", remembered, and shown by `/icanteven refused`.

## Price first, then sell

Opening a sell task asks first when items in it could sell at the auction house but have no price from the last day. "Sell anyway" stops asking for the session. After an Auctionator full scan, items it found no listings for are no longer held back.

## Auctionator

With Auctionator installed, **Check Prices in Auctionator** searches every candidate in its Shopping tab, or saves them as the shopping list "I Can't Even: Auction Candidates" away from the auction house.

## Auction mail

Auction returns and gold wait in the mailbox and are deleted after 30 days. The addon remembers each character's last auction house visit and mailbox contents, and warns 10 days ahead on any character.
