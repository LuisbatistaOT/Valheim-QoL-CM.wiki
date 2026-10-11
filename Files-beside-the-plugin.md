# Files beside the plugin

← [Home](Home)

These files sit in `BepInEx\plugins\ValheimQoLCM\`, next to the two DLLs. The plugin creates them. They are not in the repository.

| File | What it holds |
| --- | --- |
| `qol-cm.log` | Every action the Log tab records, including `Log cleared.` The prefix is `yyyy-MM-dd HH:mm:ss` in UTC. Clear log does not truncate this file. |
| `qol-cm-debug.log` | Startup and tab-open detail. Not shown in the panel. |
| `qol-cm-pick-filter.txt` | The applied pick filter and the saved Custom list, on this install. |
| `qol-cm-skill-overwrite.txt` | `on` or `off` for the skill-loss overwrite. The host writes it and sends it to clients that run the plugin. |

The old `qol-cm-skill.txt` percent file from 1.6 is ignored and is not deleted.

## What the debug log records

- At startup, the loaded pick filter (`custom none` when no Custom list is saved) and, on the host, the overwrite state.
- One `Pick filter dropped <prefab>` line per saved name this game lacks.
- On each Pick tab open, a `Pick readout` line with the lit preset, the row count, and the staged count.
- On each Log tab open, a `Log readout` line with the line count and the font name (`Consolas`, `Courier New`, or `panel`).
- On each World tab open, the steps read from the save, and a `World readout` line with the five step names, `Rows 5`, and each mark.
- Each death as `Skill overwrite death kept.` or `Skill overwrite death vanilla.`
- Each Kill enemies: the admin position, radius 1000, how many characters were seen, and how many were killed.

## Config

`BepInEx\config\valheim.qol.cm.cfg` holds the hotkey (`Input` / `TogglePanel`) and the saved Fly choice (`Cheats` / `Fly`). It does not hold the skill-loss percent. That entry was removed when the overwrite replaced it. Jötunn may warn once that the old key is missing. The warning is expected.

A World Apply line in `qol-cm.log` reads `World modifiers: Combat …, Death penalty …, Resources …, Raids …, Portals …. Skill loss overwrite on|off.`
