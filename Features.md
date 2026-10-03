<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="Features">Features</h1>
<p>← <a class="internal-link" href="Valheim QoL CM" data-href="Valheim QoL CM">Valheim QoL CM</a></p>
<p>Version 1.5. You open one panel and click. There is no chat command and no F5 console command to type. The backtick key opens the panel. Each button is the command.</p>
<p>Rebind the key in Valheim's Controls menu, or in BepInEx Configuration Manager (F1), under Valheim QoL CM. The binding is named <strong>Toggle QoL panel</strong>.</p>
<h2 data-heading="Open and close">Open and close</h2>
<p>Join a world as an admin and press <strong>`</strong> (the key left of <code>1</code>).</p>
<ul>
<li>Press <strong>`</strong> again to close. Esc closes it too.</li>
<li>Closing hides the panel. It does not turn modes off, despawn items, undo a tame or a kill, remove an admin, or reset the skill-loss percent.</li>
<li>The action lines along the bottom stay after you close.</li>
<li>The panel waits until your character is in the world. Someone who is not an admin gets nothing when they press the key.</li>
<li>The header reads <code>Valheim QoL - CM</code> and <code>Version 1.5</code>.</li>
</ul>
<p>On a local world the host is the admin. On a server, your Steam ID must already be in that world's <code>adminlist.txt</code>.</p>
<p>A dead character cannot toggle God, Fly, Creative, Free cam, or Ghost, and cannot use Tame or Kill enemies. The console says <code>Character is dead.</code></p>
<h2 data-heading="Player Management">Player Management</h2>
<p>Top left. Connected players are rows. Your row is marked <code>(you)</code>. Click a row to highlight it.</p>

Button | When it works | What it does
-- | -- | --
Bring me to player | Another player is highlighted | Moves you to that player. Console: Moved you to {name}.
Bring player to me | Another player is highlighted | Moves that player to you. Console: Moved {name} to you.
Grant admin | Another player is highlighted, then clicked again | Adds that player's Steam ID to the vanilla admin list


<h2 data-heading="Layout">Layout</h2>
<pre><code>┌ Player Management ┬ Global Cheats ─┐
│                   │ God    Fly     │
│  connected rows   │ Creative Free  │
│  bring / grant    │ Ghost          │
│                   │ Tame  Kill     │
├ Item Spawner ─────┼ Skill loss ────┤
│  filter + rows    │  slider + apply│
│  qty, quality     │                │
├ Console ───────────────────────────┤
└────────────────────────────────────┘
</code></pre><!--EndFragment-->
</body>
</html># Features

← [[[Valheim QoL CM](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Valheim%20QoL%20CM)]]

Version 1.5. You open one panel and click. There is no chat command and no F5 console command to type. The backtick key opens the panel. Each button is the command.

Rebind the key in Valheim's Controls menu, or in BepInEx Configuration Manager (F1), under Valheim QoL CM. The binding is named **Toggle QoL panel**.

## Open and close

Join a world as an admin and press **`** (the key left of `1`).

- Press **`** again to close. Esc closes it too.
- Closing hides the panel. It does not turn modes off, despawn items, undo a tame or a kill, remove an admin, or reset the skill-loss percent.
- The action lines along the bottom stay after you close.
- The panel waits until your character is in the world. Someone who is not an admin gets nothing when they press the key.
- The header reads `Valheim QoL - CM` and `Version 1.5`.

On a local world the host is the admin. On a server, your Steam ID must already be in that world's `adminlist.txt`.

A dead character cannot toggle God, Fly, Creative, Free cam, or Ghost, and cannot use Tame or Kill enemies. The console says `Character is dead.`

## Player Management

Top left. Connected players are rows. Your row is marked `(you)`. Click a row to highlight it.

| Button | When it works | What it does |
| --- | --- | --- |
| Bring me to player | Another player is highlighted | Moves you to that player. Console: `Moved you to {name}.` |
| Bring player to me | Another player is highlighted | Moves that player to you. Console: `Moved {name} to you.` |
| Grant admin | Another player is highlighted, then clicked again | Adds that player's Steam ID to the vanilla admin list |

The three buttons stay gray until another player is selected. Highlighting yourself leaves them gray. The console says `Select another player.` if a request still targets you.

**Grant admin** is a two-click confirm. The first click says `Click Grant admin again to confirm.` The second click writes the Steam ID. If that connection exposes no Steam ID, a text field appears under the button. Type one 17-digit id and confirm again. An id that is already on the list is reported and left as it is. There is no ban button.

## Global Cheats

Top right. These five buttons toggle **your** character. They stay clickable no matter which player or item is selected. Each label shows `On` or `Off`. Turning one off leaves the others alone.

| Button | Vanilla effect |
| --- | --- |
| God | God mode |
| Fly | Debug fly |
| Creative | No placement cost |
| Free cam | Free camera |
| Ghost | Ghost mode, so enemies ignore you |

Under the grid:

| Button | What it does |
| --- | --- |
| Tame | Asks the host to tame creatures the vanilla tame command would tame. The host counts loaded non-player characters that can be tamed, and when that count is above zero it calls the vanilla area tame at your position with radius 20. Console: `Tamed {count}.` or `No tameable animal was nearby.` |
| Kill enemies | Asks the host to kill untamed creatures within 1000 of you. Players, tamed creatures, and creatures that are building pieces stay. Console: `Killed {count}.` or `No enemy was nearby.` |

Tame and Kill enemies do not show On or Off. They run once per click.

## Item Spawner

Bottom left. How the names and the unusable copies were sorted out is [[[Item list investigation](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Item%20list%20investigation)]].

1. Type in the filter. It matches the in-game name, the prefab id, and the localization token.
2. Click a row. Quantity becomes 1 and quality becomes 1. The console repeats that row's name. Spawn stays gray until a row is selected.
3. Set the amount. **−** and **+** step by one. **x10** multiplies by 10. **Max Stack** fills one vanilla stack. Quantity cannot pass 100. Quality cannot pass that item's vanilla maximum.
4. Click **Spawn**.

With nobody else highlighted, the piles appear at your feet. Highlight another player first and they appear at that player's feet. A quantity above the vanilla stack size becomes several piles. Values below 1 or above 100 spawn nothing.

If two usable items share an in-game name, each row also shows its prefab id in parentheses, so two rows that both read Bow stay distinct. Rows you cannot pick up are absent. That is why a bow search no longer lists empty copies that all said Bow.

## Server skill loss

Bottom right. This percent applies to **every** player on the next death. It is not tied to the highlighted row.

The slider sits beside a box that reads `0%` through `100%`. It starts at 5. **Apply skill loss** saves it on the server immediately. The console says `Skill loss is {percent}%.`

- `0` removes no skill level.
- `100` clears skills.
- Gear still drops the vanilla way.

The value is stored in `BepInEx\config\valheim.qol.cm.cfg` under `DeathPenalty` / `SkillLossPercent`. On a server, the server file wins, and joining clients use it. A player who does not have this plugin keeps vanilla skill loss.

## Console

The strip along the bottom appends one line per action. It is the place to read whether a click was accepted. Typical refusals:

| Line | Meaning |
| --- | --- |
| `Admins only.` | You are not an admin for this world |
| `Not connected.` | No live session |
| `Character is dead.` | That control needs a living character |
| `Player is not connected.` | The selected name has left |
| `Select another player.` | Bring or grant was aimed at yourself |
| `Unknown item.` | The prefab did not resolve on the host |
| `Steam ID is not valid.` | The typed id is not 17 digits |
| `Action failed.` | The host threw; the world change was not applied |

## Layout

```
┌ Player Management ┬ Global Cheats ─┐
│                   │ God    Fly     │
│  connected rows   │ Creative Free  │
│  bring / grant    │ Ghost          │
│                   │ Tame  Kill     │
├ Item Spawner ─────┼ Skill loss ────┤
│  filter + rows    │  slider + apply│
│  qty, quality     │                │
├ Console ───────────────────────────┤
└────────────────────────────────────┘
```