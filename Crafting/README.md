# MeadWorks Crafting

A crafting window, stations that work from nearby chests, and building conveniences. Switch each part on or off on the Crafting page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Workbench with chest counts](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Crafting/01-workbench-chest-counts.png)
![Hammer menu with 56 px cells](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Crafting/02-hammer-menu-56px.png)
![Cultivator menu](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Crafting/03-cultivator-menu.png)
![Automation stations](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Crafting/05-automation-stations.png)
![Crafting list](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Crafting/06-craft-list.png)
![Crafting grid](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Crafting/07-craft-grid.png)
![Repair all paying from a nearby chest](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Crafting/08-repair-from-chests.png)

## [What it does](https://github.com/ExtraPotions/MeadWorks/wiki/Crafting)

### [Crafting](https://github.com/ExtraPotions/MeadWorks/wiki/Crafting-Window)

- **Workshop window.** Crafting, the Journal pages and the Compendium share one window beside Pack & Gear, with Craft, Journal and Compendium tabs. The station operations strip has an Automation tab. A check mark on a window notice confirms a completed action.
- **Fetch.** Fetch on a recipe brings missing materials from the chests that station crafts from. Craft, the queue, enchant, fuse, repair, station fill, building and planting wait until a Fetch has finished.
- **Craft amount.** The mouse wheel over the amount changes it by 1, or by 10 with Shift. Gamepad left and right do the same.
- **New marks.** A recipe you have just learned carries a New mark until you hover or select it.
- **Recipe sort.** The recipe list sorts by Can craft, Main stat, Tier or Name, with a reverse button. Each kind of station remembers its order.
- **MeadWorks recipes.** Adds 20 optional recipes for existing items, including material conversions, larger batches and substitutes for loot.
- **Material recipes.** Craft flint, fine wood, resin, leather scraps, bone fragments, guck and barley flour.
- **Bulk recipes.** Make 60 fire, obsidian or carapace arrows, 15 ooze bombs, 9 bile bombs or 15 ceramic plates per batch.
- **Loot substitutes.** Craft red jute, Fenris hair, crystal, chitin, serpent scales, blue jute and a Dvergr extractor.
- **Repair one item.** The list button beside Repair all shows each damaged item with its cost and a Repair button of its own. Repair all below % sets how worn gear must be before Repair all and auto repair pay for it.
- **Fletching (1.3.1).** Bow arrows and crossbow bolts have their own tab at stations where you know an ammunition recipe.

### [Recycle and Enchant](https://github.com/ExtraPotions/MeadWorks/wiki/Crafting-Gear#recycle)

- **Recycle.** Pick an item in the left list to see its quality and rarity, the result, and the exact materials and gems you get back.
- **Undo recycle.** For 15 seconds after a recycle, Undo recycle takes the same materials back and returns the item. It is refused once any of those materials have been used or moved.
- **Gems that cannot return.** A recycle that would use up an item whose socketed gems cannot be returned is refused. The Recycle card says its gems cannot be returned.
- **Gear materials.** With Equipment installed, the recipe card shows when a craft uses upgraded gear, what cannot carry over, and how many gems will return to your bag.
- **Locked materials.** With Inventory installed, crafting, building, planting, terrain tools, enchanting, and paid repairs leave locked bag slots alone.
- **Enchant tab.** Torches and other expendable items cannot gain rarity or be enchanted.
- **Fuse all.** Select a gem on the Enchant tab and press Fuse all beside Fuse gems.

### [Build](https://github.com/ExtraPotions/MeadWorks/wiki/Crafting-Building#build)

- **Build costs.** Chests in reach count toward what a piece costs, as for crafting, and the game's build panel stops flashing a cost red when the chests cover what your bag lacks.
- **Hammer sort.** Orders the hammer's pieces by the game's own order, by name, by material or by crafting station.
- **Show piece stability.** With the hammer out, pointing at a building piece shows how far it is from collapsing, in percent.
- **Repair nearby pieces.** With the hammer's Repair tool, alt-use (Shift + Interact with the default keys) repairs damaged pieces within the repair radius (10 m by default) and shows how many were repaired.
- **Floors.** A floor overhead (within 10 m) counts as a roof: the room under it is sheltered from rain, building pieces under it take no rain wear, and it counts as cover for resting, getting wet and fires.
- **Auto doors.** Player-built doors open as you walk up and close once you have left.

### [Station inputs and chest feeding](https://github.com/ExtraPotions/MeadWorks/wiki/Crafting-Stations#station-inputs-and-chest-feeding)

- **Station inputs and chest feeding.** Open Automation from the Automation button on the Crafting page, or from its tab in the crafting window.
- **Hive, sap and fire timers.** Pointing at a beehive, sap collector or fire shows the time left. A personal switch on the Crafting page turns it off.
- **Taming and birth timers.** Pointing at an animal shows time until it is tamed, and time until birth while it is pregnant. A personal switch on the Crafting page turns it off.
- **Feed from chests.** Feed from chests and Store station output in chests start off on a new install. An existing install keeps its values. Switch both on, on the Crafting page of the MeadWorks menu (F8), to have stations take from chests and store what they make. Crafting and building from chests are unchanged.

- **Plain Wood only.** Each charcoal kiln has a Plain Wood only switch under its Actions in the Automation window. It is off until someone turns it on. With it on, fine wood and core wood stay in your bag and chests.

### [Everlit](https://github.com/ExtraPotions/MeadWorks/wiki/Crafting-Stations#everlit)

- **Everlit.** Everlit keeps torches, fires, hot tubs, ovens, eitr refineries and frost foundries lit without fuel.

### [Keys](https://github.com/ExtraPotions/MeadWorks/wiki/Crafting-Building#keys-and-the-build-camera)

- **Build camera.** Ctrl+B toggles a free-flying camera while the hammer, hoe or cultivator is out. Inside the build range of a workbench you built, it flies through walls, floors and terrain. Elsewhere it slides along them.
- **Repair nearby.** Alt-use with the hammer's Repair tool repairs affordable damaged pieces in range.

## [Settings](https://github.com/ExtraPotions/MeadWorks/wiki/Crafting-Settings)

Press F8 and open the Crafting page.

## Known limits

[Crafting FAQ](https://github.com/ExtraPotions/MeadWorks/wiki/Crafting-FAQ)

## Compatibility

Needs Core at exactly the same suite version. MeadWorks clients can join servers without MeadWorks and use other mods. A MeadWorks server refuses only a missing, wrong-version or mismatched MeadWorks install. Solo players, hosts and admins retain control of every setting; settings at Everyone stay each player's own.

## Install

Install with a mod manager, or put `meadworks.crafting.dll` in `BepInEx/plugins`. Install Core as well. Install on each player who wants it, and on the server for admin settings and permissions.

## License

MIT. Copyright (c) 2026 expDARE.

Existing worlds: old per-object Feed and Everlit flags remain in saves and are ignored. Previously disabled stations now follow global settings. Retired cooking, smelter-feed and per-fire-switch config entries are ignored.
