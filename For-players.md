# For players

← [Opening the panel](Opening-the-panel)

Every player with the plugin gets the **Pick** tab. A player who is not an admin sees that tab alone. Admins see it as one of the six tabs.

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
