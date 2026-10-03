<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="Technical details">Technical details</h1>
<p>← <a class="internal-link" href="Valheim QoL CM" data-href="Valheim QoL CM">Valheim QoL CM</a></p>
<p>Valheim QoL CM is two .NET assemblies. Gameplay rules live in a library that never mentions Unity or Valheim. The BepInEx plugin is the only part that talks to the game.</p>

Piece | Project | Target | Job
-- | -- | -- | --
Rules | ValheimQoLCM.Core | .NET Standard 2.0 | Accept or reject an action, name a row, compute skill loss
Plugin | ValheimQoLCM | .NET Framework 4.7.2 | BepInEx entry, Jötunn panel, Harmony patches, host-side effects


<p>The plugin constant, the panel header, and the docs all use <code>1.5</code>.</p>
<h2 data-heading="Deeper notes">Deeper notes</h2>
<ul>
<li><a class="internal-link" href="BepInEx and Jötunn" data-href="BepInEx and Jötunn">BepInEx and Jötunn</a> — attributes, config, input, GUI, Harmony, and the admin check</li>
<li><a class="internal-link" href="Item list investigation" data-href="Item list investigation">Item list investigation</a> — localization, <code>m_icons</code>, and which prefab Spawn creates</li>
</ul>
<p>Player-facing controls are in <a class="internal-link" href="Features" data-href="Features">Features</a>.</p><!--EndFragment-->
</body>
</html># Technical details

← [[[Valheim QoL CM](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Valheim%20QoL%20CM)]]

Valheim QoL CM is two .NET assemblies. Gameplay rules live in a library that never mentions Unity or Valheim. The BepInEx plugin is the only part that talks to the game.

| Piece | Project | Target | Job |
| --- | --- | --- | --- |
| Rules | `ValheimQoLCM.Core` | .NET Standard 2.0 | Accept or reject an action, name a row, compute skill loss |
| Plugin | `ValheimQoLCM` | .NET Framework 4.7.2 | BepInEx entry, Jötunn panel, Harmony patches, host-side effects |

Core returns `{ data, error }` through `ActionResult`. A rejected action leaves the previous game state in place. Public types carry XML docs, and the Core rules are what `dotnet test` proves.

The panel (`ConsoleView`) is a view. It lists players, items, and modes, then calls the gameplay services. It does not decide who may be teleported, which prefab may spawn, or what percent a death removes.

## Where a click goes

1. The local admin clicks a button.
2. Core checks the request (admin, connected player, quantity, Steam ID, dead character).
3. `Plugin.Send` writes an action name and its arguments into a `ZPackage`.
4. If this process is the world host, it applies the action immediately. Otherwise it sends the package to the server peer on the Jötunn RPC `QoLPanel`.
5. The host checks that the sender is an admin, applies the vanilla effect, and replies with one status line.
6. That line is appended to the panel console. Closing the panel keeps the lines.

Action names on that RPC:

| Name | Panel control |
| --- | --- |
| `bring-me` | Bring me to player |
| `bring-them` | Bring player to me |
| `spawn` | Spawn |
| `grant` | Grant admin |
| `percent` | Apply skill loss |
| `tame` | Tame |
| `kill-enemies` | Kill enemies |
| `teleport` | Host asks one client to move |
| `status` | Reply line for the requesting admin |

God, Fly, Creative, Free cam, and Ghost stay on the local character. They call vanilla mode methods and do not travel over the RPC. Tame, kill, spawn, teleport, grant, and the skill-loss percent are host work, because they change the world or other players.

## Version string

BepInEx reads `[BepInPlugin]` with `System.Version`. Extra zeros disappear: `0.001` displays as `0.1`, and `1.05` would display as `1.5`. Published strings stay free of that padding.

| Spec | Published string |
| --- | --- |
| 001 | `0.001` on the GitHub tag; BepInEx showed `0.1` |
| 002 | `0.2` |
| 003 | `0.3` |
| 004 | `0.4` |
| 005 (current) | `1.5` |

The plugin constant, the panel header, and the docs all use `1.5`.

## Deeper notes

- [[[BepInEx and Jötunn](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/BepInEx%20and%20J%C3%B6tunn)]] — attributes, config, input, GUI, Harmony, and the admin check
- [[[Item list investigation](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Item%20list%20investigation)]] — localization, `m_icons`, and which prefab Spawn creates

Player-facing controls are in [[[Features](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Features)]].