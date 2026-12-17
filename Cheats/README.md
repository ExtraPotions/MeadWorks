# MeadWorks Cheats

Cheats for solo play and for players with permission in multiplayer. The World tab controls time, weather and raids for the world. Switch them on and off on the Cheats page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Player modes](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Cheats/01-player-modes.png)
![Safe stamina](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Cheats/02-safe-stamina.png)
![Cleanup options](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Cheats/03-cleanup-options.png)

## What it does

### Cheats window

Open the Cheats page and press **Open** beside Cheats window. The window follows the screen size and closes with Escape or its Close button. The window shows the tabs you have permission to use. Leaving the character closes it.

- **Items.** Search items by their localized names and select a result with its icon. Enter an amount from 1 to 1000 and choose a quality up to that item's recipe's top quality. Give adds items to your inventory and drops any overflow at your feet; Drop puts the full amount at your feet. Stacks stay within the item's native limit. Boss drops, boss trophies and quest/key items are hidden until Show boss and key items is on. Developer items stay hidden. Spawned drops do not multiply again through Loot multiplier. With Equipment active, choose a rarity for eligible gear and search each slot's inscription pool, or let the slot roll a random inscription. Hover an inscription to see what it does at that rarity. The number of slots follows the rarity. Max roll sets rarity stats to their natural maximum. Spawned Ascendant gear binds to the spawning admin.
- **Player.** Heal restores health, stamina and eitr to their current maximums. Repair restores all carried and worn gear, including gear in dedicated slots, without needing a station or materials. Unlimited stamina, Unlimited eitr and Unlimited ammo work independently, including during combat. Set an individual skill from 0 to 100 or change movement speed from 0.5× to 1.5×. Return takes you to where you stood before your last accepted **Go here** trip from a Travel map pin. It holds one point for the current session; an accepted Return consumes it. A refused trip leaves the point intact.
- **Loot Magnet.** In the Player tab, collect eligible loose drops within 50 meters using the game's pickup rules. The switch starts off, and you can bind its toggle on the Keys page. It starts at Admins and is unavailable on servers without MeadWorks.
- **Creatures.** Search registered creature prefabs by localized name, select one, choose 0 to 2 native stars (up to 8 with Creatures elites active) and a count from 1 to 10, then Spawn in front of your character; tameable creatures can spawn already tamed. Players and untranslated names stay hidden. Stars use native level and do not select elite mutations. Tame nearby or Kill enemies affects up to 20 eligible creatures within 25 m; players, bosses and existing tames are excluded.
- **World.** Hold an hour from 0 to 23, choose native weather or (with World installed) a MeadWorks weather, or start and stop a raid. Release the override to resume natural conditions. Sleeping releases held time. Interiors keep their usual environment.
- **Map & Building.** Reveal map temporarily uncovers the map while preserving exploration progress; No Map takes precedence. Build anywhere and Ward override are separate switches. Count nearby drops previews up to 100 loose stacks within 30 m before removing them. Graves, containers, placed pieces and swimming fish stay. No build limits lifts every other build check, Unbreakable builds makes the pieces you place undamageable, and Build range sets how far away you can place and remove.
- **Admin.** Every admin command with a field for its values and a Run button; see Admin commands below.

Spawned items receive the game's cheat mark. Clear cheat marks removes it when enabled; Report only preserves it. These actions use game APIs directly and require no developer commands.

### Player modes
God mode, Ghost mode, Fly and No build cost are switches at the top of the page. They set the game's own modes, so the game's own commands change the same state. Noclip and One-hit kill sit with them and work on top of the game's own flight and damage.

- **God mode.** Nothing hurts you: attacks, status effects, environmental damage and health costs take no health, and the edge of the world neither pulls you out nor kills you. No new Mistlands mist forms around you while it is on, and food and meads you eat or drink are not used up. Healing, loading saved health and a lower maximum health still work. The mode comes back after you respawn while you may change it, using the current solo or server setting.
- **Ghost mode.** Creatures do not notice you.
- **Fly.** Free flight.
- **No build cost.** Building takes no materials.
- **Noclip.** Your character moves freely through terrain, rocks, trees, building pieces and doors in any direction, at the game's fly speed with its fly controls. Creatures and projectiles do not collide with or push you. It turns on the game's own flight while it is on and puts flight back to your Fly switch when it ends. It ends when you turn it off, die, teleport, leave the world or lose permission; if you are then inside terrain or a piece, you are lifted to the nearest free spot above. Other players see your normal movement. Turning it on lifts the weather a dungeon forces, so the dark does not follow you out through a wall.
- **One-hit kill.** Raises damaging hits you land on creatures. When your game simulates the creature, One-hit kill finishes a hit that a boss or elite defense caps. Creatures simulated by another player take the raised hit through the game's usual damage rules. Players keep normal damage in PvP, and trees, rocks and pieces keep theirs. Drops are the creature's normal drops: like God, Ghost and Fly, the mode does not mark them as cheated.

These six start at Admins: only a solo player, the host or a server admin can turn them on, and each one affects only the player who turned it on. An admin can switch a row to Everyone in game. Other players cannot change them through the menu while the row is at Admins. On servers without MeadWorks, these six modes switch off for that session.

**Vein mining** is off by default. One damaging hit breaks anything a pickaxe can mine. If the deposit has a solid shell, the same hit starts mining the exposed pieces over several frames. Bring a pickaxe of the required tier and stay near the hit. Wards still apply. Vein mining uses the native drop rules, including the equipped tool's cheat mark, and spends stamina and durability as one swing. The switch is on the Cheats page and beside Unlimited stamina in the Cheats window's Player tab. Permission starts at Admins on MeadWorks servers and follows the game's admin list on servers without MeadWorks.

**No carry limit** removes overweight movement penalties and lets you pick up items at any weight; carried weight still displays. Automatic pickup still requires room in your inventory. **No durability loss** prevents wear on equipped gear, armor, shields, weapons and tools used for building and repairs. It preserves current durability rather than repairing gear. Both default to Off, start at Admins and affect only your own character. Unloading Cheats removes their effects without changing normal carry capacity or shared item definitions.

With Travel installed, an authorized player can choose **Go here** on a map pin card. The trip uses the game's teleport loading and floor checks, starting above the pin, terrain and water. Once the destination loads, its actual solid surface and water level set the landing height. Return restores the stored position and facing. Trips are unavailable during loading, the intro or an existing teleport; the game's cooldown can also refuse a trip. Leaving the world or unloading Cheats forgets the Return point.

### Destroy tools
**Trash anything** lets the inventory's trash slot destroy worn and quest items as well. Worn gear comes off first and the confirmation still opens. A worn pack whose rows hold items the bag has no room for is still refused: empty it first. Needs Meadworks: Inventory.

**Delete tool** arms the delete key (Delete by default). While it is on, the key removes what the crosshair points at within interact reach: dropped items, building pieces, plants and pickables, trees, rocks and creatures. Nothing is dropped, and a chest goes with what it holds. Players, graves, boss altars and boss stones, and the parts of locations and dungeons are kept. The key does nothing while a window, the map, chat or the console is open. A Delete chip shows while the tool is on.

Both switches default to Off and work only for a solo player, the host or a server admin; their permission is fixed to Admins. Other players see the removed objects gone too.

### Admin commands

The Admin tab of the Cheats window lists every admin command. Pick one, type its values in the field and press Run; the answer shows in the window. For a command that takes a name, Choose opens a searchable menu of every object, player or event to pick from. The same commands work in the console and, with a leading slash, in chat. Several commands can share a line with `;` between them, `mead.wait [milliseconds]` pauses between them, and double quotes keep spaces inside one value.

Only a solo player, the host or a server admin can run them. On a server the command is sent to the server, which checks the admin list, writes the command to its log with the player's name and position, and refuses everyone else. Commands that change the world for everyone run on the server; the others run in your own game once the server has allowed them. They need MeadWorks Cheats on the server.

Coordinates are written x,z,y with the height last and optional. Sizes are in meters from the center: `radius=5` is a circle, `radius=2-5` a ring, `rect=4,8` a rectangle 8 wide and 16 deep, and `rect=2-4` a frame. `id=` and `ignore=` take object names with `*` at either end, `type=` takes `creature`, `structure` or a component name, and `chance=0.5` takes about half. Without an area, a command acts on the object under the crosshair, and `connect` widens that to the whole building it belongs to. A value written `2-5` gives each object its own number from that range. Players, graves, boss altars and the parts of locations and dungeons are never touched.

| Command | What it does |
| --- | --- |
| `mead.broadcast [center/side] [message]` | Shows a message to every player. |
| `mead.message [players] [center/side] [message]` | Shows a message to the named players. Names take `*` and commas. |
| `mead.playerlist` | Lists the players online with their ids and positions. |
| `mead.pos [player]` | Shows your position, or a player's. |
| `mead.dmg [players] [amount]` | Damages the players; a negative amount heals. |
| `mead.tp [players] [x,z,y or player] [fast]` | Teleports players to a spot or to another player. |
| `mead.goto [x,z,y or height or last or player]` | Teleports you: to a spot, to the ground below you with no value, to a height, back to where you were, or to a player whose position you can see. |
| `mead.hud [0/1]` | Hides or shows the HUD. |
| `mead.addstatus [name] [duration] [intensity]` | Gives you a status effect, with a duration in seconds. An effect you already have is refreshed. |
| `mead.inventory [clear/refill/repair/upgrade/level] [hand/worn/all] [amount]` | Empties, refills, repairs or changes the level of your items. |
| `mead.pull [radius]` | Pulls nearby dropped items to you. |
| `mead.calm [radius]` | Calms alerted and aggravated creatures nearby. |
| `mead.env`, `mead.wind`, `mead.seed` | Show the current weather, the wind and the world seed. |
| `mead.search_id [term] [log]` | Lists object names that match; `log` writes them to the log file. |
| `mead.exploremap [x] [z] [radius]` | Reveals the map, or one part of it. |
| `mead.resetmap [x] [z] [radius]` | Hides the map again, or one part of it. |
| `mead.resetpins [types] [x] [z] [radius]` | Removes your own map pins. |
| `mead.find [id] [limit] [x] [z]` | Finds objects and locations anywhere in the world, nearest first, and pins them on your map until you log out. |
| `mead.event [name or stop] [x] [z]` | Starts an event at you or at a spot, or stops the running one. |
| `mead.move_spawn [x,z,y]` | Moves the spot where new players start and where players without a bed come back, to you or to a spot. Nothing is built there. On a world whose start location is not built yet, the spot must be ground nobody has visited. |
| `mead.events [0/1]` | Turns random events off or back on for the world, by setting the game's own raid rate so low that none start. Turning them off also ends the running event; turning them on puts the rate back to normal. |
| `mead.nomap [0/1]` | Turns the map off or on for everyone. |
| `mead.repair [radius]` | Repairs every damaged structure nearby, whoever built it. |
| `mead.object ...` | Changes objects: `info`, `remove`, `move=forward,right,up`, `rotate=yaw,roll,pitch`, `rotate=reset`, `mirror`, `scale=`, `health=` (a number or a percent), `fuel=`, `level=`, `stars=`, `wild`, `sleep`, `respawn`, `status=name,seconds`, `creator=`, `ammo=`, `ammoType=` and `prefab=`. `origin=player/object/world` sets the directions `move` uses. `baby` keeps a young animal from growing up, `chest=`, `helmet=`, `legs=`, `shoulders=`, `utility=`, `left_hand=` and `right_hand=` dress a creature, and `visual=item,variant` shows an item on an item stand. `filter=type,key,value`, `match=entry` and `unmatch=entry` narrow the objects by their saved values. For a shared chest on a MeadWorks server, `remove` asks the server to remove it: its items drop, its building materials do not, and undo does not restore it. Other changes to it are refused. |
| `mead.data ...` | Shows the values the game saves on an object with `print`, and changes them with `set=type,key,value`, `remove=`, `keep=` and `clear`. `save=entry` keeps an object's values under a name in `config/MeadWorks/cheats/object-data.txt`, `load=entry` replaces an object's values with them, `merge=entry` adds them, and `dump=entry` lists them. |
| `mead.spawn_object [id] ...` | Spawns any object: `amount=`, `radius=` or `rect=`, `pos=forward,right,up`, `rot=yaw,roll,pitch`, `scale=`, `level=`, `stars=`, `tame=`, `hunt=`, `health=`, `durability=`, `variant=`, `name=` and `to=forward,right,up` to spread copies along a line. `baby`, the dressing values and `visual=` work as on `mead.object`; `ammo=` and `ammoType=` load a ballista; `refPlayer=name` spawns at another player and `refRot=degrees` faces a fixed way. |
| `mead.spawn_location [id] ...` | Spawns one of the game's locations where you stand, on the ground, while the world keeps saving: `seed=`, `dungeonSeed=`, `pos=forward,right,up`, `rot=degrees` and `center` to keep it inside its zone. Undo removes everything it made, dungeon rooms included. |
| `mead.spawn_room [id] ...` | Adds one dungeon room to the dungeon you are in or next to, where you stand: `pos=forward,right,up`, `rot=degrees`, and `empty` for the room without its contents. Other players see the room's walls once the dungeon loads for them again. |
| `mead.spawn_vegetation ...` | Grows the game's vegetation in an area by the world's own placement rules, in loaded zones: `id=`, `ignore=`, `radius=` or `rect=`, `density=`, and `seed=` for a repeatable result. `seed=world` regrows what the world first had where it is missing. Undo removes what it added, and an admin who joins afterward sees the same ground. |
| `mead.copy ...` | Remembers the aimed object or every object in an area, with contents, until you log out. Nothing is saved to a file. |
| `mead.paste ...` | Places what was copied in front of you: `pos=`, `rot=`, `scale=`, `amount=` with `to=` for a row (`to=auto` or `to=2*auto` steps by the copied objects' own size), and `grid=` to snap to a grid. `cost` takes the building materials of every piece placed from your inventory, unless No build cost is on. |
| `mead.terrain ...` | Shapes the ground in an area: `level` or `level=y`, `raise=`, `lower=`, `delta=`, `min=`, `max=`, `within=min-max`, `smooth=0-1`, `reset`, with `from=`, `offset=` and `angle=` (degrees or `n`, `ne`, `e` and so on). `altitude` counts heights from sea level. `paint=` takes `dirt`, `cultivated`, `paved`, `grass`, `snow`, `bare`, or four values from 0 to 1 for dirt, cultivated, paved and vegetation, with `*` to keep a layer. `slope=meters,angle` makes a slope across the area, and `to=x,z,y` stretches the area from you to that spot, so `slope to=` climbs from one to the other. `step=forward,right,up` moves the area by whole area sizes, to set one piece after another. `path`, `arc` or `curve` with two or more `point=x,z,y` follow a route: `radius=` is the half width with round ends, `rect=` with flat ends, and `level` follows the route's heights. `blockcheck` leaves ground under objects alone and `blockcheck=inverse` changes only that ground. |
| `mead.undo`, `mead.redo` | Take back or repeat the last object, spawn, paste or terrain change, up to 50 steps. |

Everything these commands make or change is ordinary game data: it stays and works in a game without MeadWorks.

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
The game marks items and buildings made with cheats. Clear cheat marks removes the mark from carried items (bag, action bar, equipped gear, dedicated slots and keys) on load, inventory changes and save. This uses the server's setting on connected players too, even with Keep clearing while playing off. Report only counts carried marks without changing them, and Log each clean logs each carried item cleaned.

World cleanup clears dropped items, chest contents and stands, and the marks on building pieces, stations and chests. It runs when a world loads, right away when Clear cheat marks is switched on, every World round minutes, and keeps going while you play if Keep clearing while playing is on. On a server, world cleanup runs on the server. A chest owned by another connected player waits until that owner releases it.

Every few minutes the whole world is gone through again, a few objects at a time so the game does not stall. Options on the same page can only report what carries a mark, report impossible items, remove the game's developer items and any items you list, write a log line for every object cleaned and tell players when marks were cleared.

### Keys
Cheats binds one key: Delete aimed object, the Delete key by default. Change it on the Keys page. It acts only while Delete tool is on, and the game does not use that key in play. Open the Cheats window from the Cheats page; Escape uses Core's normal window closing behavior.

## Settings

Press F8 and open the Cheats page. Every setting row has a hover tip describing its effect. Each page is feature cards in two columns. A row marked More sits under that card's More fold. The last column is the permission a setting starts with; the host or an admin can change it in game (see MeadWorks Core), except where it says fixed. Personal modes affect the player who enables them. Authorized world controls change the session's hour, weather or raid. Clear cheat marks and its options are the server's and apply to the whole world.

| Id | Name | Default | Who can change | Page | What it does |
| --- | --- | --- | --- | --- | --- |
| cheats.no_carry | No carry limit | Off | Admins | Cheats / Player | Removes overweight movement penalties and lets you pick up items at any weight; carried weight still displays. |
| cheats.no_durability | No durability loss | Off | Admins | Cheats / Player | Equipped and used gear keeps its current durability. |
| cheats.window | Cheats window | Open | Per-tab permissions | Cheats / Window | Opens the allowed Cheats tabs. |
| cheats.world_controls | World controls | Off | Admins | Cheats / World (More) | Allows you to apply world time and weather overrides and start or stop events. Changes affect everyone in this world. Under More. |
| cheats.creature_controls | Creature controls | Off | Admins | Cheats / World (More) | Allows taming spawned creatures and acting on up to 20 creatures within 25 meters. Kill enemies skips passive creatures, tames, bosses and players. Under More. |
| cheats.unlimited_stamina | Unlimited stamina | Off | Admins | Cheats / Player (More) | Actions always have enough stamina and spend none while this is on. Under More. |
| cheats.unlimited_eitr | Unlimited eitr | Off | Admins | Cheats / Player (More) | Actions always have enough eitr and spend none while this is on. Under More. |
| cheats.unlimited_ammo | Unlimited ammo | Off | Admins | Cheats / Player (More) | Attacks require matching ammo but spend none. Shots fired this way cannot drop ammo for pickup. |
| cheats.skill_editor | Skill editor | Off | Admins | Cheats / Player (More) | Lets you set a skill from 0 to 100 in the Cheats window. Under More. |
| cheats.movement_speed | Movement speed multiplier | 1 | Admins | Cheats / Player (More) | Multiplies your movement speed from 0.5 to 1.5 times normal (0.5 to 1.5). Set it to 1 to turn it off. Under More. |
| cheats.map_reveal | Reveal map | Off | Admins | Cheats / World (More) | Shows the entire map while on. Your own and shared exploration are saved as usual. Under More. |
| cheats.build_anywhere | Build anywhere | Off | Admins | Cheats / Building (More) | Bypasses location, dungeon, biome and snow restrictions on building. Wards and placement checks still apply. Under More. |
| cheats.ward_override | Ward override | Off | Admins | Cheats / Building (More) | Lets you place and interact with things protected by wards and open chests private to another player. Other players keep their own access. Under More. |
| cheats.build_range | Build range | 5 | Admins | Cheats / Building (More) | How far away you can place and remove pieces, in meters (5 to 50). 5 is the game's own reach. Under More. |
| cheats.unbreakable_builds | Unbreakable builds | Off | Admins | Cheats / Building (More) | Pieces you place while this is on cannot be damaged and need no support. They stay that way after you turn it off. Under More. |
| cheats.no_build_limits | No build limits | Off | Admins | Cheats / Building (More) | Lifts every other build check for you, such as ground, space, support, biome and blocked spots, and planting grids follow it. Wards still need Ward override. Under More. |
| cheats.drop_removal | Nearby drop removal | Off | Admins | Cheats / Building (More) | Lets you count and remove up to 100 loose drops within 30 meters. Containers, graves and swimming fish stay. Under More. |
| cheats.trash_anything | Trash anything | Off | Admins (fixed) | Cheats / Building | The inventory's trash slot also destroys worn and quest items. Works for solo players, hosts and admins. |
| cheats.delete_tool | Delete tool | Off | Admins (fixed) | Cheats / Building | While on, the delete key removes what the crosshair points at. Works for solo players, hosts and admins. |
| cheats.delete_key | Delete aimed object | Delete | Everyone | Keys / Cheats | Deletes the item, building piece, plant or creature under the crosshair, within reach, while Delete tool is on. |
| cheats.god | God mode | Off | Admins | Cheats / Player | Turns the game's god mode on or off: nothing can hurt you. |
| cheats.ghost | Ghost mode | Off | Admins | Cheats / Player | Turns the game's ghost mode on or off: creatures do not notice you. |
| cheats.fly | Fly | Off | Admins | Cheats / Player | Turns the game's free flight on or off. |
| cheats.noclip | Noclip | Off | Admins | Cheats / Player | Move freely through terrain, rocks, trees, pieces, doors and creatures with the fly controls. |
| cheats.one_hit_kill | One-hit kill | Off | Admins | Cheats / Player | Every damaging hit you land on a creature kills it, bosses included. In multiplayer, a boss or elite another player's game is running can survive if it caps damage. |
| cheats.vein_mining | Vein mining | Off | Admins | Cheats / Player | One damaging hit breaks anything a pickaxe can mine, including the remaining pieces of the same deposit. |
| cheats.nocost | No build cost | Off | Admins | Cheats / Player | Building takes no materials. |
| cheats.boat_wind | Wind behind the boat | Off | Admins | Cheats / World | Gives your boat a tailwind while you steer it and your game simulates it. Other boats keep their wind. |
| cheats.flags_tab | Cheat flags tab | Off | Admins | Cheats / Window | Shows active cheat chips under the compass, below its pin-distance line. |
| cheats.loot | Loot multiplier | Off | Admins | Cheats / World | Multiplies pickups except boss drops, boss trophies, caught fish, gems and items in Never multiply. |
| cheats.loot_amount | Multiplier | 2 | Admins | Cheats / World (More) | How many times each pickup is multiplied (2 to 10). Under More. |
| cheats.loot_never | Never multiply | empty | Admins | Cheats / World (More) | Items that are never multiplied. Use the game's internal item names with commas between them, such as Wood, Stone. Under More. |
| cheats.safe_stamina | Safe stamina | Off | Admins | Cheats / Player | While no hostile creature is near, running, jumping, sneaking, attacking and building cost no stamina. Swimming keeps its native cost. |
| cheats.safe_radius | Safe radius | 25 | Admins | Cheats / Player (More) | How far away the nearest hostile creature must be, in meters (5 to 60). Under More. |
| cheats.safe_actions | Free actions |  | Admins | Cheats / Player | Opens the list of the five switches below. Under More. |
| cheats.safe_sprint | Free sprint | On | Admins | Cheats / Player (More) | Running costs no stamina while it is safe. In the Free actions list. |
| cheats.safe_jump | Free jump | On | Admins | Cheats / Player (More) | Jumping costs no stamina while it is safe. In the Free actions list. |
| cheats.safe_build | Free build | On | Admins | Cheats / Player (More) | Building costs no stamina while it is safe. In the Free actions list. |
| cheats.safe_attack | Free attacks | On | Admins | Cheats / Player (More) | Attacks cost no stamina while it is safe. In the Free actions list. |
| cheats.safe_sneak | Free sneak | On | Admins | Cheats / Player (More) | Sneaking costs no stamina while it is safe. In the Free actions list. |
| cheats.safe_encumbered | Free while encumbered | Off | Admins | Cheats / Player (More) | Carrying too much still leaves these actions free while it is safe. Under More. |
| cheats.safe_ignored | Ignored creatures | empty | Admins | Cheats / Player (More) | Creatures that do not count as hostile. Use the game's internal creature names with commas between them, such as Boar, Greyling. Under More. |
| cheats.unmarked | Clear cheat marks | Off | Admins (fixed) | Cheats window / Cheat marks | Clears carried items on load, inventory changes and save, and the world's items, building pieces, stations and chests, starting right away. On the Cheat marks tab of the Cheats window. |
| cheats.unmarked_live | Keep clearing while playing | Off | Admins (fixed) | Cheats window / Cheat marks | Clears new world marks while playing; carried-item clearing remains active without it. On the Cheat marks tab of the Cheats window. |
| cheats.unmarked_round_minutes | World round minutes | 10 | Admins (fixed) | Cheats window / Cheat marks | How often the whole world is gone through again, in minutes. 0 turns the rounds off (0 to 120). On the Cheat marks tab of the Cheats window. |
| cheats.unmarked_report_only | Report only | Off | Admins (fixed) | Cheats window / Cheat marks | Only counts and reports what carries a mark. Nothing is changed. On the Cheat marks tab of the Cheats window. |
| cheats.unmarked_flag_impossible | Report impossible items | Off | Admins (fixed) | Cheats window / Cheat marks | Reports items that cannot be had in normal play, such as a stack or quality above the item's limit. On the Cheat marks tab of the Cheats window. |
| cheats.unmarked_remove_debug | Remove debug items | Off | Admins (fixed) | Cheats window / Cheat marks | Removes the game's developer items wherever they are found. On the Cheat marks tab of the Cheats window. |
| cheats.blocked_world_keys | Blocked world keys | empty | Admins (fixed) | Cheats / World (More) | World keys the server never sets, such as the boss defeat keys, with commas between them. Take a key off the list and it can be set again. Under More. |
| cheats.unmarked_extra_items | Extra items to remove | empty | Admins (fixed) | Cheats window / Cheat marks | More items to remove along with the developer items. Use the game's internal item names, spelled exactly, with commas between them (64 at most). On the Cheat marks tab of the Cheats window. |
| cheats.unmarked_log_each | Log each clean | Off | Admins (fixed) | Cheats window / Cheat marks | Logs every world object and carried item cleaned. On the Cheat marks tab of the Cheats window. |
| cheats.unmarked_notify | Tell players | Off | Admins (fixed) | Cheats window / Cheat marks | Tells players in a short notice when marks were cleared. On the Cheat marks tab of the Cheats window. |

Cheat values stay with the player who set them; the cleanup settings use the server's values in multiplayer. Solo players, hosts and admins can change every setting. New controls start at Admins. The host or an admin can grant Everyone access to each new control.

## Known limits

- Players without Cheats keep their natural time and weather during a server override.
- Forced World growth weather changes crop and wild plant regrowth timing like natural growth weather. Those timing changes remain after the override ends.

- Admin commands act on the part of the world your game has loaded, except `mead.find`, which searches the whole world on the server.
- `mead.terrain` stays within the game's dig limit of 8 meters above or below the natural ground.
- Undo steps are kept until you leave the world. Undoing a change makes the object again, so links between objects, such as a spawn point's tie to its creature, are not restored.
- A moved or turned static object shows in its new place for other players once they reload the area.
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

Needs MeadWorks Core at the same suite version. MeadWorks clients can join servers without MeadWorks and can use other mods on MeadWorks servers. Joining is refused only for a missing, wrong-version or mismatched MeadWorks install on a MeadWorks server. The admin `mead.` commands are the only console commands a release build adds. Anyone who is not a solo player, the host or a server admin is refused.

## Install

Install with a mod manager, or put `meadworks.cheats.dll` in `BepInEx/plugins`. Install Core as well. Install on each player who wants it, and on the server for admin settings and permissions.

## License

MIT. Copyright (c) 2026 expDARE.
