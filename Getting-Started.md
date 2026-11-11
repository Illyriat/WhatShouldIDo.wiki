# Getting Started

## 1. Download the app

Grab the newest build from the [latest release](https://github.com/Illyriat/WhatShouldIDo/releases/latest):

| Platform | File |
|---|---|
| Windows | `WhatShouldIDo-Setup.exe` |
| macOS (Apple Silicon / M-series only) | `WhatShouldIDo-arm64.dmg` |
| Linux | `WhatShouldIDo.AppImage` (a `.deb` is also on the release page) |

None of these builds are code-signed yet, so the first launch shows a warning. That's expected, not a sign anything's wrong:
- **Windows** - "Windows protected your PC": click **More info -> Run anyway**.
- **macOS** - Gatekeeper says the app can't be opened or can't be checked for malware. Try to open it once and dismiss the warning, then go to **System Settings -> Privacy & Security**, scroll down and click **Open Anyway** next to What Should I Do. You only need to do this once. (The old right-click -> **Open** trick no longer works on macOS 15 Sequoia and later.)

## 2. Install the addons

The app needs two ESO addons. Both must be installed and enabled in the game's Add-Ons menu.

| Addon | Where it comes from | Used for |
|---|---|---|
| **What Should I Do - Data Collector** | Bundled with the app | Everything the app shows: characters and servers, dungeon quest completion (including solo dungeons and arenas), the Undaunted Pledge rotation, riding training, Alliance Rank, Campaign Tiers, Champion Points and the Wealth Tracker |
| **[LibUndauntedPledges](https://www.esoui.com/downloads/info3946-LibUndauntedPledges.html)** | ESOUI (separate download) | A small third-party library the Data Collector needs to work out the pledge rotation. It is not bundled |

### Installing the Data Collector

1. Open **Settings -> Addons**.
2. Click **Install** on the Data Collector row.

The app copies the addon into the `AddOns` folder of every ESO profile it finds under `Documents\Elder Scrolls Online` (`live`, `liveeu`, `pts`, ...). That click is the only way it's ever added to a profile - the app never installs it silently.

If the app can't find your ESO folder (for example OneDrive moved your Documents), point it at the right place with the folder picker in Settings first. See [Troubleshooting](Troubleshooting).

### Installing LibUndauntedPledges

Download it from [ESOUI](https://www.esoui.com/downloads/info3946-LibUndauntedPledges.html) and install it the usual way (into `AddOns\LibUndauntedPledges`). The Settings -> Addons row shows whether it's detected and links to the download if it's missing or too old. Without it the Data Collector won't load at all.

### What the Settings -> Addons badges mean

| Badge | Meaning |
|---|---|
| **installed (vX.Y.Z)** | Good to go |
| **vX installed · vY available** | A newer Data Collector is bundled with the app - click **Update** |
| **not installed** | Click **Install** (Data Collector) or download it from ESOUI (LibUndauntedPledges) |
| **vX · too old** | LibUndauntedPledges is older than the Data Collector needs - update it from ESOUI |

## 3. Record your characters

1. Restart ESO (or type `/reloadui` in-game) so it loads the addons.
2. Log into **each character** at least once with the addons active.
3. Log out (or `/reloadui`). ESO only writes SavedVariables to disk on logout or `/reloadui` - never while you're playing.

The app watches for the file to change and refreshes itself within a couple of seconds. If it doesn't, use **Refresh** in Settings.

## Keeping things up to date

- **The app** checks for updates once at startup (there's no background polling) and downloads them in the background, then prompts you to restart. **Check for Updates** in Settings forces a check.
  - **On macOS, automatic updates may not work.** The Mac build isn't code-signed, and macOS's updater can refuse to install an unsigned update. If the app doesn't update itself, download the newest `.dmg` from the [latest release](https://github.com/Illyriat/WhatShouldIDo/releases/latest) and install it over the old copy - your settings are kept.
- **The Data Collector** travels inside the app installer. On each launch the app updates an already-installed Data Collector to the bundled version. It never downgrades a newer install, and never installs into a profile you didn't install to. Restart ESO (or `/reloadui`) after an update so the game loads it.
- **LibUndauntedPledges** is never touched by the app - update it from ESOUI yourself.

## Multiple accounts and servers

Every page has an **Account** and **Server** switcher, so multi-account and NA/EU players only see the characters relevant to what they've selected. The Undaunted Pledge rotation and Champion Points are resolved per server, so switch servers if you're expecting a different realm's data.

Next: [Features](Features) - what each page does.
