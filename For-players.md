# For players

← [Opening the panel](Opening-the-panel)

Every player with the plugin gets the **Pick** tab, the clock under the minimap, and Search on a crafting station. A player who is not an admin sees the Pick tab alone. Admins see it as one of the six tabs. The clock and the search do not turn on Creative.

Auto-pickup takes only the items in the table. Pressing E on a drop still picks it up. The filter is on this install. It is not a world setting, and it does not change what another player picks up.

## Presets

| Button | What it stages |
| --- | --- |
| Woodcutting | That activity's wood resources |
| Mining | That activity's ore and stone resources |
| Farming | That activity's crop resources |
| Custom | The last list you applied that was not a preset |
| Pick all | Turns the filter off. Auto-pickup takes anything, as vanilla does. |

The lit button is the list in the table. On open it shows the filter in force, so after a relog or in a new world it reads what you last applied. A fresh install lights Pick all.

## Changing the list

1. Type in the search field. Up to eight matches appear. An exact name ranks ahead of a name that only contains the text.
2. Click a match to add it. Each row has **Remove**.
3. Click **Apply pick filter**.

Apply lights when the table differs from the filter in force. An empty table cannot be applied; add an item or choose Pick all. Leaving the tab or closing the panel discards changes you have not applied.

Names this game does not have are dropped from a saved list and written to `qol-cm-debug.log`. The applied list is `qol-cm-pick-filter.txt` beside the plugin. See [Files beside the plugin](Files-beside-the-plugin).

## Clock

A sun or moon sits directly under the minimap, whether or not the panel is open. The sun shows while the game counts day, and the moon while it counts night. The time beside the icon, such as `14:05`, is the in-game time of day. Sunrise reads `06:00` and sunset reads `18:00`. Sleep, a time skip, and a different day length follow the game. A dark biome at noon stays on the sun. The clock does not change the time, and it is not written to the Log.

## Craft search

On a crafting or preparation station, a magnifier sits just left of the Craft tab. Click it and a text box opens to the right of the tabs. The list narrows to that station's recipes whose names contain the text. Matching ignores case. An empty box shows that station's full list again. While the box has focus, game keys such as `E` do not close the window. Closing the window, Enter, clicking a recipe, or Craft clears the term. The search cannot add a recipe the station did not already offer. A player without the plugin sees the vanilla station.
