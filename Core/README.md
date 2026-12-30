# MeadWorks Core

The shared base of the MeadWorks suite for Valheim: the settings window, the MeadWorks look for the game's windows and HUD, the title screen, server settings and the rules for joining a server. Every other MeadWorks mod needs it.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![HUD at 56 px](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Core/01-hud-56px.png)
![HUD settings with a hover tip](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Core/02-hud-settings-tip.png)
![General window](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Core/03-general-window.png)
![Five characters at the campfire](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Core/04-campfire-five.png)
![HUD switches](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Core/05-hud-switches.png)
![World settings](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Core/06-world-settings.png)
![Permission control on a settings row](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Core/07-settings-permissions.png)

## [What it does](https://github.com/ExtraPotions/MeadWorks/wiki/Core)

### [Settings](https://github.com/ExtraPotions/MeadWorks/wiki/Core-Menu)

- **Grouped pages.** The page list is grouped as Core, Modules and Tools.
- **Changed.** The Changed switch shows only settings that differ from their defaults.
- **Panel color.** Oak, Mead glass or Amber for panels, cards and the HUD. Mead glass is the default.
- **Who can change a setting.** In multiplayer every setting has a permission, Everyone or Admins, and the hover tip says which one applies. Hovering a setting row shows its tip in the footer.
- **Choosing permissions in game.** On a hosted world or a server, the host or an admin gets a small lock button at the right edge of each setting row and switches it between Admins and Everyone.
- **Key bindings.** Binding permissions are fixed to Everyone.
- **Admins.** While a world is open to other players, the host and admins see an Admins section at the top of the Server page, with one switch per player, online or offline.
- **Cheats.** A solo player, the host or an admin can turn cheats on, and each cheat affects only the player who turned it on.
- **Rule tables.** Inventory's stack and chest-size files and Creatures' rules file require a sync channel.
- **Other mods on a server.** In `BepInEx/config/meadworks.foreign-sync.cfg`, set `[Server] Entries` to a comma-separated list such as `example.mod/Gameplay/Difficulty, example.mod/Gameplay/Spawn rate`.
- **No key clashes.** A key already used by a MeadWorks mod, another mod or the game is refused.

### [Title screen and joining](https://github.com/ExtraPotions/MeadWorks/wiki/Core-Start#title-screen-and-joining)

- **Continue.** Appears above Start Game after you have entered a world or server. After a session you hosted for others it opens the world page with your world and hosting switches set, so you only type the password and start.
- **Title menu.** The title screen's menu in the MeadWorks look, with up to five of your characters wearing their saved gear around the campfire, most recently played first, each with its name above it (Title campfire character).
- **Character list.** The MeadWorks character list on the game's own selection: a Characters panel with the number of characters, a search box, and one row per character with its name, where the save is kept as the game words it (local or cloud) and when it was last played, newest first.
- **Worlds and servers.** Search saved worlds, create a world with a name and optional seed, inspect its seed and modifiers, and remove a world through the game's confirmation.
- **Character stats and backups.** The selected character shows the game's saved lifetime hours, deaths, boss kills and enemy kills.
- **Gamepad and keyboard.** Up and down walk the character rows and then the buttons under them, left and right walk the buttons, and Enter or the gamepad's A button on a row starts the world.
- **Mods in the title menu.** Mods opens the MeadWorks settings window before you enter a world.
- **Changelog.** The game's Changelog button opens one window with a MeadWorks tab and a Valheim tab.
- **Joining.** To join a MeadWorks server you need the same MeadWorks version as the server.

### [Look of the game's windows](https://github.com/ExtraPotions/MeadWorks/wiki/Core-HUD#look-of-the-games-windows)

- **Restyle game windows.** Crafting, inventory, container, trader, split stack, quit confirmation and text prompt windows, the game's own build menu (hammer, hoe, cultivator and the other build tools: smoked oak window, kit tabs, category rows and piece cells, with the game's own icons and bindings), the connection messages (disconnected, kicked, banned, server full) and the title screen's panels, take the MeadWorks look: smoked oak, a few faint bubbles in the lower corners of a window, the MW rune before each window title and a line of light along the top.
- **Screen size.** Windows keep the game's size on screens that are not 16:9. On those screens they are smaller than in 1.5.2.
- **Build window.** With Restyle game windows on, the hammer, cultivator, and hoe gather the piece grid, selected piece, search, and key hints in one window.
- **Ice floes.** Nothing can be built on an ice floe. The hammer's ghost turns red over the ice, and a piece refused there costs nothing.
- **Item levels.** An item cell shows the item's quality level as a white number on a small dark plate in its top-right corner (1, 2 and up, past 4 for gear from the Forge of Potential), the same on the action bar, in the bag, chests, equipment and crafting windows. Gear stands on its durability bar.
- **Worn items.** A white corner marks the top left of worn item slots in the bag, equipment panel, dedicated slots and hotbar. Players who hide worn gear look the same to everyone with MeadWorks.
- **COINS card.** The COINS card shows the weight you carry and the 9,999 limit.
- **Mod name in tooltips.** An item tooltip ends with the name of the mod that added the item.
- **Pause screen.** The pause menu gets a MeadWorks button under Settings. The pause card shows your local clock.
- **Text size.** No MeadWorks text is smaller than 12 px at 100% GUI scale.
- **Backpacks.** Backpacks need both Equipment and Inventory. With only one installed, a message says once which one is missing.
- **Text prompt and traders.** The text prompt for signs, portals, pet names and chest labels shows a character counter, and trader prices say what the coins cover.
- **Control names.** An icon-only control shows its name above it after half a second of hovering, or of gamepad focus on it.
- **Death card.** While you wait to respawn, a card shows what the death cost, where your grave is, what you kept and where you wake.
- **Dungeon arrivals.** Teleporting to a spot above, below or beside a dungeon's rooms takes you to that dungeon's entrance instead of its roof or the void.
- **Dead objects.** When any mod destroys an object without telling the game, the game's cleanup fails on it every frame and far away objects stop unloading.
- **MeadWorks cursor.** A pointer in the MeadWorks style, drawn at the size you set.
- **Loading screen.** Artwork from the installed game, with the world's or server's name, its day, the loading step and tips from Valheim and MeadWorks.

### [HUD](https://github.com/ExtraPotions/MeadWorks/wiki/Core-HUD#hud)

- **Quiet HUD.** On by default. Full stamina and eitr fade, empty cells hide, and the weapon line hides while the bag or a chest is open. Health stays on screen.
- **HUD layout.** HUD layout on the HUD page opens layout mode: drag a part to move it, drag its corner to size it, and right-click to put it back. Game, Bottom center and Minimal are ready-made layouts.
- **Slim bars.** Health, stamina and eitr bars are half their old height. The health bar thickens when you are hit or below about a third of maximum health. Numbers show while a value is changing, then fade. Notches on the health bar mark each eaten food's share of maximum health.
- **Equipped gear.** What you have equipped at the bottom left, with a wear bar for each piece, while the MeadWorks HUD is on: weapon, off hand, helmet, chest and legs while worn, and a cape or utility item when it can wear out.
- **Carry weight.** Current/maximum weight and a fill bar at the top of the bottom-left panel.
- **Pickups and skill gains.** Short rows at the top left in place of the game's own messages.
- **Build card.** While placing a piece, its card sits just above the bars. With the hammer out, it shows how many of the selected piece the bag (and, with Crafting, the chests in reach) can cover.
- **Chat.** The bottom-right panel grows to fit the input and up to ten lines of chat. Chat time stamps puts the local clock in front of each line. Idle chat shows the latest four lines and fades.
- **F5 console.** The console uses the MeadWorks HUD look in the main menu and in a world, with the game's controls and command suggestions.
- **Key hints.** A bar of key hints at the bottom of the screen for what you can do right now. HUD bars stay at the bottom of the screen while the build menu is open.
- **Sailing dial.** Aboard a ship, a dial under the weather card shows the wind, the no-go zone, the speed step and the rudder. Off shows the game's own sailing gauge below the minimap, weather card, tracked text and effects.
- **Feedback.** Screen edge warnings pulses the edges of the screen while your health is low, and flashes them when you have too little eitr for what you tried.
- **Compass pins.** Nearby placed, location and player pins appear with their distances.

### [Compendium](https://github.com/ExtraPotions/MeadWorks/wiki/Core-Compendium#compendium)

- **Discovery.** A page lists only what your character knows.
- **Favorites.** The star button on each row and card marks an entry, and the Marked chip shows only those.
- **New marks.** Entries you have not looked at yet carry a New mark, counted on the Compendium tab.
- **History.** Back and Forward walk the entries you opened. Recent lists the last three.
- **Lookup.** Alt+F7 opens the discovered item under the pointer while the Compendium or the inventory is open, bag and open chest cells included.
- **Worn gear is never a material.** A recipe that asks for an item by name never counts or takes a piece you are wearing, in the game's own crafting and in other mods' recipes too, and neither do the game's altars, fires, smelters, cooking stations, fermenters and shield generators; the MeadWorks recipe card says to take it off.
- **Cards.** A card shows where an item or piece comes from, including the tool and station needed to build a piece, the parts it needs with what you carry, what it makes, the output item’s stats and where it is used.
- **Conversions.** Smelters, cooking stations, fermenters, beehive honey, and planted seeds and saplings growing into pickables.
- **Pages from other mods.** Creatures adds a Creatures page (F7 opens it), and Equipment adds Presets and Spellbook pages.

### [Chest access](https://github.com/ExtraPotions/MeadWorks/wiki/Core-Saves#chest-access)

- **Asking for a chest.** A chest belongs to one player's game at a time.
- **Stale open marks.** A chest left marked as open by a player who has left or crashed is not treated as open, and its owner clears the mark.
- **Protected loot.** Loot multipliers skip boss trophies, boss progression items, quest items and keys.

### [Saves](https://github.com/ExtraPotions/MeadWorks/wiki/Core-Saves#saves)

- **Shorter save pauses.** Map data is saved by copying the explored grids in bulk, and the bytes are checked against the game's own.

## [Settings](https://github.com/ExtraPotions/MeadWorks/wiki/Core-Settings)

Press F8 and open the General or HUD page. The General page has Panel color and Log folder.

## Compatibility

Use the same suite version and matching MeadWorks modules on a MeadWorks server. Other installed mods do not prevent joining. MeadWorks clients can join servers without MeadWorks; only a missing, wrong-version or mismatched MeadWorks install on a MeadWorks server is refused.

When an installed mod shares a feature with MeadWorks, a short notice appears after you spawn. If the mod uses materials from your game's copy of a shared chest while the server's chest keeps them (ValheimPlus autoFuel and chest crafting, AzuCraftyBoxes), the notice says that it copies materials. It appears again when a mod with a shared feature has yet to be included. Press F8 and open Other mods. A gold mark identifies a page with shared features you have yet to open. The Shared with MeadWorks card shows which features overlap and links to settings you can review. On dedicated servers, the server log lists shared features for its installed mods when the world starts.

Supported interface mods can take over individual panels. The compass hides while another mod's inventory is open.

With EquipmentAndQuickSlots, Extra Slots or AzuExtendedPlayerInventory installed, Core saves items in the slot mod's own cells. The same goes for Gearhold when MeadWorks Inventory is not installed. Items that were saved in pack rows are placed in free bag cells when there is room. Picked-up gear that lands in a slot claimed by a worn item moves to the bag when space is available. See the limits below before changing your mod list.

## Known limits

[Core FAQ](https://github.com/ExtraPotions/MeadWorks/wiki/Core-FAQ)

## Install

Install with a mod manager, or put `meadworks.core.dll` in `BepInEx/plugins`. On a server that runs MeadWorks, every player needs it, at exactly the same version as the server. Install on the server and every player.

## Your data

MeadWorks sends nothing to us: the mods talk only to the server you play on, through the game. [Your data](https://github.com/ExtraPotions/MeadWorks/wiki/Your-Data) says what stays on your PC, what a server's owner and other players can see, and how our Discord bot works. Before you post a log, take out Steam IDs, character names and folder names.

## License

MIT. Copyright (c) 2026 expDARE.
