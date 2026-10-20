# For admins

← [Opening the panel](Opening-the-panel)

Admins see six tabs. The panel opens on Cheats. Actions land on the [Log](#log) tab. A player who is not an admin never sees these tabs. They see [Pick](For-players) alone.

A dead character cannot toggle Ghost, and cannot use Tame or Kill enemies. The log says `Character is dead.`

## Cheats

God and Fly are one centered row. Creative and Free cam are the next. Ghost is the same size, centered under them. Tame and Kill enemies match the two columns. Each mode button toggles **your** character and shows On or Off. Turning one off leaves the others alone.

| Button | What it does |
| --- | --- |
| God | Vanilla god mode |
| Fly | Vanilla debug fly. The plugin remembers this for the next session. A missing value or a saved Off stays off, and a leftover fly flag is cleared for an admin. A player who is not an admin does not have fly turned on by the plugin. |
| Creative | Vanilla no placement cost |
| Free cam | Vanilla free camera |
| Ghost | Vanilla ghost mode, so enemies ignore you |

| Button | What it does |
| --- | --- |
| Tame | Asks the host to tame creatures the vanilla tame command would tame. The log reports how many. |
| Kill enemies | Asks the host to kill untamed enemies within 1000 of you. The host claims the creature when it does not already own it, applies the vanilla lethal hit, and sets health to zero if the creature is still up. Players, tamed creatures, and creatures that are building pieces stay. The log reports how many are no longer standing. |

These five modes stay on the local character. Tame and Kill enemies run on the host.

## World

A row of presets, then five stepped rows. Each row is a caption, a slider, and the step name.

| Preset | Combat | Death penalty | Resources | Raids | Portals |
| --- | --- | --- | --- | --- | --- |
| Normal | Normal | Normal | Normal | Normal | Normal |
| Casual | Very easy | Casual | More | None | Casual |
| Easy | Easy | Normal | Normal | Less | Normal |
| Hard | Hard | Normal | Normal | More | Normal |
| Hardcore | Very hard | Hardcore | Normal | More | Hard |

| Modifier | Steps, left to right |
| --- | --- |
| Combat | Very easy, Easy, Normal, Hard, Very hard |
| Death penalty | Casual, Very easy, Easy, Normal, Hard, Hardcore |
| Resources | Much less, Less, Normal, More, Much more, Most |
| Raids | None, Much less, Less, Normal, More, Much more |
| Portals | Casual, Normal, Hard, Very hard |

When the tab opens, the marks show the world save. A preset moves all five. Dragging one slider keeps the other four and shows **Custom**. **Apply** stays gray while the staged steps match the world. Leaving the tab or closing the panel discards staged changes.

**Overwrite Skill loss to 0%** is staged with the steps. Click it, then Apply. While it is applied, a death removes no skill level, including on Hardcore. The death penalty still decides what happens to items. A preset or a slider turns the staged overwrite off; click it again before Apply to keep it.

Apply writes the matching global keys into the world save and sends them to every peer. Choosing Normal clears that family's keys. Apply does not touch `passivemobs`, `nobuildcost`, `nomap`, `playerevents`, or `fire`.

The host stores `on` or `off` in `qol-cm-skill-overwrite.txt` beside the plugin. Clients that run the plugin receive it. The old percent slider is gone.

## Spawn

Rows use in-game item names. The filter matches those names. A row is listed only when that prefab is the one Spawn creates and its icon list has at least one icon. Shared names also show the prefab. How that rule was found is [Item list investigation](Item-list-investigation).

The same list includes creatures. A creature is a prefab with a character and no item drop. The player prefab is not listed. The filter matches those names too. If two listed rows share an in-game name, each row also shows its prefab name.

Quantity is `-`, the number, `+`, `x10`, and Max Stack. Quality is the next row for an item. Choosing a creature hides Quality and shows Stars, 0, 1, or 2. Spawn stays gray until a row is clicked. Choosing an item sets quantity and quality to 1. Choosing a creature sets quantity to 1 and stars to 0. `x10` multiplies by 10, capped at 100. Max Stack uses the vanilla stack size for an item, capped at 100, and sets a creature count to 100. Values outside 1 through 100 do not spawn. Quality cannot pass the item's vanilla maximum. A star outside 0, 1, or 2 spawns nothing. Creatures spawn wild. The log line names the creature and the count.

The Spawn tab shows `At:` and a button for you and for each other connected player. Items and creatures spawn at that player's feet. The default is you. Bring me to player and Bring player to me put `At` back on you. Highlighting a player on the Players tab does not move the spawn. Invalid quantity, invalid quality, invalid star, and the selected player show on the Spawn or Players tab, not in the Log.

## Players

Connected players are rows. Your row is marked `(you)`. Click a row to highlight it.

| Button | When it works | What it does |
| --- | --- | --- |
| Bring me to player | Another player is highlighted | Moves you to that player |
| Bring player to me | Another player is highlighted | Moves that player to you |
| Grant admin | Another player is highlighted, then clicked again | Adds that player's Steam ID to the vanilla admin list |

The three stay gray until another player is selected. Highlighting yourself leaves them gray.

Grant admin is a two-click confirm. If that connection exposes no Steam ID, a text field appears. Type one 17-digit ID and confirm again. An ID already on the list is reported and left as it is. There is no ban button.

## Log

A black box, a thin light-grey edge, white monospace text. One action is one line: `[HH:mm:ss] message`, local time, 24-hour.

Recorded: God, Fly, Creative, Free cam, Ghost, Tame, Kill enemies, Bring me to player, Bring player to me, Spawn, Grant admin, World Apply, Apply pick filter, and Clear log. A failed action records its error. A host reply is recorded too.

Not recorded: tab clicks, the credit link, selecting a player or an item, a bad quantity or quality, and the Pick tab's own status line.

**Clear log** empties the box and writes `Log cleared.` as the new first line. It does not delete `qol-cm.log`. Closing the panel keeps the lines. Restarting the game clears the box. The box holds the newest 40 lines of this session.

The file beside the plugin keeps the full history. Its stamp is UTC. The panel stamp is local. See [Files beside the plugin](Files-beside-the-plugin).
