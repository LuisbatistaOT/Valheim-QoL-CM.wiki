# Technical details

← [About the panel](Valheim-QoL-CM)

Valheim QoL CM is two .NET assemblies. Gameplay rules live in a library that never mentions Unity or Valheim. The BepInEx plugin is the only part that talks to the game. The panel is a view over those rules.

| Piece | Project | Target | Job |
| --- | --- | --- | --- |
| Rules | `ValheimQoLCM.Core` | .NET Standard 2.0 | Accept or reject an action, name a row, stage world modifiers, stage a pick list, format a log line |
| Plugin | `ValheimQoLCM` | .NET Framework 4.7.2 | BepInEx entry, Jötunn panel, Harmony patches, host-side effects |

Core returns `{ data, error }` through `ActionResult`. A rejected action leaves the previous game state in place. Public Core types carry XML docs. `dotnet test ValheimQoLCM.sln` proves the Core rules.

The plugin project still carries decompiled IL. Its nullable analysis is `annotations` until that source is rewritten. That remainder is backlog DEF-005.

## Where a click goes

1. The admin clicks a button on the panel.
2. Core checks the request (admin, connected player, quantity, Steam ID, dead character, world-modifier names, pick list).
3. Local modes (God, Fly, Creative, Free cam, Ghost) call the local player and are recorded immediately.
4. Host work calls `Plugin.Send`, which writes an action name and its arguments into a `ZPackage`.
5. If this process is the world host, it applies the action immediately. Otherwise it sends the package to the server peer on the Jötunn RPC `QoLPanel`.
6. The host checks that the sender is an admin, applies the vanilla effect, and replies with one status line.
7. `ConsoleManager.Record` stamps the local time, appends `qol-cm.log`, and repaints the Log tab. `SetStatus` does not feed the log.

| Name | Panel control |
| --- | --- |
| `bring-me` | Bring me to player |
| `bring-them` | Bring player to me |
| `spawn` | Spawn |
| `grant` | Grant admin |
| `world` | World Apply, including the skill-loss overwrite |
| `tame` | Tame |
| `kill-enemies` | Kill enemies |
| `teleport` | Host asks one client to move |
| `status` | Reply line for the requesting admin |
| `overwrite-state` | Host tells a client whether skill-loss overwrite is on |

A host that still runs an older plugin answers `Unknown action.` to `world`. World Apply needs this version on the host.

God, Fly, Creative, Free cam, and Ghost do not travel over the RPC. The Pick filter does not either: it is a local Harmony scope around auto-pickup. See [For players](For-players).

## Log buffer

`ActionLog` holds the newest 40 lines of this session, oldest first. A blank message is ignored. The panel line is `[HH:mm:ss] message`. The file keeps its own UTC stamp. Clear log empties the buffer, then records `Log cleared.` It does not truncate the file.

The console text must take its height from the text itself. A fixed preferred height of one line clips every later action (ISS-013).

## Version string

| Spec | Published string |
| --- | --- |
| 001 | `0.001` on the GitHub tag; BepInEx showed `0.1` |
| 002 | `0.2` |
| 003 | `0.3` |
| 004 | `0.4` |
| 005 through 009 | `1.5` through `1.9` |
| 010 | `2.10` |
| 011 through 015 | `2.11` through `2.15` in those specs; this panel reads `2.16` |
| 016 (current) | `2.16` |

The full list is [Version history](Version-history).

## Deeper notes

- [BepInEx and Jötunn](BepInEx-and-Jötunn) — load order, the GUI, admin checks, and host authority
- [Item list investigation](Item-list-investigation) — localization, `m_icons`, and which prefab Spawn creates
