# Features

Every page has an Account and Server switcher. Related pages are grouped into sidebar dropdowns (Dungeon Check List, PvP, Crafting, Collections) that open when you're on one of their pages. Screenshots of each page are in the [README](https://github.com/Illyriat/WhatShouldIDo#features).

## Home

- **Today's Undaunted Pledges**, resolved against real dungeon names, plus a collapsed-by-default 5-day preview of upcoming pledges. The rotation is computed by the Data Collector addon (via LibUndauntedPledges) and is per realm - NA and EU can differ on the same calendar day.
- **Who still needs each pledge dungeon** - based on per-character dungeon *quest* completion, not achievements, so it's accurate per character rather than per account.
- **Daily riding training** - which characters are ready for Capacity / Stamina / Speed training.
- **Welcome banner** naming the selected account, with that realm's total Champion Points underneath (Champion Points are earned per account *per megaserver*, so this follows the Server switcher).
- **Wealth Tracker** next to Today's Pledges: that realm's total Gold, Alliance Points, Tel Var Stones and Writ Vouchers - the shared account-wide bank plus every character's carried amount - with a collapsible breakdown of the bank total and a per-character table.

## Dungeon Check List

A per-character checklist of every one-time quest that grants a skill point. It's a sidebar dropdown with four sub-pages, so no single page turns into an endless scroll:

- **Base Game** and **DLC** - every Undaunted Pledge dungeon's quest.
- **Solo Dungeons** - the Update 51 solo versions of Moon Hunter Keep and March of Sacrifices. Their quests are separate from the group versions', so each character can earn both skill points.
- **Arenas** - Maelstrom Arena (normal or veteran) and the Infinite Archive. The other arenas don't grant a skill point, so they aren't listed.

Everything is tracked per character from quest completion, not achievements, so it stays accurate even where ESO's achievement is account-wide (as Maelstrom Arena's is). Solo Dungeons and Arenas need Data Collector v1.6.0 or newer.

## PvP

A sidebar dropdown with two pages.

### Alliance Rank

Each character's Alliance War rank as a circular progress ring toward Rank 50, plus the exact Alliance Points remaining.

### Campaign Tiers

A table of each character's home Alliance War campaign, reward tier and progress toward the next tier, straight from the game. Once a campaign's end time passes, that character's row shows **Campaign ended - log in to update** until they log in again and pick up the new campaign. Needs Data Collector v1.7.0 or newer.

## Crafting

- **Alchemy** - pick a solvent and 2-3 reagents to see which effects the mix produces (and which land on the wrong side), or pick the effects you want and get the reagent combinations that make them, cleanest first. Up to date with Update 51's alchemy rework (38 reagents, 34 effects).
- **Enchanting** - pick Potency + Essence + Aspect runes to see the exact glyph (item type, effect, level, quality), or pick the glyph you want and the runes you need light up. Includes a full essence-rune reference table.

Both work fully offline with bundled official icons.

## Collections

- **Music Boxes** - every currently-obtainable Music Box furnishing with its cost and source; tick off what you own. Tracked separately per account and server. The list is saved locally (per device), so it doesn't sync between PCs.

## Achievements

This app's own medals - separate from anything ESO tracks, and not gated behind an addon. They're built from progress you've already made elsewhere in the app.

| Achievement | Tiers | Based on |
|---|---|---|
| **Music Box Collection** | Tin -> Gold: Owner (1 collected), Collector (5), Curator (half), Maestro (all) | Music Boxes |
| **Alliance War Veterans** | Tin -> Platinum: Veteran (1 character at Alliance Rank 50), Champion (3), Warlord (6), Grand Marshal (10), Grand Overlord (20) | Alliance Rank |
| **Wealth** | Peasant -> Magnate; you only advance once *every* currency clears that class's bar | Wealth Tracker |

Wealth needs Gold, Alliance Points, Tel Var Stones **and** Writ Vouchers (bank plus every character carrying them) to all catch up, so a gold pile alone won't carry you past whichever currency you've neglected. Magnate is deliberately the hardest medal in the app: 5 billion Gold, 250M Alliance Points, 1.5M Tel Var Stones and 15,000 Writ Vouchers, all at once.

An achievement disappears from the page if the feature it tracks is turned off in Settings.

## Settings

- **ESO Data Folder** picker with live feedback on how many accounts and characters it found (for when Documents isn't where the app expects).
- **Addons** - install/update the Data Collector and check LibUndauntedPledges. See [Getting Started](Getting-Started).
- **Features** - a per-user checklist for hiding pages you don't personally use. Nothing is lost when you hide one; turn it back on any time.
- **Language** - the app's own text in English, French, German, Spanish, Polish or Russian. Applies instantly and persists across restarts. ESO's own game data (dungeon names, alchemy reagents/effects, enchanting runes, music box names/descriptions) always stays in English.
- **Themes** - System, Dark, Light, Ember and Frost.
- **Check for Updates** and **Refresh**.

Problems with any of the above? See [Troubleshooting](Troubleshooting).
