# MeadWorks Cheats

Cheats for solo play and for players with permission in multiplayer. The World tab controls time, weather and raids for the world. Switch them on and off on the Cheats page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

![Player modes](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Cheats/01-player-modes.png)
![Safe stamina](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Cheats/02-safe-stamina.png)
![Cleanup options](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Cheats/03-cleanup-options.png)

## What it does

### Cheats window

Open the Cheats page and press **Open** beside Cheats window. The window follows the screen size and closes with Escape or its Close button. The window shows the tabs you have permission to use. Leaving the character closes it.

- **Items.** Search items by their localized names and select a result with its icon. Enter an amount from 1 to 1000 and choose a quality up to that item's recipe's top quality. Give adds items to your inventory and drops any overflow at your feet; Drop puts the full amount at your feet. Stacks stay within the item's native limit. Boss drops, boss trophies and quest/key items are hidden until Show boss and key items is on. Developer items stay hidden. Spawned drops do not multiply again through Loot multiplier. With Equipment active, choose a rarity for eligible gear and search each slot's inscription pool, or let the slot roll a random inscription. The number of slots follows the rarity. Max roll sets rarity stats to their natural maximum. Spawned Ascendant gear binds to the spawning admin.
- **Player.** Heal restores health, stamina and eitr to their current maximums. Repair restores all carried and worn gear, including gear in dedicated slots and backpack rows, without needing a station or materials. Unlimited stamina and Unlimited eitr work independently, including during combat. Set an individual skill from 0 to 100 or change movement speed from 0.5× to 1.5×. Return takes you to where you stood before your last accepted **Go here** trip from a Travel map pin. It holds one point for the current session; an accepted Return consumes it. A refused trip leaves the point intact.
- **Creatures.** Search registered creature prefabs by localized name, select one, choose 0 to 2 native stars (up to 8 with Creatures elites active) and a count from 1 to 10, then Spawn in front of your character; tameable creatures can spawn already tamed. Players and untranslated names stay hidden. Stars use native level and do not select elite mutations. Tame nearby or Kill enemies affects up to 20 eligible creatures within 25 m; players, bosses and existing tames are excluded.
- **World.** Hold an hour from 0 to 23, choose native weather or (with World installed) a MeadWorks weather, or start and stop a raid. Release the override to resume natural conditions. Sleeping releases held time. Interiors keep their usual environment.
- **Map & Building.** Reveal map temporarily uncovers the map while preserving exploration progress; No Map takes precedence. Build anywhere and Ward override are separate switches. Count nearby drops previews up to 100 loose stacks within 30 m before removing them. Graves, containers, placed pieces and swimming fish stay.

Spawned items receive the game's cheat mark. Clear cheat marks removes it when enabled; Report only preserves it. These actions use game APIs directly and require no developer commands.

### Player modes
God mode, Ghost mode, Fly and No build cost are switches at the top of the page. They set the game's own modes, so the game's own commands change the same state. Noclip and One-hit kill sit with them and work on top of the game's own flight and damage.

- **God mode.** Nothing hurts you: attacks, status effects, environmental damage and health costs take no health. Healing, loading saved health and a lower maximum health still work. The mode comes back after you respawn while you may change it, using the current solo or server setting.
- **Ghost mode.** Creatures do not notice you.
- **Fly.** Free flight.
- **No build cost.** Building takes no materials.
- **Noclip.** Your character moves freely through terrain, rocks, trees, building pieces and doors in any direction, at the game's fly speed with its fly controls. Creatures and projectiles do not collide with or push you. It turns on the game's own flight while it is on and puts flight back to your Fly switch when it ends. It ends when you turn it off, die, teleport, leave the world or lose permission; if you are then inside terrain or a piece, you are lifted to the nearest free spot above. Other players see your normal movement.
- **One-hit kill.** Raises damaging hits you land on creatures. When your game simulates the creature, One-hit kill finishes a hit that a boss or elite defense caps. Creatures simulated by another player take the raised hit through the game's usual damage rules. Players keep normal damage in PvP, and trees, rocks and pieces keep theirs. Drops are the creature's normal drops: like God, Ghost and Fly, the mode does not mark them as cheated.

These six start at Admins: only a solo player, the host or a server admin can turn them on, and each one affects only the player who turned it on. An admin can switch a row to Everyone in game. Other players cannot change them through the menu while the row is at Admins. On servers without MeadWorks, personal cheats are unavailable and any active modes switch off for that session.

**No carry limit** removes overweight movement penalties and lets you pick up items at any weight; carried weight still displays. Automatic pickup still requires room in your inventory. **No durability loss** prevents wear on equipped gear, armor, shields, weapons and tools used for building and repairs. It preserves current durability rather than repairing gear. Both default to Off, start at Admins and affect only your own character. Unloading Cheats removes their effects without changing normal carry capacity or shared item definitions.

With Travel installed, an authorized player can choose **Go here** on a map pin card. The trip uses the game's teleport loading and floor checks, starting above the pin, terrain and water. Once the destination loads, its actual solid surface and water level set the landing height. Return restores the stored position and facing. Trips are unavailable during loading, the intro or an existing teleport; the game's cooldown can also refuse a trip. Leaving the world or unloading Cheats forgets the Return point.

### Destroy tools
**Trash anything** lets the inventory's trash slot destroy worn and quest items as well. Worn gear comes off first and the confirmation still opens. A worn pack whose rows hold items the bag has no room for is still refused: empty it first. Needs Meadworks: Inventory.

**Delete tool** arms the delete key (Delete by default). While it is on, the key removes what the crosshair points at within interact reach: dropped items, building pieces, plants and pickables, trees, rocks and creatures. Nothing is dropped, and a chest goes with what it holds. Players, graves, boss altars and boss stones, and the parts of locations and dungeons are kept. The key does nothing while a window, the map, chat or the console is open. A Delete chip shows while the tool is on.

Both switches default to Off and work only for a solo player, the host or a server admin; their permission is fixed to Admins. Other players see the removed objects gone too.

### Free stamina
With Safe stamina on, running, jumping, sneaking, attacking and building cost no stamina while no hostile creature is within the safe radius. Tamed creatures, passive animals such as deer, hares and fish, and creatures that are peaceful until provoked never count. Stamina keeps regenerating for covered actions. Swimming always keeps its native stamina cost and regeneration pause. Blocking, dodging and drawing a bow still cost stamina. Turning Safe stamina on covers every action except carrying too much; each action has its own switch, and Ignored creatures lists creatures that do not count as hostile. Old Free swim config entries are retired.

### More loot
Loot multiplier multiplies what you pick up. Boss drops, boss trophies, caught fish, gems and any item you list under Never multiply are never multiplied. Extras that do not fit in your inventory drop at your feet.

### Wind behind the boat
While you steer a boat that your game is simulating, the wind blows from behind it. Other boats keep the wind they already have.

### Cheat flags
Active cheats appear as chips centered under the compass, below its pin-distance line. They wrap into centered rows, clear of the weather card and minimap, and hide with the HUD and on the full map. Windows can move the chips down; when there is no clear space, they hide until space returns. Chips rebuild only when the active list, loot amount or theme changes.

The order is Wind (while steering), God, Ghost, Fly, No cost, No carry limit, No durability loss, Delete (while Delete tool is on), Safe stamina, enabled stamina options (Free sprint, Free jump, Free build, Free attacks, Free sneak and Encumbered), Loot xN with the current multiplier, then Dev for the game's developer commands. Stamina options show only while Safe stamina is on. Free build means no stamina cost while safe; No cost means no materials. Cleanup options do not add gameplay chips.

### Clear cheat marks
The game marks items and buildings made with cheats. Clear cheat marks removes the mark from carried items (bag, action bar, equipped gear, dedicated slots, backpack rows and keys) on load, inventory changes and save. This uses the server's setting on connected players too, even with Keep clearing while playing off. Report only counts carried marks without changing them, and Log each clean logs each carried item cleaned.

World cleanup clears dropped items, chest contents and stands, and the marks on building pieces, stations and chests. It runs when a world loads, right away when Clear cheat marks is switched on, every World round minutes, and keeps going while you play if Keep clearing while playing is on. On a server, world cleanup runs on the server. A chest owned by another connected player waits until that owner releases it.

Every few minutes the whole world is gone through again, a few objects at a time so the game does not stall. Options on the same page can only report what carries a mark, report impossible items, remove the game's developer items and any items you list, write a log line for every object cleaned and tell players when marks were cleared.

### Keys
Cheats binds one key: Delete aimed object, the Delete key by default. Change it on the Keys page. It acts only while Delete tool is on, and the game does not use that key in play. Open the Cheats window from the Cheats page; Escape uses Core's normal window closing behavior.

## Settings

Press F8 and open the Cheats page. Every setting row has a hover tip describing its effect. A setting marked Advanced is under the Advanced row of the page. The last column is the permission a setting starts with; the host or an admin can change it in game (see MeadWorks Core), except where it says fixed. Personal modes affect the player who enables them. Authorized world controls change the session's hour, weather or raid. Clear cheat marks and its options are the server's and apply to the whole world.

| Name | Default | Who can change | What it does |
| --- | --- | --- | --- |
| No carry limit | Off | Admins | Removes overweight movement penalties and lets you pick up items at any weight; carried weight still displays. |
| No durability loss | Off | Admins | Equipped and used gear keeps its current durability. |
| Cheats window | Open | Per-tab permissions | Opens the allowed Cheats tabs. |
| World controls | Off | Admins | Allows you to apply world time and weather overrides and start or stop events. Changes affect everyone in this world. Advanced. |
| Creature controls | Off | Admins | Allows taming spawned creatures and acting on up to 20 creatures within 25 meters. Kill enemies skips passive creatures, tames, bosses and players. Advanced. |
| Unlimited stamina | Off | Admins | Actions always have enough stamina and spend none while this is on. Advanced. |
| Unlimited eitr | Off | Admins | Actions always have enough eitr and spend none while this is on. Advanced. |
| Skill editor | Off | Admins | Lets you set a skill from 0 to 100 in the Cheats window. Advanced. |
| Movement speed multiplier | 1 | Admins | Multiplies your movement speed from 0.5 to 1.5 times normal (0.5 to 1.5). Set it to 1 to turn it off. Advanced. |
| Reveal map | Off | Admins | Shows the entire map while on. Your own and shared exploration are saved as usual. Advanced. |
| Build anywhere | Off | Admins | Bypasses location, dungeon, biome and snow restrictions on building. Wards and placement checks still apply. Advanced. |
| Ward override | Off | Admins | Lets you place and interact with things protected by wards. Other players keep their own ward access. Advanced. |
| Nearby drop removal | Off | Admins | Lets you count and remove up to 100 loose drops within 30 meters. Containers, graves and swimming fish stay. Advanced. |
| Trash anything | Off | Admins (fixed) | The inventory's trash slot also destroys worn and quest items. Works for solo players, hosts and admins. |
| Delete tool | Off | Admins (fixed) | While on, the delete key removes what the crosshair points at. Works for solo players, hosts and admins. |
| Delete aimed object | Delete | Everyone | Deletes the item, building piece, plant or creature under the crosshair, within reach, while Delete tool is on. |
| God mode | Off | Admins | Turns the game's god mode on or off: nothing can hurt you. |
| Ghost mode | Off | Admins | Turns the game's ghost mode on or off: creatures do not notice you. |
| Fly | Off | Admins | Turns the game's free flight on or off. |
| Noclip | Off | Admins | Move freely through terrain, rocks, trees, pieces, doors and creatures with the fly controls. |
| One-hit kill | Off | Admins | Every damaging hit you land on a creature kills it, bosses included. In multiplayer, a boss or elite another player's game is running can survive if it caps damage. |
| No build cost | Off | Admins | Building takes no materials. |
| Wind behind the boat | Off | Admins | Gives your boat a tailwind while you steer it and your game simulates it. Other boats keep their wind. |
| Cheat flags tab | Off | Admins | Shows active cheat chips under the compass, below its pin-distance line. |
| Loot multiplier | Off | Admins | Multiplies pickups except boss drops, boss trophies, caught fish, gems and items in Never multiply. |
| Multiplier | 2 | Admins | How many times each pickup is multiplied (2 to 10). Advanced. |
| Never multiply | empty | Admins | Items that are never multiplied. Use the game's internal item names with commas between them, such as Wood, Stone. Advanced. |
| Safe stamina | Off | Admins | While no hostile creature is near, running, jumping, sneaking, attacking and building cost no stamina. Swimming keeps its native cost. |
| Safe radius | 25 | Admins | How far away the nearest hostile creature must be, in meters (5 to 60). Advanced. |
| Free sprint | On | Admins | Running costs no stamina while it is safe. Advanced. |
| Free jump | On | Admins | Jumping costs no stamina while it is safe. Advanced. |
| Free build | On | Admins | Building costs no stamina while it is safe. Advanced. |
| Free attacks | On | Admins | Attacks cost no stamina while it is safe. Advanced. |
| Free sneak | On | Admins | Sneaking costs no stamina while it is safe. Advanced. |
| Free while encumbered | Off | Admins | Carrying too much still leaves these actions free while it is safe. Advanced. |
| Ignored creatures | empty | Admins | Creatures that do not count as hostile. Use the game's internal creature names with commas between them, such as Boar, Greyling. Advanced. |
| Clear cheat marks | Off | Admins (fixed) | Clears carried items on load, inventory changes and save, and the world's items, building pieces, stations and chests, starting right away. |
| Keep clearing while playing | Off | Admins (fixed) | Clears new world marks while playing; carried-item clearing remains active without it. Advanced. |
| World round minutes | 10 | Admins (fixed) | How often the whole world is gone through again, in minutes. 0 turns the rounds off (0 to 120). Advanced. |
| Report only | Off | Admins (fixed) | Only counts and reports what carries a mark. Nothing is changed. Advanced. |
| Report impossible items | Off | Admins (fixed) | Reports items that cannot be had in normal play, such as a stack or quality above the item's limit. Advanced. |
| Remove debug items | Off | Admins (fixed) | Removes the game's developer items wherever they are found. Advanced. |
| Extra items to remove | empty | Admins (fixed) | More items to remove along with the developer items. Use the game's internal item names, spelled exactly, with commas between them (64 at most). Advanced. |
| Log each clean | Off | Admins (fixed) | Logs every world object and carried item cleaned. Advanced. |
| Tell players | Off | Admins (fixed) | Tells players in a short notice when marks were cleared. Advanced. |

Cheat values stay with the player who set them; the cleanup settings use the server's values in multiplayer. Solo players, hosts and admins can change every setting. New controls start at Admins. The host or an admin can grant Everyone access to each new control.

## Known limits

- Players without Cheats keep their natural time and weather during a server override.
- Forced World growth weather changes crop and wild plant regrowth timing like natural growth weather. Those timing changes remain after the override ends.

- God mode protects only your own character, and only while you have it on.
- A boss or elite creature simulated by another player can survive the raised hit if it has a damage cap.
- Noclip does not rescue you from the gap between dungeon rooms when you leave it there; it lifts you only to free space above.
- Safe stamina does not cover swimming, blocking, dodging or drawing a bow.
- Loot multiplier multiplies pickups only. It leaves boss drops, boss trophies, caught fish and gems alone.
- A stored inventory above 256 KiB is not cleaned by the periodic rounds; it is cleaned when the world loads.
- A chest that cannot be changed safely at that moment is left as it is.
- Unloading Cheats leaves the game's own god mode as it was before; the extra protection ends.
- Blocked God mode hits can still show damage numbers and set off effects that react to being hit.

## Compatibility

Needs MeadWorks Core at the same suite version. MeadWorks clients can join servers without MeadWorks and can use other mods on MeadWorks servers. Joining is refused only for a missing, wrong-version or mismatched MeadWorks install on a MeadWorks server. Release builds ship no console commands.

## Install

Install with a mod manager, or put `meadworks.cheats.dll` in `BepInEx/plugins`. Install Core as well. Install on each player who wants it, and on the server for admin settings and permissions.

## License

MIT. Copyright (c) 2026 expDARE.
