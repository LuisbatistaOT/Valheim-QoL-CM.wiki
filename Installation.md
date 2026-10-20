# Installation

← [Home](Home)

Version 2.16 needs Valheim, BepInEx 5.4.23.5 (BepInExPack Valheim), and Jötunn 2.30.1 already loaded. This plugin does not download either dependency.

## Files to copy

From [release/ValheimQoLCM](https://github.com/LuisbatistaOT/Valheim-QoL-CM/tree/master/release/ValheimQoLCM) in the repository:

- `ValheimQoLCM.dll`
- `ValheimQoLCM.Core.dll`

Copy both into:

`Valheim\BepInEx\plugins\ValheimQoLCM\`

BepInEx loads `ValheimQoLCM.dll`. That assembly needs `ValheimQoLCM.Core.dll` beside it. Leave the rest of the Valheim install unchanged. Restart the game after copying.

A dedicated server uses the same two files in that server's `BepInEx\plugins\ValheimQoLCM\` folder. Restart the server after copying. A headless server still applies host actions. It does not build the panel.

## Who needs the plugin

| Effect | Who needs the DLL |
| --- | --- |
| World modifiers (Combat, Death penalty, Resources, Raids, Portals) | The host. Every player receives the keys, with or without the plugin. |
| Skill-loss overwrite | The host, and each client that should keep skills on death. A client without the plugin follows the world's death penalty for skills. |
| Pick filter | Each player who wants filtered auto-pickup. The list is stored on that install. |
| Cheats, Spawn, Players, Log | The admin's install. The host applies Spawn, Tame, Kill enemies, teleports, Grant admin, and World Apply. |
| Clock and crafting search | Each player who should see them. A player without the plugin sees neither. |

## First admin

On a local world, the host is the admin. On a server, an admin is a Steam ID already listed in that world's `adminlist.txt`. The plugin does not promote anyone by itself. An admin can add another connected player from the Players tab.

Next: [Opening the panel](Opening-the-panel).
