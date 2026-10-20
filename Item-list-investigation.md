# Item list investigation

← [Technical details](Technical-details)

The item spawner has to show the name a player recognizes, and it has to spawn a drop that player can pick up. The first list did neither reliably. Spec 003 found the naming bugs in play. Spec 004 (version 0.4) is the fix that 2.16 still uses for items. Spec 009 added the same catalog to the Pick search, and ranks an exact match ahead of a partial one. Spec 014 adds creature rows beside that item list. A creature is a prefab with a character and no item drop, and not the player. The icon rule still decides which item rows appear.

## What showed up in game

Three failures stacked.

1. **Stone was missing.** Typing Stone into the filter returned nothing. The list was not reading the item database. It kept only the first eight prefab ids, and it showed those ids instead of the words Valheim draws in inventories. The English name Stone lives in localization, so a search against a short list of raw ids missed it.
2. **Bow was a pile of copies.** Searching bow listed many rows, all labeled Bow. Spawning some of them put an object on the ground that could not be picked up.
3. **The console and the drop disagreed.** Clicking a row jumped the quantity to that item's stack size. The status line sometimes named a different item than the prefab that appeared at your feet, because several prefabs shared one display name and the row was not pinned to the prefab Spawn instantiates.

## Where the real name comes from

Valheim does not store "Wood" on the prefab as the player-facing string. It stores a localization token.

After `ObjectDB` wakes, `ObjectDB.instance.m_items` is the full list of item prefabs. A Harmony postfix on `ObjectDB.Awake` rebuilds the catalog at that moment, which is the first time both the prefabs and `Localization` are available. The panel also rebuilds when the admin searches, so a late language load still gets words.

For each prefab the catalog reads `ItemDrop.m_itemData.m_shared`:

- `m_name` is the token, often shaped like `$item_stone`.
- `Localization.instance.Localize(token)` turns that token into the current language, which is the name in the list and in the filter.
- `m_maxStackSize` and `m_maxQuality` feed Max Stack and the quality cap.

`ItemListing.BaseName` accepts that localized string only when it has real words. An empty string, whitespace, or a value that still starts with `$` means localization has not resolved the token. The row then shows the prefab id, so the panel never sits on a raw `$item_...` label.

The filter matches three strings for every remaining row: the localized label, the prefab id, and the original token. Stone matches the in-game name. A prefab id still matches if you type it.

## Why some drops could not be picked up

A display name is not an identity. `m_items` contains several prefabs that localize to the same word. The Bow search was the clear case: many rows, one label, and only some of them were the bow a player can carry.

Valheim's pickup check refuses a drop whose shared icon list is empty. That list is `ItemDrop.m_itemData.m_shared.m_icons`. When `m_icons` has no entries, `Humanoid.Pickup` will not take the object. Those prefabs are still in `ObjectDB`, they still localize to Bow (or another shared name), and instantiating them still creates a world object. They are not usable items.

The catalog therefore asks Core a yes-or-no question that does not need Unity: `ItemListing.CanPickUp(iconCount)` is true only when `iconCount > 0`. A null icon array counts as zero. Those prefabs never become rows.

A row exists only when the prefab is the one Spawn will instantiate and `m_icons` has at least one sprite. Empty icon lists are the unusable copies.

## Pinning the row to the prefab Spawn creates

Being in `m_items` is not enough. Spawn resolves a name with `ObjectDB.GetItemPrefab(prefabName)` and instantiates that object. If the list walked a different instance that happens to share the name, the label and the drop could diverge. That was the console bug.

While scanning, the catalog calls `GetItemPrefab(prefab.name)` and keeps the entry only when the returned object is the prefab currently being visited. Every row is then the object the host will create for that id.

After the usable rows are known, the catalog counts localized names. If two or more rows still share a name, each label becomes `Name (PrefabId)`. The click writes that same string into the log, so the line cannot name a sibling.

Selecting a row sets quantity to 1 and quality to 1. It does not fill the stack. **Max Stack** still sets the quantity to the vanilla stack size, capped at 100. **x10** multiplies the current quantity by 10, with the same cap.

## What the host does on Spawn

The package carries the player name, the prefab id, the quantity, and the quality. The host checks them again with `SpawnValidation` before it creates anything.

- Unknown prefab, quantity outside 1 through 100, or quality above that item's vanilla maximum: nothing is created, and the log gets the error.
- Accepted orders spawn at the chosen player's feet, one unit up. A request larger than `m_maxStackSize` becomes several piles, each shifted 0.35 on X.
- Each pile's stack, quality, and durability are set on the new `ItemDrop`.
- The reply is `Spawned {quantity} {row label}.`

With no other player highlighted, the target is you. Highlight another connected player and the piles appear at that player's feet.

## Pick search in 2.10

The Pick tab uses the same catalog and shows eight matches. Taking those eight alphabetically hid Stone behind Bloodstone, Brimstone, and the gemstones. The search now ranks an exact label or prefab match first, then a name that starts with the text, then a name that contains it, and sorts inside each rank before trimming to eight.

## Where the rule lives

| File | Role |
| --- | --- |
| `src/ValheimQoLCM.Core/ItemListing.cs` | Pickup test and row label. No Unity types. |
| `src/ValheimQoLCM/ItemCatalog.cs` | Reads `ObjectDB`, localizes, filters, ranks the search |
| `src/ValheimQoLCM/ItemSpawner.cs` | Spawns on the host |
| `tests/ValheimQoLCM.Core.Tests/CoreRulesTests.cs` | Shared names keep the prefab; empty names fall back |

Spec 004 froze the list rules at version 0.4. Spec 009 reused them for Pick and fixed the search rank.
