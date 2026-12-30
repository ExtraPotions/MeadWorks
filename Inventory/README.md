# MeadWorks Inventory

A larger inventory, a new inventory screen, chests that several players can use, and automatic pickup. Switch each part on or off on the Inventory page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![The inventory screen with an open chest](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Inventory/01-layout3-open-chest.png)
![Container preview](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Inventory/02-container-preview.png)
![Character stats detail](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Inventory/03-character-stats.png)
![Character stats](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Inventory/04-character-stats-clean.png)
![A worn pack and its extra bag row](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Inventory/05-backpack-row.png)
![Player built chest](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Inventory/06-player-built-chest.png)
![Equipment window with two trinkets and quality stars](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Inventory/07-equipment-trinkets.png)

The pictures were taken with the other MeadWorks mods installed. The crafting window with search and the Craft, Recycle and Enchant tabs, and crafting from nearby chests, are MeadWorks Crafting; the rarity colors on item cells are MeadWorks Equipment. Inventory alone keeps the game's own crafting window.

## [What it does](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory)

### [Carry more](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory-Bag#carry-more)

- **Bag height.** Choose the height of your inventory: 4 to 8 rows of the game's 8 columns, the action bar included.
- **Stack multiplier.** Multiplies stack sizes for Valheim and MeadWorks items. Items from other mods keep their own stack sizes.
- **Per-item stacks.** A file you write, `config/MeadWorks/inventory/stacks.json`, gives single items a stack size of their own, 1 to 9999, for example `[ { "item": "Wood", "stack": 200 } ]`.
- **Base carry weight.** How much you can carry before worn gear and effects add to it, 100 to 1000. 300, the default, is the game's own value.
- **Portals take all items.** Off uses the world's normal cargo rules.
- **Keep on death.** Choose Nothing (the world's own death rules), Worn and action bar (worn gear and the top inventory row stay with you), or Everything (all items stay and no tombstone is made).
- **Grave recovery.** A grave is taken only by the player who died or the player who opens it, and automatic recovery of your own grave asks for the grave first.

### [The inventory screen](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory-Bag)

- **Bag.** The title row has a 32-pixel trash slot at its right end, drawn like the other slots with a trash glyph.
- **Lock slots.** The lock button beside the trash turns lock mode on: click bag cells to lock or unlock them, and click the button again or close the inventory to finish. Chest cells can be locked too.
- **Chest trash.** The chest window has the same trash button.
- **Buttons.** One row of labeled buttons under the title, in the chest window's style: To chests, Restock and Sort.
- **Choose several stacks.** Hold Alt and right-click bag cells to choose several stacks, then press Move, To chests or Drop above the bag.
- **Undo trash.** For 15 seconds after you trash an item, an Undo trash button above the bag puts it back. Closing the bag or trashing something else ends that.
- **Pin a card.** Alt+P keeps the item card under the pointer on screen beside the next card you look at, so you can compare two items.
- **New marks.** A kind of item you have just started carrying shows a New mark on its bag cell until you hover it.
- **Merge.** The Merge button joins stacks without sorting. Sort can also order by tier, value, amount or rarity, or in reverse.
- **Refill locked bag cells on sort.** Off at first, under More: Sort also tops up locked bag cells from loose stacks of the same item.
- **Mouse shortcuts.** Middle-click a bag stack to pick up half, middle-drag with a stack in hand to put one in each cell, and double-click a stack to gather the same item onto it.
- **Pack & Gear.** Pack & Gear merges the bag and worn gear in one window, with Food, Mead and Ammo under the bag, a compact gear rail while a chest is open, and a Turn model button on gamepad.
- **Character card.** While Restyle game windows is on, the buttons of the game's character card open the Texts, Trophies and Achievements pages on the Journal tab and the Skills tab of Pack & Gear.
- **Dedicated slots.** Food, mead and ammo use the labeled cells under the bag on Pack & Gear. Empty Ammo cells show a quiver, and the empty TACKLE cell shows a tackle box.
- **Slot keys.** Every Food, Mead and Ammo cell has a key that uses what is in it: it eats the food, drinks the mead or readies the ammo.
- **Quick cells.** 3 cells on the HUD dock (3 to 6 under More) for items that stay in your bag. A key uses its cell's item, or with the bag open pins the item under the pointer. Keys are in the Quick row on the Keys page of F8: Alt+4, Alt+5, Alt+6, then unbound. The radial menu can list them on a Slots page.
- **Food.** With Dedicated slots and Auto eat on, an empty stomach slot is filled from the first eligible Food cell, checked once per second. Auto eat starts off on a new install. An existing install keeps its value.
- **Eat all and Drink.** With dedicated slots on, the Food row has an Eat all button and the Mead row a Drink button.
- **Food and mead countdowns.** The HUD and equipment window show the countdown at the top left and the stack count at the bottom right.
- **HUD mead and ammo follow the slots.** With Dedicated slots on, these boxes show what sits in those slots.
- **Packs.** A worn Hide, Troll-hide or Lox-hide pack from MeadWorks Equipment adds 1, 2 or 3 rows to the end of the bag and 25, 50 or 75 carry weight.
- **Utility slots.** Wear two utility items at once by default.
- **Visible gear.** The eye beside your character on Pack & Gear opens a switch for head, chest, legs, cape, pack, utility and trinket. A hidden piece keeps all its stats. Other players with MeadWorks see the same look, and the choice is saved with the character. A hidden headlamp still gives light.
- **Trinkets.** Pack & Gear has two trinket slots.
- **Item levels.** A cell with an upgradable item shows its quality level (1, 2 and up, past 4 for gear from the Forge of Potential) as a white number on a dark plate at the top right, in the bag, the equipment window, the chest and on the action bar.
- **Equipment panel.** Pack & Gear shows what you wear.

### [Chests](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory-Chests#chests)

- **Holder windows.** Tap E or the gamepad Use button to open a Ballista, Battering Ram, shield generator, item stand, or armor stand beside the bag.
- **Container preview.** Hover a chest, cart or ship storage that a player built to see its name, used and total slots and the item totals, sorted by name, with each item's icon.
- **Chest panel.** On the inventory screen, a chest, cart, ship or grave opens beside Pack & Gear, between it and Workshop.
- **Collects drops.** A player-built chest you can edit directly has a switch that makes it take in loose items lying within 4 meters.
- **Safe item move.** An item drops only while the Drop key is held, so a slip drops nothing.
- **Tidy chests on close.** With this world setting on, closing a storage chest you opened directly moves eligible stacks to nearby chests that already hold more of the same item.
- **Sort chests on close.** Merges and sorts a chest when you close it, in that chest's own Sort order, or in your remembered one if it has none.
- **Store nearby.** Ctrl+Q puts what you carry into nearby chests that already hold the same item.
- **To chests by category.** To chests also sends what no chest holds yet to a nearby chest that mostly holds the same kind of item. Chests that already hold the item still come first. The switch under More turns this off.
- **Chest glow.** A chest lights up for a moment when To chests, Put similar, Collects drops or Store pickups in chests moves items into it.
- **Shared chests.** More than one player can use the same chest at the same time.

### [Chest size](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory-Chests#chest-size)

- **Chest size.** Two numeric settings, fixed to Admins, change player-built stationary storage.
- **Ship holds.** Ship holds have the game's sizes again: a Karve, longship or Drakkar built with the Hammer holds 2 by 2, 6 by 3 and 8 by 4. A hold that already has items in extra cells keeps showing all of them, and nothing moves or drops. Take the items out of those extra columns: until you do, they can still be lost if a player without MeadWorks changes that hold or destroys the ship. Extra rows are safe.
- **Hold sizes.** A row by the vehicle's name in `config/MeadWorks/inventory/chests.json` gives the hold of a built cart, sled or ship its own size. A smaller row never moves or drops anything, and a hold with no row keeps the size the game or another mod gave it.

### [Pick things up](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory-Graves#pick-things-up)

- **Pick things up.** Auto pickup makes loose items near you glide to you and be picked up when they fit in your inventory and under your carry weight. On a new install it starts off, and the game's own pickup runs until you switch it on. If you already played with MeadWorks, it stays as you had it.
- **Never pick up.** Alt+V on an item in the bag or an open chest puts it on your never pick up list. Auto pickup leaves listed items on the ground.
- **Store pickups in chests.** A personal switch, off at first. With it on, what you pick up goes on to a chest within 10 m that already holds the same item. Whatever does not fit stays in your bag.

### [Wear things on pickup](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory-Graves#pick-things-up)

- **Wear things on pickup.** Auto equip puts on armor (helmet, chest, legs, cape), a utility item or a pack you pick up when its own slot is empty.

### [Coins, keys, and bait](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory-Keyring)

- **COINS.** The purse holds up to 9,999 coins at 1% of their normal weight.
- **KEY RING.** With Auto-fill equipment slots on, door keys you pick up or take go on the ring, including keys used by other mods' doors. Keys you no longer carry leave an empty cell with a faint key outline. A key you put in a bag cell by hand stays in that cell.
- **Door keys.** By default doors treat keys as the base game does: most keys are kept, and the few doors that use one up still do. Admins can turn on **Doors spend keys** to spend one key and unlock the door for everyone. The switch is off by default.
- **TACKLE.** Open it on Pack & Gear to see nine bait cells, each holding one stack.

### [Keys](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory)

- **Keys.** Every key can be changed on the Keys page.

## [Settings](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory-Settings)

Press F8 and open the Inventory page.

## [Slot mod compatibility](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory)

- EquipmentAndQuickSlots, Extra Slots and AzuExtendedPlayerInventory control bag size and dedicated slots. MeadWorks header icons stay available.
- Auga, SeneaL UI and Jatify UI control bag window chrome. The MeadWorks bag trash shortcut stays available with Auga and is off where another mod owns equipment or quick slots.
- Saved chest labels still show in hover text with any of these mods. The MeadWorks chest and holder windows, chest cycling, bag action buttons and their shortcuts depend on the MeadWorks bag layout.

## Known limits

[Inventory FAQ](https://github.com/ExtraPotions/MeadWorks/wiki/Inventory-FAQ)

## Compatibility

Needs Core at exactly the same suite version. MeadWorks clients can join servers without MeadWorks and use other mods. A MeadWorks server refuses only a missing, wrong-version or mismatched MeadWorks install. Solo players, hosts and admins retain control of every setting; settings at Everyone stay each player's own.

## Install

Install with a mod manager, or put `meadworks.inventory.dll` in `BepInEx/plugins`. Install Core as well. Install on the server and every player.

## License

MIT. Copyright (c) 2026 expDARE.
