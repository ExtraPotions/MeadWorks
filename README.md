# MeadWorks

A suite of Valheim mods built on one shared Core. Every module has its own page in the MeadWorks menu (F8), and its settings are on that page.

Version 1.5.5. Back up your worlds and characters before adding any mods, and report problems in Issues.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![HUD](assets/Core/01-hud-56px.png)

## Modules

| Module | What it adds | Install on |
|---|---|---|
| **Core** (required) | Settings menu (F8) with search and per-setting Admins/Everyone permissions, a quiet HUD you can rearrange, compass, sailing dial, chat, restyled windows, campfire character select, world and server picker, loading screens, Compendium, character backups and item recovery | Everyone |
| **Equipment** | 23 weapons, ward shields, wands, spells, robes, trinkets, utility belts and packs; dual wield, secondary moves and shield bash; signature effects and ten pairings; rarity, 281 inscriptions, 21 kinds of gem and sockets, enchanting; loot glow and biome chest loot | Everyone |
| **Creatures** | Tougher elites with 136 mutations, 15 new creatures, eight mini-bosses, eight wild variants, bosses with rotating aspects, signature moves and shared loot, hordes, nameplates with combat icons, health on the creature you aim at, and damage numbers | Everyone |
| **Inventory** | Pack & Gear: bag and worn gear in one window; bigger bags and stacks, worn backpacks, food, mead and ammo slots, two trinkets, COINS and KEY RING; shared chests with restock, sort and storing by category; undo trash, auto pickup, keep-on-death choices, grave recovery | Everyone |
| **World** | Four seasons with snow that settles in winter, four day lengths, 45 biome weathers with forecasts, storms that build up and show where lightning strikes, echo in rooms and caves, sleep without moving spawn, status timers kept across logout, a trouble report for hosts and admins | Everyone |
| **Crafting** | Craft, build and repair from nearby chests; one window for crafting, the Journal and the Compendium; search, favorites and queues, a repair list, recycling with undo, enchanting, build camera, station automation, shelter and doors | Each player |
| **Farming** | Grid planting up to 10 by 10 in straight or staggered rows, wild plants, area harvest, growth timers, giant crops, beehives that speed up crops, a kitchen list, hoe brush | Each player |
| **Skills** | Passive powers and mastery, skill perks, seven new skills from Sailing to Exploring, achievements, trophies and texts, skill gain feed, food slots and vitals tuning | Each player |
| **Cheats** | Solo, host and admin tools: spawning, heal and repair, god, ghost, fly, free building, a player list and a history of admin actions; safe stamina and loot multiplier; cheats affect only the player who turns them on | Each player |
| **Dungeons** | Dungeons reset with larger layouts in three sizes and an entrance countdown, and what was left inside is cleared; Burial Chamber expeditions; a reset preview for admins; loot chest refill; camp and dungeon respawn | Server |
| **Travel** | Full map with a side panel, pin search, filters and groups; portal destinations and access; pets and carts come along through portals; ship gates; names for ships and carts, an anchor, climbing out of the water; owned beds, parked boats and carts | Each player |

Everyone means the server and every player. Each-player mods also go on the server so the admin's settings and permissions apply. Server means the dedicated server, or the host's game.

### Client and server

- **Core** on a server makes it required on every player who joins. A player without it, or whose suite version or MeadWorks install does not match, is disconnected. A player with MeadWorks can join a server without it; server settings, permissions and server-sent content then stay off, and the player's own settings apply. Other mods do not stop a player with MeadWorks from joining a MeadWorks server. The version check trusts the version a client reports: a mod cannot verify a client's files, so it stops wrong or mismatched installs, not a modified client that reports a matching version.
- **Equipment** adds new items. Install it on the server and on every player, or players without it will see missing items.
- **Creatures, Inventory and World** work best on everyone. Without them on the server, server-controlled settings and server-side parts such as weather don't run. Without them on a player, that player doesn't see the feature.
- **Crafting, Farming, Skills, Cheats** are per player. Put them on the server too so the admin's settings and permissions apply.
- **Dungeons** runs where the world runs: the dedicated server, or the host's game.
- **Travel** draws the map and handles quick portals on each player. Install it on the server too to set portal settings for everyone; map and weather settings stay personal.

Each setting has a permission, Admins or Everyone, chosen in game. On a server, Admins settings use the server's values while you are connected, and your own values come back when you leave. Solo players and hosts are never locked out of a setting.

## Screenshots

| | |
|---|---|
| ![Inventory](assets/Inventory/01-layout3-open-chest.png) | ![Map pins](assets/Travel/02-hover-card.png) |
| ![Workbench](assets/Crafting/01-workbench-chest-counts.png) | ![Compendium](assets/Creatures/03-compendium.png) |
| ![Loot glow](assets/Equipment/02-legendary-loot-glow.png) | ![Gentle Rain](assets/World/02-gentle-rain.png) |
| ![Mini-boss](assets/Creatures/06-mini-boss.png) | ![Sailing dial](assets/Travel/06-sailing-dial.png) |
| ![Arrange the HUD](assets/Core/11-hud-layout.png) | ![Achievements](assets/Skills/02-achievements.png) |

Every module's page below has more.

| Module | Page |
|---|---|
| Core | [Core/README.md](Core/README.md) |
| Inventory | [Inventory/README.md](Inventory/README.md) |
| Crafting | [Crafting/README.md](Crafting/README.md) |
| Equipment | [Equipment/README.md](Equipment/README.md) |
| Farming | [Farming/README.md](Farming/README.md) |
| Skills | [Skills/README.md](Skills/README.md) |
| Creatures | [Creatures/README.md](Creatures/README.md) |
| Dungeons | [Dungeons/README.md](Dungeons/README.md) |
| World | [World/README.md](World/README.md) |
| Travel | [Travel/README.md](Travel/README.md) |
| Cheats | [Cheats/README.md](Cheats/README.md) |

## Install

**With r2modman or Thunderstore Mod Manager.** Install MeadWorks Core and the modules you want; BepInExPack Valheim comes with them.

**By hand.** Install [BepInExPack Valheim](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/) first. Then unzip `MeadWorks-Core-<version>.zip` and the modules you want into `BepInEx/plugins/MeadWorks/<Module>/`.

Items in dedicated slots, backpack rows, the coin purse and bag stacks above the game's normal sizes are saved in the character's own item list, split to the game's normal stack size. Without MeadWorks they drop at your feet the first time the character loads, and you decide what to keep. An item only MeadWorks adds, such as a backpack, stays in the character file and returns when MeadWorks is installed again.

Chests and graves are saved in the game's own format: stacks are split to the game's normal size and wide chests use extra rows, so a game without MeadWorks loads them with nothing cut. Items that format cannot hold, such as items only MeadWorks adds, are kept with the world and come back when MeadWorks is installed again. Save the world with MeadWorks before removing it.

## Your data

MeadWorks sends nothing to us: the mods talk only to the server you play on, through the game. [Your data](https://github.com/ExtraPotions/MeadWorks/wiki/Your-Data) says what stays on your PC, what a server's owner and other players can see, and how our Discord bot works. Before you post a log, take out Steam IDs, character names and folder names.

## License

MIT. Copyright (c) 2026 expDARE.
