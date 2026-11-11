# Troubleshooting

## In-App Issues

Problems with what the app shows once it's running - usually addon setup or data that hasn't been written to disk yet.

### "No characters found"

You'll see this on Home, the Dungeon Check List pages, Alliance Rank or Campaign Tiers if the app can't find any data at all. Fix:
1. Install and enable **What Should I Do - Data Collector** and **[LibUndauntedPledges](https://www.esoui.com/downloads/info3946-LibUndauntedPledges.html)** - the Data Collector addon is the only one this app reads data from, but as of v1.5.0 it won't load at all without LibUndauntedPledges installed alongside it, so you need both. The Data Collector ships inside the app: open **Settings -> Addons** and click **Install** (see [Getting Started](Getting-Started)). LibUndauntedPledges is a separate download from ESOUI. Also make sure both are switched on in ESO's Add-Ons menu.
2. Restart ESO (or `/reloadui`) so it loads them, then log into at least one character with them active.
3. Log out (or `/reloadui`) - **ESO only writes SavedVariables to disk on logout or `/reloadui`**, never while you're still playing. This is the single most common cause of "nothing showing up" - if you just installed an addon or finished a dungeon, you have to log out before the app can see it.
4. The app watches for that file to change and refreshes itself automatically within a couple of seconds - you shouldn't need to do anything else. If it still hasn't picked it up, click **⟳ Refresh** in **Settings** (above the ESO Data Folder section) to force it.

### Settings -> Addons says something is missing, too old, or has an update

Settings -> Addons shows a status for each addon. What the messages mean:

| Message | What to do |
|---|---|
| Data Collector: **not installed** | Click **Install**. It's copied into every ESO profile the app finds (live, EU, PTS). Then restart ESO (or `/reloadui`) and log into each character once. |
| Data Collector: **vX installed · vY available** | Click **Update**. This also happens automatically on app launch for a profile that already has the addon - but it's never applied to a profile you didn't install to, and it never downgrades a newer install. |
| "No ESO folder was found yet" | The app can't see your ESO folder. Check the ESO Data Folder picker in Settings, or launch the game once so it creates its folders. See also the OneDrive entry below. |
| "This build of the app doesn't include the addon" | You're running a build (usually a self-built dev copy) that was made without the addon. The official installers always include it - reinstall from the [Releases page](https://github.com/Illyriat/WhatShouldIDo/releases/latest). |
| "Installed, but it hasn't recorded anything yet" | The addon is in place but hasn't written any data. Enable it in ESO's Add-Ons menu, log into each character once, then log out or `/reloadui`. |
| LibUndauntedPledges: **not installed** | The Data Collector won't load without it. Download it from [ESOUI](https://www.esoui.com/downloads/info3946-LibUndauntedPledges.html) - it's a third-party library and is never bundled or installed by this app. |
| LibUndauntedPledges: **vX · too old** | Update it from ESOUI. The Data Collector needs `AddOnVersion` 102020 or newer. |
| "Couldn't install the addon: ..." | Usually a file-system problem writing to the ESO `AddOns` folder (for example a read-only or locked folder). Close ESO, check the folder's permissions, and try again. If it persists, [open an issue](https://github.com/Illyriat/WhatShouldIDo/issues) with the full message. |

After any install or update, ESO only loads addons at startup - restart the game or type `/reloadui`.

### "Couldn't load pledge data" / "Couldn't load character data" / "Couldn't load dungeon data"

The app found your `Documents\Elder Scrolls Online` folder but couldn't parse a SavedVariables file. Usually means a file got corrupted or truncated mid-write (e.g. ESO crashed during logout). Try logging in and back out again to force a clean rewrite. If it keeps happening, please [open an issue](https://github.com/Illyriat/WhatShouldIDo/issues) with the exact error text.

### One specific character doesn't show up at all, even though you've played it recently

The app needs a character's *name* before it'll list it at all, not just its stats - if that character last logged out with an older version of the Data Collector addon (before it started recording names), it won't appear yet even though its other data might already be on disk. Fix: update the addon, log into that specific character once with the current version active, then log out. This is a per-character thing - updating the addon doesn't retroactively backfill characters that haven't logged in since.

### Alliance Rank / Campaign Tiers / Champion Points / Wealth Tracker / Riding Training say "No data yet" for a character that does show up

All of these come from **What Should I Do - Data Collector**, the same required addon (the app bundles the newest version and updates an installed copy on launch - check Settings -> Addons), but each field was added in a different version:

| Feature | Added in |
|---|---|
| Alliance Rank | v1.0.0 |
| Champion Points | v1.1.0 |
| Wealth (Gold/AP/Tel Var/Writ Vouchers) | v1.2.0 |
| Character name, dungeon quest completion | v1.3.0 |
| Riding Training | v1.4.0 |
| Today's + upcoming Pledge rotation | v1.5.0 |
| Solo Dungeons and Arenas quest completion | v1.6.0 |
| Campaign Tiers | v1.7.0 |

If a character is missing just *some* of these, it most likely logged out with an addon version older than the one that added that field. Update the addon and log into that character again - each field only fills in once you've logged in with the version that records it. Champion Points, the Wealth Tracker's bank total, and the Pledge rotation are account+realm-wide (not per-character), so any one character logging in on that realm is enough to populate them for the whole account - but the Wealth Tracker's per-character breakdown, Alliance Rank, Campaign Tiers, Riding Training and the Solo Dungeons / Arenas ticks still need each character logged in individually.

### Solo Dungeons or Arenas are unticked for a character that's already done them

These two sub-pages need Data Collector **v1.6.0** or newer (the app bundles v1.7.0 and updates an installed copy on launch). Each character has to log in once with that version active, then log out or `/reloadui`, before their ticks show. Also note the Update 51 solo versions of Moon Hunter Keep and March of Sacrifices are separate quests from the group versions - finishing the group version doesn't tick the solo one, and vice versa.

### Campaign Tiers says "Campaign ended - log in to update"

Expected. Once a campaign's end time passes, the app knows the tier it has on disk is stale, so it flags the row instead of showing old progress. Log into that character, then log out or `/reloadui`, and the row picks up their new home campaign.

### Gold/currency (or other stats) still look out of date right after a normal logout

Versions of the Data Collector addon before **v1.4.1** only refreshed their saved snapshot when you *entered* a zone (login, loading screens, `/reloadui`), not when you left one - so a normal logout after playing a while without changing zones could save stale data even though ESO wrote the file. Update to v1.4.1 or later, which also records right before you leave a zone (logout, camping, zoning), closing that gap.

### Today's Pledges shows "no data" next to a dungeon name

Today's Pledges are computed by the Data Collector addon itself (via the LibUndauntedPledges library) and matched against the app's own internal dungeon list (`src/shared/pledgeDungeons.ts`) by ESO zone id. "no data" means the addon reported a zone id the app doesn't recognize yet - usually a brand-new dungeon after a game update, added to the pledge rotation before this app's dungeon list has been updated to match. [Open an issue](https://github.com/Illyriat/WhatShouldIDo/issues) with the dungeon name and it'll get added.

### Today's Pledges section is missing entirely, or shows the wrong realm's dungeons

Pledges are resolved per realm (NA and EU can differ on the same calendar day), scoped to whichever server is currently selected in the Server switcher - switch servers if you're expecting a different realm's rotation. If it's missing for every realm, check that both required addons are installed and up to date (see "No characters found" above) and that you've logged out / `/reloadui`'d since installing LibUndauntedPledges.

### A page or sidebar item just isn't there anymore

Two different things can hide a page, and they behave differently:
- **Settings → Features**: a per-user "declutter" checklist - anyone can hide pages they don't personally use. Turn it back on there anytime; nothing is lost.
- **Developer build flags**: some features ship turned off entirely for a given release (see `CHANGELOG.md`/release notes). If it's not in your Settings → Features list at all, it's this - it'll show up again in a future release, not something you can toggle yourself.

### The app's text is in the wrong language, or some names are still in English

Settings -> Language switches the app's own text between English, French, German, Spanish, Polish and Russian. ESO's own game data - dungeon names, alchemy reagents and effects, enchanting runes, music box names and descriptions - always stays in English by design, whichever language you pick. A language can also be pulled from a specific release while it's being finished, in which case it won't be in the picker.

### An alchemy recipe I've used before gives different effects now

Update 51 reworked alchemy and v0.4.0 of the app follows it: many reagents changed traits, Weapon/Spell Power became **Increase Power**, Weapon/Spell Critical became **Critical**, Maim was removed, and Force, Mending, Vexation, Damage Shield and Heal Absorption were added. Old recipes can genuinely give different results in-game now - search by effect to find the current combination. If the calculator disagrees with what the game actually gives you, [open an issue](https://github.com/Illyriat/WhatShouldIDo/issues) with the reagents and what you got.

### The Music Boxes checklist reset / looks different on another PC

Your collected list is saved with `localStorage`, per device, scoped per account **and** server - it never syncs anywhere. If you use the app on more than one PC, or reset browser/app storage, you'll need to re-tick things there. This is a known limitation, not a bug.

## Platform Issues

Problems with installing, launching, or updating the app itself - not tied to any one page or addon.

### The app can't find my ESO folder / OneDrive moved my Documents

Windows/OneDrive sometimes redirects `Documents` to a synced location the app doesn't check by default. Go to **Settings** and use the folder picker to point it at wherever `Elder Scrolls Online` actually lives - it shows live feedback on how many accounts/characters it finds in whatever folder you pick, so you'll know immediately if you got the right one. The app also re-watches the new folder automatically, so you don't need to restart it afterwards.

### Windows says "Windows protected your PC" / macOS won't open the app

Expected, not a sign anything's broken - these builds aren't code-signed yet. On Windows, click **More info → Run anyway**. On macOS, try to open the app once, then go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to What Should I Do - you only need to do this once. (Right-click → **Open** no longer gets past Gatekeeper on macOS 15 Sequoia and later.)

### The app isn't offering an update

It only checks for updates once, at startup - there's no background polling. Use **Check for Updates** in Settings to force a check without restarting, or just relaunch the app.

**On macOS**, automatic updates may not work at all: the Mac build isn't code-signed, and macOS's updater can refuse to install an unsigned update. If you're stuck on an old version, download the newest `.dmg` from the [latest release](https://github.com/Illyriat/WhatShouldIDo/releases/latest) and install it over the old copy - your settings are kept.

## None of this fixed it

Open an issue on the [issue tracker](https://github.com/Illyriat/WhatShouldIDo/issues) with: what you expected vs. what happened, which version of the app you're running, which version of the What Should I Do - Data Collector addon you have installed (shown in Settings -> Addons), and whether you logged out / `/reloadui`'d after it collected the data you're expecting to see.
