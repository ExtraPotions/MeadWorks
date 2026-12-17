# MeadWorks Dungeons

Burial chambers, sunken crypts, frost caves, infested mines, Winding Tunnels, the Howling Cavern and the Smouldering Tomb are built larger and reset to new layouts. Loot chests refill and creatures return at other eligible locations after configurable delays. Configure the module on the Dungeons page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Refill and respawn settings](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Dungeons/01-refill-respawn-settings.png)
![Loot chest](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Dungeons/02-loot-chest.png)
![Chest refilled after days](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Dungeons/03-refilled-after-days.png)
![Troll cave interior](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Dungeons/04-troll-cave-interior.png)
![Entrance reset countdown](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Dungeons/05-entrance-reset.png)

## What it does

### Dungeon layouts reset

Black Forest burial chambers, Swamp sunken crypts, Mountain frost caves, Mistlands infested mines, the Deep North's Winding Tunnels, and Hildir's Howling Cavern and Smouldering Tomb are larger than the game builds them: more rooms, and more floors where the room set has stairs or drops. A new layout prefers those rooms over corridor pieces, and an empty branch is closed instead of being left as a dead end. A burial chamber aims for about 36 rooms where the game stops near 21. A dungeon first built while MeadWorks is installed is larger from the first visit. One built earlier keeps its layout until its first reset. Hover over the exterior entrance to see the remaining in-game days or hours. Travel shows the same countdown at the marker and in its row when MeadWorks Dungeons runs on the server and you already have a pin near that entrance. This includes unloaded entrances. Resets replace the interior with a different large set of rooms drawn from the game's own room pool. The entrance, exit and any exterior gate stay in place.

Each layout stays inside the game's own dungeon box for its map zone and uses the game's own room placement, so the saved layout loads without MeadWorks. A first layout that dead-ends well short of its size is due for an early reset once the dungeon is clear and a larger layout can be found. A frost cave is replaced only by a layout that holds each of its three shrine rooms, has every passage closed and has at least nine rooms and two more than the cave in place, or more than 24 once that cave has 24 or more. The mini-boss of the Howling Cavern or the Smouldering Tomb comes back with each new layout. Its reward chest for Hildir drops once per dungeon, on the first kill in that world, and one per kill; the same holds for the Sealed Tower. Hildir takes one chest of each kind. Once she has it, the mini-bosses of her other dungeons of that kind drop coins in the chest's place (40 for Brass, 60 for Silver, 80 for Bronze) and, with Equipment installed, a Rare gem. A reward chest left on the floor keeps its dungeon from resetting until it is picked up.

When the countdown ends, the interior waits while a player is inside, has reserved an entry, or disconnected inside and has yet to be seen outside. If the server could not identify the disconnected character, that hold lasts one full reset interval from the disconnect. An open chest, a gravestone holding items, a tamed creature, or a quest item also holds an interior reset. This includes Hildir's reward chests. A player who returns to a stale spawn with no dungeon room nearby is teleported to the entrance or their spawn point.

Take your items and dismantle anything you want to keep before an interior reset. Loose items of any age, ordinary player-built pieces including portals, and ordinary items stored in chests are discarded. Chests with MeadWorks shared-chest records or items still held in world recovery keep the reset waiting. The reset starts once the last hold clears while the dungeon is loaded or a player is nearby.

Older carry chests stay in place. A chest left on an entrance roof can break during reset and drop its contents.

Layout resets renew loot and creatures in Burial Chambers, Sunken Crypts, Frost Caves, Infested Mines, Winding Tunnels, the Smoldering Tomb, and the Howling Cavern. Troll Caves, Bear Caves, Putrid Holes, the Tomb of Lord Reto, the Darkest Hole, Mörkhalla, and the Queen and Frozen King arenas use the same countdown for their renewable contents. Charred Fortresses also renew their contents. Look for the countdown on approach and leave the grounds for the reset to run.

Contents resets keep the site layout and progression. Interior loot chests renew with fresh loot even if they held items. Ordinary one-shot spawners reset and still follow their native trigger conditions. An old creature that wandered outside stays where it is. The Charred Fortress keeps its existing rules for stocked chests, loose items, and player property. The Sealed Tower and surface ruins use the separate refill and respawn settings. Turning dungeon resets off restores those separate timers where applicable.

### Reset all dungeons

With layout resets turned on, a solo player, host, or authorized server admin can choose **Reset all dungeons** and confirm the performance warning. The server marks every eligible dungeon and Charred Fortress in the current world due and resets them one at a time. The usual safety holds still apply. Progress and the final reset and waiting counts are shown to the person who started it. Cancel lets the current reset finish and leaves the rest due for their ordinary checks. If the person who started the reset loses admin access, the progress dialog still finishes.

### Chests refill

Wooden weapons can appear in a chest's original loot. Timed refills and chests renewed by dungeon resets draw from the usual table with those weapons removed.

With the separate refill timer, loot chests the world placed in dungeons and camps fill again with their own loot after enough in-game day boundaries have passed since they were emptied. The count starts when the chest is emptied, also when the chest stays loaded and nobody opens it. The refill timer skips player-built chests, chests in use, and chests that still hold items. Dungeon chests also wait while any player is inside that same dungeon, even in a distant room. Leaving does not restart the refill delay.
Hover over an emptied loot chest to see how many in-game days or hours are left, or that it is ready to refill, while chest refills are on.
Empty world loot chests remain in place while refills are on, including treasure chests that normally disappear when emptied. Turning refills off restores the game's normal empty-chest removal.
With Equipment installed, an eligible refill can add one variety stack (15% by default). Rarity gear and gems roll separately on first open after a refill, each at half its first-fill chance. A chest tracks the variety items it has already given.

### Camps and dungeons repopulate
The creatures that the world placed at a location come back after the camp or room is next seen empty. Inside a dungeon with layout resets on, this timer and the chest refill run until the first reset, and the reset takes over from then on. The wait counts in-game day boundaries, and camps and dungeons have their own switch and their own number of days. Dungeon creatures also wait while any player is inside that same dungeon, even more than 20 m from the spawner. A creature comes back only when no player-built piece is nearby and no player is within 20 m. Dungeon creatures become ready while the dungeon is empty and appear when someone next walks up to them; some, like the Morgen in a Putrid Hole, only within about 4 m. Outdoor camps keep the 20 m player guard.

Left alone:
- Bosses.
- Spawners that have their own respawn time.
- One-time encounters, such as the freed prisoners of the Deep North and the fallen warrior duel.

On a server, the server's values apply to every player. A game that owns a chest or a spawner at that moment does its refill or respawn. Client owners ask the server whether the dungeon is clear. The guard uses the game's owning Location and interior zone, and includes remote players with map sharing off. A player outside the interior or in a different dungeon does not count as occupying it. If the location or server answer is unavailable, the interior waits.

## Settings

Press F8 and open the Dungeons page. Every setting row has a hover tip describing its effect. Each page is feature cards in two columns. A row marked More sits under that card's More fold.

| Id | Name | Default | Default permission | Page | What it does |
| --- | --- | --- | --- | --- | --- |
| dungeons.reset_layouts | Reset dungeon layouts | On | Admins | Dungeons / Layouts | Renews layouts or contents at eligible sites after the wait and any holds. Interior resets discard ordinary items left behind. |
| dungeons.reset_all | Reset all dungeons | — | Admins only | Dungeons / Layouts | Marks eligible dungeons and Charred Fortresses due and resets them in turn after confirmation. |
| dungeons.reset_days | Dungeon reset days | 10 | Admins | Dungeons / Layouts | How many in-game days an eligible dungeon waits after enrollment or its last reset (1 to 30). |
| dungeons.chest_refill | Refill loot chests | On | Admins only | Dungeons / Loot chests | World loot chests refill after the wait; dungeon chests also wait until nobody is inside that same dungeon. |
| dungeons.chest_days | Refill after days | 10 | Admins only | Dungeons / Loot chests | How many in-game day boundaries an emptied chest waits before it fills again (1 to 30). |
| dungeons.respawn_camps | Respawn camps | On | Admins only | Dungeons / Respawn | Camp and village creatures come back after the camp is next seen empty, only with no player-built piece nearby, no player within 20 m, and the game's own spawn conditions. |
| dungeons.respawn_camp_days | Camp respawn days | 10 | Admins only | Dungeons / Respawn | How many in-game day boundaries a camp waits after it is next seen empty (1 to 30). Existing configs keep their saved value. |
| dungeons.respawn_dungeons | Respawn dungeons | On | Admins only | Dungeons / Respawn | Dungeon creatures return after the wait, only with nobody inside that dungeon, no player-built piece nearby, no player within 20 m, and the game's own spawn conditions. |
| dungeons.respawn_dungeon_days | Dungeon respawn days | 10 | Admins only | Dungeons / Respawn | How many in-game day boundaries a dungeon waits after it is next seen empty (1 to 30). |
| dungeons.respawn_guard | Keep clear of bases (m) | 40 | Admins only | Dungeons / Respawn (More) | Advanced. Creatures do not come back this near a player-built piece or a player base, in meters (10 to 100). |

MeadWorks syncs these settings from the server. The host or an authorized admin can set the layout reset switch and interval to Admins or Everyone in game. Reset all dungeons is reserved for the host and authorized admins. Refill and respawn rows are reserved for the host and authorized admins. Solo players can change every row.

## Known limits

- Carry chests that 1.0.3 left on an entrance roof can break when the dungeon resets. Their contents drop on the ground.
- Each reset picks a new random layout larger than the game's own. The number of rooms can vary from reset to reset.
- A reset tries up to four layouts. If none is valid and larger than the game's own, the dungeon keeps its layout and tries again at the next day check.
- A frost cave reset is measured against the cave in place: the new layout needs at least nine rooms and two more than the cave in place, or more than 24 once the cave in place has 24 or more. A reset that finds no such layout keeps the cave's layout, loot and creatures, and tries again each day.
- Size depends on where the entrance sits in its map zone: a dungeon near the zone edge has less room and can come out smaller than its goal.
- Sunken crypts gain the least. Their rooms are 12 m wide and cannot stack, so one map zone holds about 20 of them; MeadWorks gives the game's own placement four times its steps and keeps the largest of four layouts.
- If the server cannot verify a layout switch, the entrance shows “Reset paused.” The hold applies to that dungeon.
- Only creatures that a location placed once come back. Spawners that already respawn on their own are not changed.
- A dungeon room counts as a dungeon, and every other location spawner counts as a camp.
- A creature waits while a player stands within 20 m of its spot. Dungeon creatures and loot chests also wait while anyone occupies the same interior, using the game's location ownership rather than a distance limit.
- Native spawn triggers still apply. An empty dungeon does not force a respawn; a trigger that requires a player inside can keep its spawner waiting.
- A chest refills with the loot the game rolls for it, so the contents are not the same as before.
- The wait counts in-game day boundaries from when a player's game next sees the camp or room empty. A creature killed just before everyone leaves starts that count on the return, so the camp or room then waits a full period.

## Compatibility

Reset rooms, entrances and existing carry chests use native game objects and the native save format, so the generated layout can load with MeadWorks removed. Modded items in existing carry chests still need the mod that supplies them. A MeadWorks client on a plain server sees the native entrance text.

When using MeadWorks inventory changes, loading chests or graves without MeadWorks cuts oversized stacks to native sizes and discards the excess. Keep those containers in a matching installation.

Timed refills apply to world loot chests. During an interior reset, gravestones with items hold the reset and ordinary player-built chests are removed with their contents. Renewed loot chests draw from native loot tables. Additional MeadWorks items supplied by Equipment need that module.

MeadWorks clients can join servers without MeadWorks and can use other mods. On a MeadWorks server, only a missing, wrong-version or mismatched MeadWorks installation is refused. Keep Core and the installed MeadWorks modules at the same suite version on the server and its players.

## Install

Install with a mod manager, or put `meadworks.dungeons.dll` in `BepInEx/plugins`. Install Core as well. Install on the dedicated server, or in the host's game. Players who install it as well see countdowns on dungeon entrances and emptied loot chests.

## License

MIT. Copyright (c) 2026 expDARE.
