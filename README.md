<img src="icon.png" width="96" alt="" align="left">

# InventoryApp

*Called Slothy Inventory Manager until version 26.12.10.*

Windows desktop app for tracking a precious-metals inventory: buys and sells, trades in progress, shipping and P/L.

<br clear="left">

© 2026 Neebu LLC. All rights reserved. This repository only hosts the installer; the source code is not public.

**New here?** Read [how the workflow works](WORKFLOW.md): recording buys and sells from start to finish, and how
they change your inventory, cost and profit. The [user guide](GUIDE.md) covers each page of the app.

**Optional accounts:** the [quick start](GUIDE.md#quick-start) shows how to get a free Gemini AI key (imports any
spreadsheet layout), a free Shippo account (shipping labels) and a Parcel subscription (package tracking).


![The Dashboard](images/dashboard.png)

## Download

Get **`SlothyInventorySetup-<version>.exe`** from the [latest release](../../releases/latest).

## Install

1. Run the installer. The installer isn't code-signed yet, so Windows SmartScreen may say *"Windows protected your
   PC"*. Click **More info → Run anyway**.
2. Choose **Install for me only** (the default, no admin rights needed) or **Install for all users** (asks for admin
   permission, installs to Program Files). Either way you get a Start menu entry and an optional desktop shortcut.
   Each Windows user keeps their own data.

Windows 10/11, 64-bit.

## Updates

The app keeps itself up to date. It checks for a new version at most once a day (or anytime from
**Help → Check for updates…**), shows what's new and asks before doing anything. **Update now** backs up your data,
installs the new version and reopens the app. Every update is signed, and the app installs only updates signed by
the publisher.

Version numbers are `YY.MM.NN`: the year, the month and that month's release number (e.g. 26.12.09). Releases before
26.12.09 used the build date and time.

## Your data

The app keeps everything in `Documents\InventoryApp\inventory.db` on your own PC. Only the bare minimum leaves it, and
only for features you turn on:

- **Package tracking:** tracking numbers, the carrier and a short delivery name go to your tracking service.
- **Shipping labels:** when you buy a label in the app, the ship-from and ship-to addresses and the package size go
  to your label service.
- **AI features:** only when you click them (see the [user guide](GUIDE.md#ai-features)).

Items, prices, notes and usernames never leave your PC.

- **Uninstalling:** Windows Settings → Apps → *InventoryApp*. Your database in Documents is left alone.
- If the app is open, setup and uninstall ask you to close it first.
