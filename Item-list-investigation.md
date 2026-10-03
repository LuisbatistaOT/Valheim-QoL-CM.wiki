<html>
<body>
<!--StartFragment--><!-- obsidian --><h1 data-heading="Item list investigation">Item list investigation</h1>
<p>← <a class="internal-link" href="Technical details" data-href="Technical details">Technical details</a> · <a class="internal-link" href="Valheim QoL CM" data-href="Valheim QoL CM">Valheim QoL CM</a></p>
<p>The item spawner has to show the name a player recognizes, and it has to spawn a drop that player can pick up. The first list did neither reliably. Spec 003 found the naming bugs in play. Spec 004 (version 0.4) is the fix that 1.5 still uses.</p>
<h2 data-heading="What showed up in game">What showed up in game</h2>
<p>Three failures stacked.</p>
<ol>
<li><strong>Stone was missing.</strong> Typing Stone into the filter returned nothing. The list was not reading the item database. It kept only the first eight prefab ids, and it showed those ids instead of the words Valheim draws in inventories. The English name Stone lives in localization, so a search against a short list of raw ids missed it.</li>
<li><strong>Bow was a pile of copies.</strong> Searching bow listed many rows, all labeled Bow. Spawning some of them put an object on the ground that could not be picked up.</li>
<li><strong>The console and the drop disagreed.</strong> Clicking a row jumped the quantity to that item's stack size. The status line sometimes named a different item than the prefab that appeared at your feet, because several prefabs shared one display name and the row was not pinned to the prefab Spawn instantiates.</li>
</ol>
<h2 data-heading="Where the real name comes from">Where the real name comes from</h2>
<p>Valheim does not store "Wood" on the prefab as the player-facing string. It stores a localization token.</p>
<p>After <code>ObjectDB</code> wakes, <code>ObjectDB.instance.m_items</code> is the full list of item prefabs. A Harmony postfix on <code>ObjectDB.Awake</code> rebuilds the catalog at that moment, which is the first time both the prefabs and <code>Localization</code> are available. The panel also rebuilds when the admin searches, so a late language load still gets words.</p>
<p>For each prefab the catalog reads <code>ItemDrop.m_itemData.m_shared</code>:</p>
<ul>
<li><code>m_name</code> is the token, often shaped like <code>$item_stone</code>.</li>
<li><code>Localization.instance.Localize(token)</code> turns that token into the current language, which is the name in the list and in the filter.</li>
<li><code>m_maxStackSize</code> and <code>m_maxQuality</code> feed Max Stack and the quality cap.</li>
</ul>
<p><code>ItemListing.BaseName</code> accepts that localized string only when it has real words. An empty string, whitespace, or a value that still starts with <code>$</code> means localization has not resolved the token. The row then shows the prefab id, so the panel never sits on a raw <code>$item_...</code> label.</p>
<p>The filter matches three strings for every remaining row: the localized label, the prefab id, and the original token. Stone matches the in-game name. A prefab id still matches if you type it.</p>
<h2 data-heading="Why some drops could not be picked up">Why some drops could not be picked up</h2>
<p>A display name is not an identity. <code>m_items</code> contains several prefabs that localize to the same word. The Bow search was the clear case: many rows, one label, and only some of them were the bow a player can carry.</p>
<p>Valheim's pickup check refuses a drop whose shared icon list is empty. That list is <code>ItemDrop.m_itemData.m_shared.m_icons</code>. When <code>m_icons</code> has no entries, <code>Humanoid.Pickup</code> will not take the object. Those prefabs are still in <code>ObjectDB</code>, they still localize to Bow (or another shared name), and instantiating them still creates a world object. They are not usable items.</p>
<p>The catalog therefore asks Core a yes-or-no question that does not need Unity: <code>ItemListing.CanPickUp(iconCount)</code> is true only when <code>iconCount > 0</code>. A null icon array counts as zero. Those prefabs never become rows.</p>
<div class="callout" data-callout="info" data-callout-fold="" data-callout-metadata=""><div class="callout-title"><div class="callout-icon"></div><div class="callout-title-inner">Rule that fixed the Bow copies</div></div><div class="callout-content">
<p>A row exists only when the prefab is the one Spawn will instantiate and <code>m_icons</code> has at least one sprite. Empty icon lists are the unusable copies.</p>
</div></div>
<h2 data-heading="Pinning the row to the prefab Spawn creates">Pinning the row to the prefab Spawn creates</h2>
<p>Being in <code>m_items</code> is not enough. Spawn resolves a name with <code>ObjectDB.GetItemPrefab(prefabName)</code> and instantiates that object. If the list walked a different instance that happens to share the name, the label and the drop could diverge. That was the console bug.</p>
<p>While scanning, the catalog calls <code>GetItemPrefab(prefab.name)</code> and keeps the entry only when the returned object <strong>is</strong> the prefab currently being visited (<code>registered == prefab</code>). Every row is then the object the host will create for that id.</p>
<p>After the usable rows are known, the catalog counts localized names. If two or more rows still share a name, each label becomes <code>Name (PrefabId)</code>, for example two different woods that both say Wood. The click writes that same string into the console via <code>LabelFor</code>, so the status line cannot name a sibling.</p>
<p>Selecting a row sets quantity to 1 and quality to 1. It does not fill the stack. <strong>Max Stack</strong> still sets the quantity to the vanilla stack size, capped at 100. <strong>x10</strong> multiplies the current quantity by 10, with the same cap.</p>
<h2 data-heading="What the host does on Spawn">What the host does on Spawn</h2>
<p>The package carries the player name, the prefab id, the quantity, and the quality. The host checks them again with <code>SpawnValidation</code> before it creates anything.</p>
<ul>
<li>Unknown prefab, quantity outside 1 through 100, or quality above that item's vanilla maximum: nothing is created, and the console gets the error.</li>
<li>Accepted orders spawn at the chosen player's feet, one unit up. A request larger than <code>m_maxStackSize</code> becomes several piles, each shifted 0.35 on X.</li>
<li>Each pile's stack, quality, and durability are set on the new <code>ItemDrop</code>.</li>
<li>The reply is <code>Spawned {quantity} {row label}.</code></li>
</ul>
<p>With no other player highlighted, the target is you. Highlight another connected player and the piles appear at that player's feet.</p>
<h2 data-heading="Where the rule lives">Where the rule lives</h2>

File | Role
-- | --
src/ValheimQoLCM.Core/ItemListing.cs | Pickup test and row label. No Unity types.
src/ValheimQoLCM/ItemSpawner.cs | Reads ObjectDB, localizes, filters, spawns
tests/ValheimQoLCM.Core.Tests/CoreRulesTests.cs | Shared names keep the prefab; empty names fall back


<p>Spec 004 froze this behavior at version 0.4. Later specs left the list alone.</p><!--EndFragment-->
</body>
</html># Item list investigation

← [[[Technical details](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Technical%20details)]] · [[[Valheim QoL CM](https://github.com/LuisbatistaOT/Valheim-QoL-CM/wiki/Valheim%20QoL%20CM)]]

The item spawner has to show the name a player recognizes, and it has to spawn a drop that player can pick up. The first list did neither reliably. Spec 003 found the naming bugs in play. Spec 004 (version 0.4) is the fix that 1.5 still uses.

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

> [!info] Rule that fixed the Bow copies
> A row exists only when the prefab is the one Spawn will instantiate and `m_icons` has at least one sprite. Empty icon lists are the unusable copies.

## Pinning the row to the prefab Spawn creates

Being in `m_items` is not enough. Spawn resolves a name with `ObjectDB.GetItemPrefab(prefabName)` and instantiates that object. If the list walked a different instance that happens to share the name, the label and the drop could diverge. That was the console bug.

While scanning, the catalog calls `GetItemPrefab(prefab.name)` and keeps the entry only when the returned object **is** the prefab currently being visited (`registered == prefab`). Every row is then the object the host will create for that id.

After the usable rows are known, the catalog counts localized names. If two or more rows still share a name, each label becomes `Name (PrefabId)`, for example two different woods that both say Wood. The click writes that same string into the console via `LabelFor`, so the status line cannot name a sibling.

Selecting a row sets quantity to 1 and quality to 1. It does not fill the stack. **Max Stack** still sets the quantity to the vanilla stack size, capped at 100. **x10** multiplies the current quantity by 10, with the same cap.

## What the host does on Spawn

The package carries the player name, the prefab id, the quantity, and the quality. The host checks them again with `SpawnValidation` before it creates anything.

- Unknown prefab, quantity outside 1 through 100, or quality above that item's vanilla maximum: nothing is created, and the console gets the error.
- Accepted orders spawn at the chosen player's feet, one unit up. A request larger than `m_maxStackSize` becomes several piles, each shifted 0.35 on X.
- Each pile's stack, quality, and durability are set on the new `ItemDrop`.
- The reply is `Spawned {quantity} {row label}.`

With no other player highlighted, the target is you. Highlight another connected player and the piles appear at that player's feet.

## Where the rule lives

| File | Role |
| --- | --- |
| `src/ValheimQoLCM.Core/ItemListing.cs` | Pickup test and row label. No Unity types. |
| `src/ValheimQoLCM/ItemSpawner.cs` | Reads `ObjectDB`, localizes, filters, spawns |
| `tests/ValheimQoLCM.Core.Tests/CoreRulesTests.cs` | Shared names keep the prefab; empty names fall back |

Spec 004 froze this behavior at version 0.4. Later specs left the list alone.