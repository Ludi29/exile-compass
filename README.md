# Exile Compass

A Path of Exile 2 campaign overlay for Windows. It follows you from zone to zone, ticks off finished quest steps by itself, and shows which rewards are worth the detour: passive points, resistances, Spirit, life, charm slots.

This repository holds **installers only**: the installed app checks here for new versions and updates itself.

## Install

1. Open [Releases](../../releases/latest) and download `ExileCompass-Setup-<version>.exe`.
2. Run it. Windows may show a SmartScreen warning because the installer isn't code-signed: click **More info → Run anyway**.
3. The app starts in the tray and finds Path of Exile 2 by itself (Steam, standalone or Epic, any drive).

## Before you play

- Play in **Windowed Fullscreen** (Options → Graphics). Overlays can't draw over exclusive fullscreen.
- The game client must be in **English**: the app reads the game's English log lines and on-screen text.
- Made for 1080p and 1440p screens; the guide sizes itself to your screen. **−/+** in its header change the text size.

## Using it

- **F2** opens / closes the full guide. **Ctrl+Alt+B** hides everything. Keys can be changed in Settings.
- The overlay only shows while you're in a map with the game in front: it hides when you alt-tab and at the login and character select screens.
- Steps tick themselves. The app reads:
  - the game's log: zones, NPC and boss dialogue, quest rewards;
  - the screen: boss life bars, item names when they drop, chests, shrines and waypoints when you open them, and the game's quest list when a quest is finished.
  The screen is read on your own PC only; nothing is sent anywhere.
- Quests where you pick something up and bring it to someone (Una's Lute, the Smithing Tools…) have two lines: the first ticks when you have it, the second when it's handed in. While you're in that town, the top line reminds you what to hand in.
- Each character has its own progress. When you log in, the guide works out which character you're playing and loads theirs; a new character shows as "New character" until its first level-up.
- Click a line to tick or untick it yourself. A few steps the game gives no sign of are marked **Tick yourself**.
- The panel is see-through so it doesn't hide fights. Settings → *Side panel background* adds a background if you prefer one.

## Updates

The app checks this page shortly after it starts and every few hours. New versions download in the background and install the next time you quit the app, or right away with **Restart to update** in the tray menu. **Check for updates** in the tray menu checks on demand.
