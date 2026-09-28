# Troubleshooting

## Errors

`/icanteven errors` shows Lua errors the addon logged; `/icanteven clearerrors` clears them. With BugSack and BugGrabber installed, errors are also saved to `WTF\Account\<account>\SavedVariables\!BugGrabber.lua`.

## Something looks wrong on Home

1. Click **Rescan**.
2. If a count still doesn't match its list, turn on the enhanced log with `/icanteven log on`, reproduce, then `/reload`. The log is saved to `WTF\Account\<account>\SavedVariables\ICantEvenRightNow.lua` under `debugLog`. Attach the relevant lines to a bug report.

## The bank shows nothing

Bank scans need the bank open. Open it, wait a few seconds for tabs to settle, then Rescan. Bag addons that replace the bank frame are fine; the addon reads the game's containers, not the frame.

## An item won't move

The row says why: bank closed, no free slots, Protect rule, moved since the scan, tab settings don't match. Fix the cause or use Custom transfer with a different destination.

## Prices missing or stale

Install Auctionator or TSM, or use **Price My Items** at an auction house. Each price shows its source and age. Items marked "price unconfirmed" need a price you trust before listing.

## Reporting a bug

Open an issue at <https://github.com/majormer/ICantEvenRightNow/issues> with the addon version, what you did, what you saw, and the lines from `/icanteven log 30` or the saved log.
