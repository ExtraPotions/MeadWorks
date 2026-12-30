# MeadWorks Dungeons

Burial chambers, sunken crypts, frost caves, infested mines, Winding Tunnels, the Howling Cavern and the Smouldering Tomb are built larger and reset to new layouts. Loot chests refill and creatures return at other eligible locations after configurable delays. Configure the module on the Dungeons page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Refill and respawn settings](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Dungeons/01-refill-respawn-settings.png)
![Loot chest](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Dungeons/02-loot-chest.png)
![Chest refilled after days](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Dungeons/03-refilled-after-days.png)
![Troll cave interior](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Dungeons/04-troll-cave-interior.png)
![Entrance reset countdown](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Dungeons/05-entrance-reset.png)

## [What it does](https://github.com/ExtraPotions/MeadWorks/wiki/Dungeons)

### [Dungeon layouts reset](https://github.com/ExtraPotions/MeadWorks/wiki/Dungeons-Resets#dungeon-layouts-reset)

- **Dungeon layouts reset.** Burial chambers, sunken crypts, frost caves, infested mines, Winding Tunnels, the Howling Cavern and the Smouldering Tomb are built larger and reset to new layouts. A layout reset removes every creature inside the old interior, and the new layout brings its own. Bosses, tamed creatures and a creature that has yet to drop its quest item stay. Quest items, Hildir's reward chests and protected chests no longer hold a reset. They stay through it, and one left outside the rooms of the new layout moves to the room farthest from the entrance.
- **Charred Fortresses.** Charred Fortresses reset on their countdown even while no player is near. They wait for gravestones with items, tamed creatures, a Hildir chest on the ground and loose items that have yet to clear. Your buildings no longer hold the reset and are left standing.

- **Dungeon size.** One row for each kind of dungeon picks how many rooms new and reset layouts aim for: Compact, Standard or Deep.

### [Burial Chamber expedition](https://github.com/ExtraPotions/MeadWorks/wiki/Dungeons-Sites#burial-chamber-expedition)

- **Expedition.** An optional run started at the entrance of a Burial Chamber: find two rooms from their clues, then open the cache for one more roll of its loot for each player on the run. Open the Expedition page from F8 > Dungeons > Layouts. With Crafting, the same page is also on the Journal tab. Each new layout can be run once; one that is too small or has no chest has none.

### [Reset preview](https://github.com/ExtraPotions/MeadWorks/wiki/Dungeons-Resets#reset-preview)

- **Reset preview.** A solo player, host or admin sees how many found dungeons are ready, waiting or not yet due, by kind, and can reset only the kinds picked.

### Stumps regrow

- **Stumps regrow.** Off until an admin turns it on. A stump left by a tree the world grew shows a timer, and the same tree grows back in its place after 5 in-game days.

### [Reset all dungeons](https://github.com/ExtraPotions/MeadWorks/wiki/Dungeons-Resets#reset-all-dungeons)

- **Reset all dungeons.** A solo player, host or admin can mark every eligible dungeon and Charred Fortress due and reset them one at a time.

### [Chests refill](https://github.com/ExtraPotions/MeadWorks/wiki/Dungeons-Refills#chests-refill)

- **Chests refill.** World loot chests fill again after enough in-game days, and wooden weapons are left out of that draw.

### [Camps and dungeons repopulate](https://github.com/ExtraPotions/MeadWorks/wiki/Dungeons-Refills#camps-and-dungeons-repopulate)

- **Camps and dungeons repopulate.** Creatures the world placed come back after the camp or room is next seen empty. Ordinary bosses and one-time encounters stay down. Hildir's mini-bosses also come back on the creature timer. A creature that comes back does not drop its quest item again. Creature timers keep running while a reset waits.

## [Settings](https://github.com/ExtraPotions/MeadWorks/wiki/Dungeons-Settings)

Press F8 and open the Dungeons page.

| Id | Name | Default |
| --- | --- | --- |
| dungeons.reset_layouts | Reset dungeon layouts | On |
| dungeons.reset_all | Reset all dungeons | — |
| dungeons.reset_days | Dungeon reset days | 10 |
| dungeons.expedition_key | Start expedition | Alt+Y |
| dungeons.expedition_page | Expedition | — |
| dungeons.size_burial | Burial Chambers | Standard |
| dungeons.size_sunken | Sunken Crypts | Standard |
| dungeons.size_mines | Infested Mines | Standard |
| dungeons.size_tunnels | Winding Tunnels | Standard |
| dungeons.size_tomb | Smoldering Tomb | Standard |
| dungeons.size_cavern | Howling Cavern | Standard |
| dungeons.reset_preview | Reset preview | — |
| dungeons.chest_refill | Refill loot chests | On |
| dungeons.chest_days | Refill after days | 10 |
| dungeons.respawn_camps | Respawn camps | On |
| dungeons.respawn_camp_days | Camp respawn days | 10 |
| dungeons.respawn_dungeons | Respawn dungeons | On |
| dungeons.respawn_dungeon_days | Dungeon respawn days | 10 |
| dungeons.respawn_guard | Keep clear of bases (m) | 40 |

## Known limits

Coffer Lurkers return through layout resets.

Timer respawns require Dungeons on the peer that owns the spawner. Repeat loot filtering requires Dungeons on the peers that spawn the creature and roll its drops.

[Dungeons FAQ](https://github.com/ExtraPotions/MeadWorks/wiki/Dungeons-FAQ)

## Compatibility

Reset rooms, entrances and existing carry chests use native game objects and the native save format, so the generated layout can load with MeadWorks removed. Modded items in existing carry chests still need the mod that supplies them. A MeadWorks client on a plain server sees the native entrance text.

When using MeadWorks inventory changes, loading chests or graves without MeadWorks cuts oversized stacks to native sizes and discards the excess. Keep those containers in a matching installation.

Timed refills apply to world loot chests. Gravestones with items and tamed creatures hold interior resets. Loose quest items still follow Valheim's despawn rules. If a new layout leaves a surviving quest drop outside its rooms, it moves to the room farthest from the entrance by connected passages. Ordinary player-built chests inside are removed with their contents. Renewed loot chests draw from native loot tables. Additional MeadWorks items supplied by Equipment need that module.

MeadWorks clients can join servers without MeadWorks and can use other mods. On a MeadWorks server, only a missing, wrong-version or mismatched MeadWorks installation is refused. Keep Core and the installed MeadWorks modules at the same suite version on the server and its players.

## Install

Install with a mod manager, or put `meadworks.dungeons.dll` in `BepInEx/plugins`. Install Core as well. Install on the dedicated server, or in the host's game. Players who install it as well see countdowns on dungeon entrances and emptied loot chests.

## License

MIT. Copyright (c) 2026 expDARE.
