Valheim QoL CM is an in-game admin panel for a group of friends on a Valheim world. An admin presses **backtick** (`` ` ``), then clicks. The panel handles travel, character modes, item spawning, nearby creatures, and how much skill a death removes.

**Version 1.5** is the current release (spec 005). The header reads **Valheim QoL - CM**. **By Alfamud** at the bottom right opens the repository: https://github.com/LuisbatistaOT/Valheim-QoL-CM

The panel is wood-styled and built with Jötunn, on top of BepInEx. Closing it only hides the window. Modes, tamed animals, killed enemies, spawned items, granted admins, the skill-loss percent, and the action log stay as you left them.

## What it does

- Lists connected players and can bring you to one of them, bring one of them to you, or grant that player admin.
- Toggles God, Fly, Creative, Free cam, and Ghost on your own character. Ghost makes enemies ignore you.
- Tames nearby animals the vanilla tame command would tame, and kills untamed creatures within 1000 of you. Players and tamed creatures stay.
- Searches items by their in-game names and spawns a stack you can pick up, at your feet or at another player's feet.
- Sets one skill-loss percent for the whole server. `0` removes no skill on death. `100` clears skills. Gear still drops.

A player who is not an admin gets no panel. On a local world the host is the first admin. On a server, an admin is a Steam ID already listed in that world's `adminlist.txt`. The plugin does not promote anyone by itself.

The plugin has no ban control, no ads, and no online service of its own. It does not download BepInEx or Jötunn.

## What you need

- Valheim
- BepInEx 5.4.23.5 (BepInExPack Valheim)
- Jötunn 2.30.1, already loaded

Copy `ValheimQoLCM.dll` and `ValheimQoLCM.Core.dll` into `Valheim\BepInEx\plugins\ValheimQoLCM\`. A dedicated server uses the same two files in its own plugins folder. Restart the game or the server after copying.

Every machine that should share the skill-loss percent needs the plugin. A player without it keeps vanilla skill loss.

## Contents

- [[[Technical details](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Technical%20details)]] — how the project is split, and where gameplay decisions are made
  - [[[BepInEx and Jötunn](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/BepInEx%20and%20J%C3%B6tunn)]] — load order, the GUI, admin checks, and host authority
  - [[[Item list investigation](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Item%20list%20investigation)]] — real item names, duplicate Bows, and drops you cannot pick up
- [[[Features](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Features)]] — each control, what activates it, and how to use it