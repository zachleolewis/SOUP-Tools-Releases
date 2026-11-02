<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-white.svg">
  <img src="assets/logo-dark.svg" alt="SOUP Tools logo" width="120">
</picture>

# SOUP Tools

**Soup's Official Utility for Postmatch** - a free Windows app for VALORANT players, teams and coaches.<br>
Save every scrim, keep a library of replays, share them, and watch them back in 3D.

[![Latest release](https://img.shields.io/github/v/release/zachleolewis/SOUP-Tools-Releases?label=latest&color=4ec98a)](https://github.com/zachleolewis/SOUP-Tools-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/zachleolewis/SOUP-Tools-Releases/total?color=4ec98a)](https://github.com/zachleolewis/SOUP-Tools-Releases/releases)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)
![Free](https://img.shields.io/badge/price-free-4ec98a)

### [Download for Windows](https://github.com/zachleolewis/SOUP-Tools-Releases/releases/latest)

[Website](https://zachleolewis.github.io/soup-tools/) ·
[Extensions](#extensions) ·
[Report a bug](#help-and-bug-reports) ·
[Privacy](https://zachleolewis.github.io/soup-tools/privacy.html)

</div>

---

## What SOUP does

| Feature | What you get |
|---|---|
| **Auto-save matches** | Finished games are saved to your Library automatically while SOUP is open, including custom lobbies with match history hidden. The Live Watcher shows agent select, in game and "saved". |
| **Replay Library** | Your matches and `.vrf` replays in folders, with pinning, multi-select, search and import of files or whole folders. |
| **View in Client** | Load any saved replay into your own VALORANT client to watch it there. SOUP keeps a backup and restores it, even after a crash. |
| **3D Replays** | Watch a replay in 3D from any angle, with the real maps, agents, weapons, abilities and sounds, a kill feed and the watched player's keys. |
| **Share** | Send a replay or a whole folder as a link that expires in 72 hours. No account needed. |
| **Custom games** | See every change to a custom lobby's settings, and as host change them and announce them in party chat. |
| **Profiles** *(2.3.0)* | A personal setup and one per team: each with its own modules, settings, library folder, theme and logo. Switch in about a second. |
| **Extensions** *(2.3.0)* | Add tabs, tools and automations written by the community, or write your own. [More below](#extensions). |

All regions are supported (NA, LATAM, BR, EU, AP, KR, PBE). SOUP updates itself: when a new version is out you get a prompt with
the patch notes and install it in one click.

## Install

1. Download `SOUP_x.y.z_x64-setup.exe` from the [latest release](https://github.com/zachleolewis/SOUP-Tools-Releases/releases/latest).
2. Run it. It installs for your Windows user only, no administrator rights needed.
3. Start SOUP, pick your region, and keep the Riot Client open. SOUP connects by itself.

**Requirements:** Windows 10 or 11 (64-bit) and the Riot Client. 3D Replays download each game patch's 3D files once, 3 to 30
GB per patch, from Riot's servers or your own VALORANT install.

Windows SmartScreen may warn that the installer is from an unknown publisher (it is not code-signed yet): choose
**More info > Run anyway**. Every release is built by GitHub Actions from the source and signed for SOUP's updater.

## Extensions

> Extensions arrive in **SOUP 2.3.0**. Until it is released, the links below are for people who want to read ahead or start building.

Extensions are add-ons for SOUP, in the spirit of Obsidian plugins: anyone can write one and share it on GitHub.

- **Find extensions:** Settings > Extensions > **Browse** shows the approved
  [**community list**](https://github.com/zachleolewis/SOUP-Tools-Community-Extensions). You can also install any extension from a
  GitHub repository, a zip or a folder.
- **Write your own:** everything you need is in
  [**SOUP-Tools-Extensions**](https://github.com/zachleolewis/SOUP-Tools-Extensions): guides, typings, a starter template and four
  working examples.
- **Get it listed:** open a pull request to the
  [community list](https://github.com/zachleolewis/SOUP-Tools-Community-Extensions#how-to-get-listed).

### Official extensions

| Extension | What it does |
|---|---|
| [**Drive Sync**](https://github.com/zachleolewis/SOUP-Tools-Drive-Sync-Extension) | Back up your Library and settings to **your own Google Drive** and restore them on any PC. Sign in with Google; it sees only the files it creates. |

**Be careful what you install.** An extension runs with the same access as SOUP, including your Riot account and your files.
Being on the community list means it was reviewed for listing, not that it is guaranteed safe. That is why extensions start
switched off (Restricted mode) and every install shows a warning. Read the source before you install.

## Fair play and privacy

SOUP is built to stay on the right side of Riot's rules:

- It only **reads**: your own match history and replays, through the Riot Client on your PC and Riot's official services.
- **No overlay, no memory reading, no input automation.** 3D downloads, processing and the 3D window wait until your match ends.
- **No accounts, no servers, no analytics.** Your data stays on your PC unless you share it or back it up yourself.

Full details: [privacy policy](https://zachleolewis.github.io/soup-tools/privacy.html) ·
[terms](https://zachleolewis.github.io/soup-tools/terms.html).

## Help and bug reports

- **Report a bug from inside SOUP:** Settings > **Report a Bug**. It copies a summary, builds a diagnostics zip (player ids and
  sign-in tokens removed) and opens a prefilled [issue here](https://github.com/zachleolewis/SOUP-Tools-Releases/issues). Paste
  with Ctrl+V and attach the zip.
- **Questions or ideas:** Discord **soup0330** or X **[@soupzachary](https://x.com/soupzachary)**.

## Patch notes

Each [release](https://github.com/zachleolewis/SOUP-Tools-Releases/releases) lists what changed, and SOUP shows the same notes
in Settings > Patch Notes.

---

<sub>This repository holds SOUP Tools' installers and update feed. SOUP Tools is free. It is not endorsed by Riot Games and does
not reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties.
Riot Games and VALORANT are trademarks or registered trademarks of Riot Games, Inc.</sub>
