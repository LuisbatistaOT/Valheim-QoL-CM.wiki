# BepInEx and Jötunn

← [Technical details](Technical-details)

The plugin loads as a normal BepInEx 5 plugin and refuses to start unless Jötunn is already present. It does not ship either dependency.

```csharp
[BepInPlugin("valheim.qol.cm", "Valheim QoL CM", "2.16")]
[BepInDependency(Jotunn.Main.ModGuid, BepInDependency.DependencyFlags.HardDependency)]
public sealed class Plugin : BaseUnityPlugin
```

`Awake` patches this assembly with Harmony, registers the RPC `QoLPanel`, loads the pick filter, builds the panel, and logs `Valheim QoL CM 2.16 loaded.`

## What BepInEx owns

- **Discovery.** Both DLLs sit in `BepInEx\plugins\ValheimQoLCM\`. BepInEx loads `ValheimQoLCM.dll`. That project references `ValheimQoLCM.Core.dll`, so both files have to be copied.
- **Config file.** `BepInEx\config\valheim.qol.cm.cfg`, from the plugin GUID.
  - `Input` / `TogglePanel` — open and close. Default is numpad +, or Shift and the =/+ key. A saved backtick, Ctrl+Tab, or `Plus` binding is rewritten.
  - `Cheats` / `Fly` — the saved fly choice for this character. A missing value is off. A saved Off writes fly off for a living admin.
- **Logging.** Failures on the host go through Jötunn's logger as well as the status reply. Panel actions also go to `qol-cm.log`. See [Files beside the plugin](Files-beside-the-plugin).

The skill-loss percent is not a config entry. `DeathPenalty` / `SkillLossPercent` belonged to 1.6. Jötunn may warn that the key is missing. The overwrite flag lives in `qol-cm-skill-overwrite.txt`.

References to `BepInEx.dll`, `0Harmony.dll`, and `Jotunn.dll` are compile-time only. The build does not copy them next to the plugin. Valheim's own assemblies are referenced the same way and publicized so the plugin can call non-public game members. The Valheim install stays unchanged except for the two plugin DLLs.

A headless dedicated server still loads the plugin. `GUIManager.IsHeadless()` skips panel construction. The host can still apply world modifiers, spawns, tame, kill, grant, and teleports.

## What Jötunn owns

**Admin check.** `SynchronizationManager.Instance.PlayerIsAdmin` is the local test. The host repeats a stricter check before it mutates the world: the peer is the local host, or the socket host name is on the admin list, or the player id is on the admin list.

**Input.** `InputManager` registers a button named `ToggleQoLPanel` whose shortcut is the config entry above. It stays active inside custom GUI and does not block other inputs. Valheim's Controls menu and BepInEx Configuration Manager (F1) can rebind it. The hint is "QoL panel".

**Panel.** `GUIManager` supplies the wood controls and the front GUI root (`CustomGUIFront`). Jötunn raises `OnCustomGUIAvailable` in the menu scene and again in the world scene, so the view clears its row lists on every build. While the panel is open, `GUIManager.BlockInput(true)` holds game input, the cursor is visible, and Esc closes the panel. Closing sets block-input back to false and leaves gameplay state alone.

**Network.** `NetworkManager.Instance.AddRPC("QoLPanel", ServerReceive, ClientReceive)` is the only channel. The host applies the package. A client understands `teleport` (move the local living character), `status` (record a log line), and `overwrite-state` (the host's skill-loss flag). The host also sends that flag as initial synchronization when a client joins.

## Harmony patches

| Patch | Why |
| --- | --- |
| `ObjectDB.Awake` postfix | Rebuild the item catalog once prefabs and localization exist. See [Item list investigation](Item-list-investigation). |
| `Player.AutoPickup` prefix and finalizer | Mark the magnet-pull scope so the pick filter can act, then clear it. |
| `ItemDrop.CanPickup` prefix | Inside that scope, refuse a prefab that is not on the applied list. Pressing E never enters the scope. |
| `Player.OnDeath` and `Skills.OnDeath` | Count nested death calls so the overwrite only acts during a real death. |
| `Skills.LowerAllSkills` and `Skills.Clear` | While overwrite is on, zero the vanilla loss and restore a level vanilla already changed. |

Gear drop is untouched.

## Authority

Anything that affects another player or the shared world is applied on the host. The sender id `0` means this process is the server. Any other sender must pass the admin check or the reply is `Admins only.` Unknown action names reply `Unknown action.` An exception is logged and the admin sees `Action failed.`

Release builds of the two DLLs are produced with `-p:DebugType=none`. The repository does not commit PDBs.
