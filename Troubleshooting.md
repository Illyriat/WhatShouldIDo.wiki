# Troubleshooting

## In-App Issues

Problems with what the app shows once it's running - usually addon setup or data that hasn't been written to disk yet.

### "No characters found"

You'll see this on Home, Dungeon Check List, or Alliance Rank if the app can't find any USPF data. Fix:
1. Install and enable **[Urich's Skill Point Finder (USPF)](https://www.esoui.com/downloads/info1863-UrichsSkillPointFinder.html)** - it's required, everything else is optional.
2. Log into at least one character with it active.
3. Log out (or `/reloadui`) - **ESO only writes SavedVariables to disk on logout or `/reloadui`**, never while you're still playing. This is the single most common cause of "nothing showing up" - if you just installed an addon or finished a dungeon, you have to log out before the app can see it.
4. Click **⟳ Refresh** in the app (top right of most pages), or restart it.

### "Couldn't load pledge data" / "Couldn't load character data" / "Couldn't load dungeon data"

The app found your `Documents\Elder Scrolls Online` folder but couldn't parse a SavedVariables file. Usually means a file got corrupted or truncated mid-write (e.g. ESO crashed during logout). Try logging in and back out again to force a clean rewrite. If it keeps happening, please [open an issue](https://github.com/Illyriat/WhatShouldIDo/issues) with the exact error text.

### A character shows "Unknown Server" instead of NA/EU Megaserver

**[Skill Lines](https://www.esoui.com/downloads/info4041-SkillLines.html)** wasn't active when you last logged into that character - it's the addon that tags which megaserver a character lives on. Log into that character once with Skill Lines enabled, then log out.

### Alliance Rank / Champion Points / Wealth Tracker say "No data yet"

Those come from **[What Should I Do - Data Collector](https://github.com/Illyriat/WhatShouldIDoDataCollector)**, a purpose-built companion addon - it's optional, so the rest of the app works fine without it. Install it, log into each character once with it active, then log out. Champion Points and the Wealth Tracker's bank total are both account+realm-wide (not per-character), so any one character logging in on that realm is enough to populate them for the whole account - but the Wealth Tracker's per-character breakdown still needs each character logged in individually, the same as Alliance Rank.

### Riding Training always says "No characters ready to train right now"

That board needs **[Daily Craft Status](https://esoui.com/downloads/info2510-DailyCraftStatus.html)**. It's also possible every character genuinely has maxed Capacity/Stamina/Speed, or is still on cooldown - the daily reset is server-side, not something the app controls.

### Today's Pledges shows "no data" next to a dungeon name

The app scrapes eso-hub for the day's three pledge dungeons and matches each name against its own internal dungeon list (`src/shared/pledgeDungeons.ts`). "no data" means eso-hub returned a name the app doesn't recognize yet - usually a brand-new dungeon after a game update. [Open an issue](https://github.com/Illyriat/WhatShouldIDo/issues) with the dungeon name and it'll get added.

### Today's Pledges shows a "showing cached data" badge

The live fetch from eso-hub failed (network issue, site down, etc.), so the app fell back to the last successful fetch for that ESO day instead of showing nothing. Hover the badge to see when it was actually fetched. It'll self-correct next time the app can reach eso-hub.

### A page or sidebar item just isn't there anymore

Two different things can hide a page, and they behave differently:
- **Settings → Features**: a per-user "declutter" checklist - anyone can hide pages they don't personally use. Turn it back on there anytime; nothing is lost.
- **Developer build flags**: some features ship turned off entirely for a given release (see `CHANGELOG.md`/release notes). If it's not in your Settings → Features list at all, it's this - it'll show up again in a future release, not something you can toggle yourself.

### The Music Boxes checklist reset / looks different on another PC

Your collected list is saved with `localStorage`, per device, scoped per account **and** server - it never syncs anywhere. If you use the app on more than one PC, or reset browser/app storage, you'll need to re-tick things there. This is a known limitation, not a bug.

## Platform Issues

Problems with installing, launching, or updating the app itself - not tied to any one page or addon.

### The app can't find my ESO folder / OneDrive moved my Documents

Windows/OneDrive sometimes redirects `Documents` to a synced location the app doesn't check by default. Go to **Settings** and use the folder picker to point it at wherever `Elder Scrolls Online` actually lives - it shows live feedback on how many accounts/characters it finds in whatever folder you pick, so you'll know immediately if you got the right one.

### Windows says "Windows protected your PC" / macOS won't open the app

Expected, not a sign anything's broken - these builds aren't code-signed yet. On Windows, click **More info → Run anyway**. On macOS, right-click the app → **Open** to bypass Gatekeeper once.

### The app isn't offering an update

It only checks for updates once, at startup - there's no background polling. Use **Check for Updates** in Settings to force a check without restarting, or just relaunch the app.

## None of this fixed it

Open an issue on the [issue tracker](https://github.com/Illyriat/WhatShouldIDo/issues) with: what you expected vs. what happened, which addons you have installed and enabled, and whether you logged out / `/reloadui`'d after the addons collected the data you're expecting to see.
