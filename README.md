# Ultrawide Cutscenes Reborn

A Dalamud plugin for FFXIV that **removes the letterboxing bars** shown during cutscenes, so they fill your whole (ultrawide) screen instead of being cropped to a 16:9 letterbox.

> ⚠️ **Heads up:** with the bars gone you may see things you aren't "supposed" to — NPCs popping in at the edges, T-posing actors, or unfinished set pieces just outside the intended frame. That's expected.

## Maintenance

This is a **community-maintained revival** of Maple's *Ultrawide Cutscenes*. The original was written by **Maple** ([MapleHinata](https://github.com/MapleHinata)), who stepped away after leaving the game. This build is **maintained and kept up to date by [Kako5555](https://github.com/kako5555)** — updated for the current Dalamud API so it keeps working across game and Dalamud patches.

It ships under a distinct plugin identity (**Ultrawide Cutscenes Reborn**) so it can be installed independently of the original, which still exists in the official Dalamud repo.

Original discovery credit to **aers**, and the base sample plugin to **goat**.

## Install

1. In-game, open `/xlsettings` → **Experimental**.
2. Under **Custom Plugin Repositories**, add:
   ```
   https://raw.githubusercontent.com/kako5555/Dalamud.FullscreenCutscenes/main/pluginmaster.json
   ```
   Click the **+**, then **Save**.
3. Open `/xlplugins`, search **Ultrawide Cutscenes Reborn**, and install.

Prefer a manual download? Grab `latest.zip` from the [Releases](https://github.com/kako5555/Dalamud.FullscreenCutscenes/releases) page.

## Usage

The plugin is **on by default**. Letterboxing is automatically removed whenever you're watching a cutscene.

- `/pcutscenes` — toggle the plugin on/off
- `/pcutscenes true` — force it on
- `/pcutscenes false` — force it off

Your setting is saved between sessions.

## Building from source

Requires the .NET SDK matching `Dalamud.NET.Sdk/15.0.0` and a working XIVLauncher/Dalamud install.

```bash
cd Dalamud.FullscreenCutscenes
dotnet build -c Release
```

The installable package (`latest.zip`) is written to `Dalamud.FullscreenCutscenes/bin/Release/UltrawideCutscenesReborn/`. For a dev install, add that build-output folder under `/xlsettings` → Experimental → **Dev Plugin Locations**, then enable it in `/xlplugins` → Dev Tools.

## How it works

The game runs an "update letterboxing" routine while a cutscene plays. This plugin hooks that routine and, when a cutscene is active, clears the letterbox flag before the original code runs — leaving the rest of the cutscene logic untouched.

If FFXIV updates and the function signature changes, letterbox removal will stop working and the plugin logs an error (visible in `/xllog`). If you notice that, please [open an issue](https://github.com/kako5555/Dalamud.FullscreenCutscenes/issues).
