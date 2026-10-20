# Version history

← [Home](Home)

**2.16** is the current version. The panel header, BepInEx, and the two release DLLs use that string. Specs 011 through 015 keep `2.11` through `2.15` in their own specs; they landed in this same panel. Specs 005 through 009 keep `1.N`. Specs 001 through 004 keep `0.001`, `0.2`, `0.3`, and `0.4`. BepInEx parses versions with `System.Version`, so a padded string such as `0.002` would display as `0.2`.

## 2.16

Specs 011 through 016. Manual play passed 2026-10-20.

- Kill enemies claims the creature, applies the vanilla lethal hit, and sets health to zero if the creature is still standing. The count includes a creature only when it is no longer standing. Players, tamed creatures, and piece-characters stay.
- A saved Fly Off stays off, including a leftover fly flag from an earlier session. A player who is not an admin does not get fly turned on at login.
- Spawn uses the number in the quantity box, from 1 to 100, and saves each stack. `At` on the Spawn tab names who receives it. It starts as you. Bring me to player and Bring player to me put `At` back on you. Spawn and Players show their own status lines.
- The Spawn list includes creatures: a prefab with a character, no item drop, and not the player. Choosing a creature replaces Quality with Stars, 0, 1, or 2. Spawn creates that many wild creatures.
- A sun or moon sits under the minimap for every player with the plugin. The time beside it is the in-game time of day. Sunrise reads `06:00` and sunset reads `18:00`. Sleep and a time skip follow the game. The clock is not written to the Log.
- On a crafting station, a magnifier sits just left of the Craft tab. The list narrows to that station's recipes. Typing in the box does not trigger game keys such as `E`. Closing the window, Enter, clicking a recipe, or Craft clears the term. The search cannot add a recipe the station did not already offer.

## 2.10

Spec 010. The Log tab and the Cheats alignment.

- The Log tab records actions taken from the panel: mode toggles, Tame, Kill enemies, the two teleports, Spawn, Grant admin, World Apply, Apply pick filter, and Clear log, plus their failures. Selecting a row or typing a bad quantity is not recorded.
- Each line reads `[HH:mm:ss] message` in white monospace on a black box. Clear log empties the panel and leaves the file.
- `qol-cm.log` keeps every recorded action. The panel starts empty each session.
- Cheats buttons share one size and one gap. The pairs are centered, Ghost is centered under them, and Tame and Kill enemies sit under the two columns.

## 1.9

Spec 009. The Pick tab, open to every player.

- Auto-pickup takes only the listed items. Pressing E still picks up anything.
- Presets Woodcutting, Mining, Farming, Custom, and Pick all. The lit button shows the filter in force, including after relog.
- A search field adds items. Each row has Remove. Apply writes `qol-cm-pick-filter.txt`.
- Admins see six tabs.

## 1.8

Spec 008. Tabs and the World tab.

- The panel became tabs: Cheats, World, Spawn, Players, and Log.
- World sets Combat, Death penalty, Resources, Raids, and Portals from presets or stepped sliders. Apply writes the world save.
- `Overwrite Skill loss to 0%` replaces the percent slider. While it is applied, a death removes no skill level, including on Hardcore.

## 1.7

Spec 007.

- Fly is saved by the plugin, so a later session does not start with vanilla fly still on.
- The panel hides even when a tab switch throws, and the hotkey closes it whenever it is visible.

## 1.6

Spec 006. No new buttons.

- The hotkey became numpad +, or Shift and the =/+ key. A saved backtick, Ctrl+Tab, or dead `Plus` binding is rewritten.
- Apply skill loss at 0% stayed 0% after relog. Spec 008 later replaced that percent with the overwrite flag.
- Kill enemies reports a miss, and the debug log records position, radius, seen, and killed.

## 1.5

Spec 005. Ghost, Tame, and Kill enemies.

- Ghost toggles vanilla ghost mode. Tame and Kill enemies ask the host, and the console reports how many.
- A dead character cannot use those three controls.

## 0.4

Spec 004. The item list only offers drops a player can pick up. Choosing a row sets the quantity to 1. See [Item list investigation](Item-list-investigation).

## 0.3

Spec 003. Four wood modules. The item list shows in-game names. With nobody else highlighted, Spawn drops items at your feet.

## 0.2

Spec 002. Layout only: a player table, an item table, and a bottom action console.

## 0.1

Published on GitHub as tag `0.001`. BepInEx listed that build as `0.1` because of the extra zero. Spec 001: god, fly, creative, free cam, teleport, item spawn, skill-loss percent, and grant admin.
