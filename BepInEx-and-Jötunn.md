<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="BepInEx and Jötunn">BepInEx and Jötunn</h1>
<p>← <a class="internal-link" href="Technical details" data-href="Technical details">Technical details</a> · <a class="internal-link" href="Valheim QoL CM" data-href="Valheim QoL CM">Valheim QoL CM</a></p>
<p>The plugin loads as a normal BepInEx 5 plugin and refuses to start unless Jötunn is already present. It does not ship either dependency.</p>
<pre><code class="language-csharp">[BepInPlugin("valheim.qol.cm", "Valheim QoL CM", "1.5")]
[BepInDependency(Jotunn.Main.ModGuid, BepInDependency.DependencyFlags.HardDependency)]
public sealed class Plugin : BaseUnityPlugin
</code></pre>
<p><code>Awake</code> does four things:</p>
<ol>
<li>Binds the skill-loss percent with Jötunn's synced config helper.</li>
<li>Runs <code>Harmony.PatchAll</code> on this assembly.</li>
<li>Registers the RPC <code>QoLPanel</code> on <code>NetworkManager</code>.</li>
<li>Asks <code>ConsoleManager</code> to bind the hotkey and build the panel when the game GUI exists.</li>
</ol>
<p>The log line is <code>Valheim QoL CM 1.5 loaded.</code></p>
<h2 data-heading="What BepInEx owns">What BepInEx owns</h2>
<ul>
<li><strong>Discovery.</strong> Both DLLs sit in <code>BepInEx\plugins\ValheimQoLCM\</code>. BepInEx loads <code>ValheimQoLCM.dll</code>. That project references <code>ValheimQoLCM.Core.dll</code>, so both files have to be copied.</li>
<li><strong>Config file.</strong> <code>BepInEx\config\valheim.qol.cm.cfg</code>, from the plugin GUID.
<ul>
<li><code>DeathPenalty</code> / <code>SkillLossPercent</code> — default <code>5</code>, range 0 through 100, synced from the server. The description in the file is the death-penalty rule: 0 removes none, 100 clears skills.</li>
<li><code>Input</code> / <code>TogglePanel</code> — open and close. Default is backtick. An older save that still has Left Ctrl+Tab is rewritten to backtick, because that chord never opened the panel in game.</li>
</ul>
</li>
<li><strong>Logging.</strong> Failures on the host go through Jötunn's logger as well as the status reply.</li>
</ul>
<p>References to <code>BepInEx.dll</code>, <code>0Harmony.dll</code>, and <code>Jotunn.dll</code> are compile-time only. The build does not copy them next to the plugin. Valheim's own assemblies (<code>assembly_valheim</code>, Unity modules) are referenced the same way and publicized so the plugin can call non-public game members. The Valheim install stays unchanged except for the two plugin DLLs.</p>
<p>A headless dedicated server still loads the plugin. <code>GUIManager.IsHeadless()</code> skips panel construction. The host can still apply skill loss, spawns, and the other RPC actions.</p>
<h2 data-heading="What Jötunn owns">What Jötunn owns</h2>
<p>Jötunn is the Valheim mod library this panel is written against. The plugin uses it in five places.</p>
<p><strong>Admin check.</strong> <code>SynchronizationManager.Instance.PlayerIsAdmin</code> is the local "may I open the panel?" test. The host repeats a stricter check before it mutates the world: the peer is the local host, or the socket host name is on the admin list, or the player id is on the admin list.</p>
<p><strong>Input.</strong> <code>InputManager</code> registers a button named <code>ToggleQoLPanel</code> whose shortcut is the config entry above. It stays active inside custom GUI and does not block other inputs. Valheim's Controls menu and BepInEx Configuration Manager (F1) can rebind it. The hint is "QoL panel". The tick also accepts a raw backtick key, so the default still works if the binding lookup misses.</p>
<p><strong>Panel.</strong> <code>GUIManager</code> supplies the wood buttons and the front GUI root (<code>CustomGUIFront</code>). The view waits until that root exists, then builds four modules and a console. While the panel is open, <code>GUIManager.BlockInput(true)</code> holds game input, the cursor is visible, and Esc closes the panel. Closing sets block-input back to false and leaves gameplay state alone.</p>
<p><strong>Network.</strong> <code>NetworkManager.Instance.AddRPC("QoLPanel", ServerReceive, ClientReceive)</code> is the only channel. The host applies the package. A client only understands two replies: <code>teleport</code> (move the local living character) and <code>status</code> (append a console line).</p>
<p><strong>Synced config.</strong> The skill-loss entry is bound as a server-synced config value. Joining clients follow the server file. Apply skill loss writes that entry on the host; the next death reads it. No restart is required.</p>
<h2 data-heading="Harmony patches">Harmony patches</h2>

Patch | Why
-- | --
ObjectDB.Awake postfix | Rebuild the item catalog once prefabs and localization exist. See Item list investigation.
Player.OnDeath and Skills.OnDeath | Count nested death calls so skill loss is only replaced during a real death.
Skills.LowerAllSkills prefix | While a death is in progress, replace the vanilla loss factor with the synced percent divided by 100.


<p>Gear drop is untouched. The factor change is the only death edit.</p>
<h2 data-heading="Authority">Authority</h2>
<p>Anything that affects another player or the shared world is applied on the host. The sender id <code>0</code> means "this process is the server, apply locally." Any other sender must pass the admin check or the reply is <code>Admins only.</code> Unknown action names reply <code>Unknown action.</code> An exception is logged and the admin sees <code>Action failed.</code></p>
<p>God, fly, creative, free cam, and ghost call the local <code>Player</code> or <code>GameCamera</code>. Turning one of them off leaves the others as they were.</p><!--EndFragment-->
</body>
</html># BepInEx and Jötunn

← [[[Technical details](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Technical%20details)]] · [[[Valheim QoL CM](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Valheim%20QoL%20CM)]]

The plugin loads as a normal BepInEx 5 plugin and refuses to start unless Jötunn is already present. It does not ship either dependency.

```csharp
[BepInPlugin("valheim.qol.cm", "Valheim QoL CM", "1.5")]
[BepInDependency(Jotunn.Main.ModGuid, BepInDependency.DependencyFlags.HardDependency)]
public sealed class Plugin : BaseUnityPlugin
```

`Awake` does four things:

1. Binds the skill-loss percent with Jötunn's synced config helper.
2. Runs `Harmony.PatchAll` on this assembly.
3. Registers the RPC `QoLPanel` on `NetworkManager`.
4. Asks `ConsoleManager` to bind the hotkey and build the panel when the game GUI exists.

The log line is `Valheim QoL CM 1.5 loaded.`

## What BepInEx owns

- **Discovery.** Both DLLs sit in `BepInEx\plugins\ValheimQoLCM\`. BepInEx loads `ValheimQoLCM.dll`. That project references `ValheimQoLCM.Core.dll`, so both files have to be copied.
- **Config file.** `BepInEx\config\valheim.qol.cm.cfg`, from the plugin GUID.
  - `DeathPenalty` / `SkillLossPercent` — default `5`, range 0 through 100, synced from the server. The description in the file is the death-penalty rule: 0 removes none, 100 clears skills.
  - `Input` / `TogglePanel` — open and close. Default is backtick. An older save that still has Left Ctrl+Tab is rewritten to backtick, because that chord never opened the panel in game.
- **Logging.** Failures on the host go through Jötunn's logger as well as the status reply.

References to `BepInEx.dll`, `0Harmony.dll`, and `Jotunn.dll` are compile-time only. The build does not copy them next to the plugin. Valheim's own assemblies (`assembly_valheim`, Unity modules) are referenced the same way and publicized so the plugin can call non-public game members. The Valheim install stays unchanged except for the two plugin DLLs.

A headless dedicated server still loads the plugin. `GUIManager.IsHeadless()` skips panel construction. The host can still apply skill loss, spawns, and the other RPC actions.

## What Jötunn owns

Jötunn is the Valheim mod library this panel is written against. The plugin uses it in five places.

**Admin check.** `SynchronizationManager.Instance.PlayerIsAdmin` is the local "may I open the panel?" test. The host repeats a stricter check before it mutates the world: the peer is the local host, or the socket host name is on the admin list, or the player id is on the admin list.

**Input.** `InputManager` registers a button named `ToggleQoLPanel` whose shortcut is the config entry above. It stays active inside custom GUI and does not block other inputs. Valheim's Controls menu and BepInEx Configuration Manager (F1) can rebind it. The hint is "QoL panel". The tick also accepts a raw backtick key, so the default still works if the binding lookup misses.

**Panel.** `GUIManager` supplies the wood buttons and the front GUI root (`CustomGUIFront`). The view waits until that root exists, then builds four modules and a console. While the panel is open, `GUIManager.BlockInput(true)` holds game input, the cursor is visible, and Esc closes the panel. Closing sets block-input back to false and leaves gameplay state alone.

**Network.** `NetworkManager.Instance.AddRPC("QoLPanel", ServerReceive, ClientReceive)` is the only channel. The host applies the package. A client only understands two replies: `teleport` (move the local living character) and `status` (append a console line).

**Synced config.** The skill-loss entry is bound as a server-synced config value. Joining clients follow the server file. Apply skill loss writes that entry on the host; the next death reads it. No restart is required.

## Harmony patches

| Patch | Why |
| --- | --- |
| `ObjectDB.Awake` postfix | Rebuild the item catalog once prefabs and localization exist. See [[[Item list investigation](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Item%20list%20investigation)]]. |
| `Player.OnDeath` and `Skills.OnDeath` | Count nested death calls so skill loss is only replaced during a real death. |
| `Skills.LowerAllSkills` prefix | While a death is in progress, replace the vanilla loss factor with the synced percent divided by 100. |

Gear drop is untouched. The factor change is the only death edit.

## Authority

Anything that affects another player or the shared world is applied on the host. The sender id `0` means "this process is the server, apply locally." Any other sender must pass the admin check or the reply is `Admins only.` Unknown action names reply `Unknown action.` An exception is logged and the admin sees `Action failed.`

God, fly, creative, free cam, and ghost call the local `Player` or `GameCamera`. Turning one of them off leaves the others as they were.