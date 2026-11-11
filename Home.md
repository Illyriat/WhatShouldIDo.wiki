# What Should I Do

A desktop companion for The Elder Scrolls Online that tells you what to do today across every character on every account, for every server. It reads your local ESO SavedVariables files - no manual entry, no account linking.

Current release: **v0.4.0** - see the [Releases page](https://github.com/Illyriat/WhatShouldIDo/releases) to download, and the [CHANGELOG](https://github.com/Illyriat/WhatShouldIDo/blob/main/CHANGELOG.md) for what changed.

## Pages

- [Getting Started](Getting-Started) - download the app, install the Data Collector addon and LibUndauntedPledges, and get your first characters showing up
- [Features](Features) - what each page in the app does
- [Troubleshooting](Troubleshooting) - fixes for common issues (missing data, addon setup, OneDrive redirects, update checks, etc.)

## The short version

1. Download and install the app for [Windows, macOS (Apple Silicon) or Linux](https://github.com/Illyriat/WhatShouldIDo/releases/latest).
2. Open **Settings -> Addons** and click **Install** for the **What Should I Do - Data Collector** addon - it ships inside the app.
3. Download **[LibUndauntedPledges](https://www.esoui.com/downloads/info3946-LibUndauntedPledges.html)** from ESOUI (a separate, third-party library the Data Collector needs).
4. Restart ESO (or `/reloadui`), then log into each character once and log out.

ESO only writes SavedVariables to disk on logout or `/reloadui`, so do one of those before checking the app for the latest state.

## Getting help

Check [Troubleshooting](Troubleshooting) first. If that doesn't fix it, open an issue on the [issue tracker](https://github.com/Illyriat/WhatShouldIDo/issues).

If you'd like to support the project, there's a link in the app's sidebar and in Settings -> About ([ko-fi.com/illyriat](https://ko-fi.com/illyriat)).
