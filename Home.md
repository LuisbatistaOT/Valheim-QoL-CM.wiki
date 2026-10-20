# Valheim QoL CM

This wiki is the manual for version **2.16**. The [repository README](https://github.com/LuisbatistaOT/Valheim-QoL-CM) is the short introduction: what the panel is, who it is for, and how to install it. Pages here go further.

Use the sidebar to move between pages. Each page covers one topic and links to the next place you are likely to need.

## Who it is for

- A player who wants auto-pickup limited to wood, ore, crops, or a list of their own.
- An admin who runs a local world or a server and wants modes, world modifiers, spawning, and player tools in one panel.
- Someone changing the code, who needs to know where a click is decided.

## Start here

| If you want to | Read |
| --- | --- |
| Install the two DLLs | [Installation](Installation) |
| Open the panel and tell admins from other players | [Opening the panel](Opening-the-panel) |
| Use Cheats, World, Spawn, Players, or Log | [For admins](For-admins) |
| Use the Pick tab, the clock, or crafting search | [For players](For-players) |
| Know what the files next to the plugin mean | [Files beside the plugin](Files-beside-the-plugin) |
| See what each version changed | [Version history](Version-history) |
| See how the code is split | [Technical details](Technical-details) |

## What version 2 changed

Version 2 is the tabbed panel. **2.16** is the current build.

- The panel is one wood window with tabs, not the old four-module screen.
- Admins get Cheats, World, Spawn, Players, Pick, and Log. Other players get Pick alone.
- World modifiers and the skill-loss overwrite are applied to the world save. The percent slider is gone.
- The Log tab is a console of actions, stamped with the local time.
- Spawn can create wild creatures, with a star of 0, 1, or 2, at the player named by `At`.
- A sun or moon under the minimap shows the in-game time of day.
- A magnifier on the Craft window filters the recipes that station already shows.
- The hotkey is numpad **+**, or **Shift** and the **=/+** key. Backtick no longer opens the panel unless someone binds it again.

The 1.5 pages that described backtick, a skill-loss slider, and one screen are kept only as history. [Version history](Version-history) lists them.
