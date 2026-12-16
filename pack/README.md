# NotchDock pack

One file that sets up the whole NotchDock taskbar in [Windhawk](https://windhawk.net/): the notch theme,
the liquid hover and the animated Start orb, with the settings they are meant to run with.

## What you need

- Windows 11 with the taskbar at the bottom of the screen
- Windhawk **2.0 beta 1 or newer** (the import below does not exist in Windhawk 1.x)

## Install

1. Download [`NotchDock.windhawk-backup.json`](NotchDock.windhawk-backup.json).
2. In Windhawk open **Settings**, then **Backup & restore**, and choose **Import...**
3. Pick the downloaded file and choose **Import**.

Windhawk installs and switches on three mods:

| Mod | What it does |
|---|---|
| Windows 11 Taskbar Styler | Draws the two notches, the dots, the app glyphs and the black window previews (the NotchDock theme, as settings) |
| Notch Liquid Hover | Makes the notch a liquid: it swells and ripples, carries the icons, and window previews grow out of it and sink back in |
| Start Orb | Puts the animated orb on the Start button |

## Good to know

- Notch Liquid Hover and Start Orb are built on your PC during the import. If Windhawk says the
  development tools are missing, choose **Install development tools** and import again.
- If you already use Windows 11 Taskbar Styler, the import **replaces its settings**. Export your own
  setup first (same page, **Export...**) if you want to go back.
- 24 apps get their own glyph. Any other app keeps its normal icon.
- Made and tested on Windows 11 Insider build 26300. Other Windows builds are untested.
- The mods installed by the pack do not update themselves; a newer pack replaces them.
- To remove everything, disable or remove the three mods in Windhawk.

## Rights

- The glyphs in `Glyphs/` are frozt's own artwork, all rights reserved. They are here so the pack
  works; the repository's Apache licence does not cover them. App names and logos belong to their owners.
- Windows 11 Taskbar Styler is m417z's mod. The pack does not contain it; it asks Windhawk to install it
  from the catalog.
