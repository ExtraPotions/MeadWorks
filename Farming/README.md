# MeadWorks Farming

Planting, harvesting and plant tuning for the cultivator. Configure the module on the Farming page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Wild plant menu](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Farming/01-wild-plant-menu.png)
![Planted regrowth timer](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Farming/02-planted-regrowth-timer.png)
![Farming settings](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Farming/03-farming-settings.png)
![Plant tuning](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Farming/04-plant-tuning.png)
![Grid planting](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Farming/05-grid-planting.png)
![Picked plant regrowth](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Farming/06-picked-regrow.png)

## What it does

### Feed crops with Bone Meal

Learn the recipe by picking up Bone Fragments. At a level 1 workbench, turn 5 Bone Fragments into 5 Bone Meal. Aim at the ground or a crop within interact reach and use Bone Meal from the hotbar or bag. A use feeds healthy planted crops within 2 m, nearest first, spending one Bone Meal per crop. Feeding takes 30% off the remaining grow time once per planting. The growth timer marks a fed crop, and a crop replanted after harvest can be fed again. Multiplayer feeding requires Farming on the host.

In multiplayer, crop updates arrive before the host reports how many were fed. Any unused Bone Meal returns to your bag. You can feed again as soon as the result arrives. Saved payments follow the character when switching between hosting and joining the same world.

### Plant a grid
With Restyle game windows on, Grid, Rows, and Columns appear in the cultivator's build window. The Farming settings page and planting shortcuts also work with the restyle off. Dimensions run from 1 to 10 and start at 5 by 5; saved dimensions are preserved, including 1 by 1 for a single plant. The same dimensions remain under More on the Farming page, and the planting shortcuts change those same saved values. While a cultivator crop or sapling is selected, plant a row or a grid in one click. The game's ghost is the anchor and the other ghosts follow the ghost's own rotation as you turn it, spaced by that plant's own grow radius. A gold ring on the ground marks the anchor, a line runs from it along the first row and another along the first column, and a gold line shows which plant the grid snapped to. Grid snapping aligns the anchor with nearby plants of the same kind, or crops of the same spacing, on the nearest free spot, and follows an existing row when one is detected; a row planted at an older spacing still gives its direction. A new grid snapped to the edge of a field turns to the side that keeps it off the plants already standing. Beside a plant that stands alone, hold the game's alternative placement key (Left Shift by default) to place the new plant one step from it at any angle; the grid then runs on in that direction. With World grid on, a plant with nothing nearby to snap to goes onto a fixed grid of the world for its heading and spacing, so fields planted apart line up with each other. Only the plant under the crosshair has to stand within reach, so a grid wider than the reach plants whole. The grid keeps that result when other build mods are installed. Each cell still has to be legal ground and costs its seed and stamina. Planting stops when the seeds run out, and the ghosts past the seeds you have in reach show red. The cost in the build HUD is the whole grid's: one plant's cost times the cells that fit. A grid larger than five by five is checked a slice of cells at a time and planted over the next frames, and the next click waits until it is in the ground. Seeds are also taken from nearby chests when Crafting is installed and its Use nearby chests setting is on. If another player owns a shared chest needed for seeds, planting asks for access and waits before placing anything that needs those seeds.

Random rotation starts on. Random spread starts off; enabling it adds a small offset inside each cell, a slight lean of up to 2.5 degrees and enough extra spacing to preserve grow space. The preview shows the same offsets and rotations used for placement.

### Hoe terrain brush
Use a square or round brush to repeat the hoe's leveling, raising and path operations over several spots. Stamina, tool wear and any material cost apply per spot. A size of 1 keeps the hoe's usual footprint. With Hoe clears obstacles on, leveling, raising or smoothing clears eligible trees, stumps and logs. Rocks, ore and built pieces stay in place. Change brush size, shape, and Clear obstacles on the Farming settings page. With Restyle game windows on, these controls also appear in the hoe's build window. The piece shows the brush's spot count and total material cost. The build window's shape choices are active above size 1. Settings locked by the server show its value and cannot be changed.

With Level ground selected, choose Lower to cut half a meter, Reset to clear height and paint edits, or Ramp to set two endpoints. Use Last terrain edit to undo up to five eligible edits. With Restyle game windows on, the hoe's build window has a second row: Level offers Native, Lower, Reset and Ramp while Level ground is selected, and Undo shows how many edits it can still undo, out of five. Both use the same values as Terrain tool and Last terrain edit on the Farming page, and a Level choice locked by the server shows its value and cannot be changed. Reset follows the hoe's current ground target, so if lowering moves that target, aim back at the original patch before resetting. Wards, reach and tool costs apply. A remote edit or Undo uses the server's brush and tool when those settings are locked, and it stops at an active ward. Players on a dedicated server can make these edits away from wards and no-build areas. The Hoe card shows the cost of the targeted Lower or Reset edit, and the price per use for Ramp.

### Replant after harvest
Replant on harvest starts off. Turn off Replant my harvest to keep your seeds even when a server enables replanting. When enabled, harvesting a planted crop can plant the same crop in its place. With Replant style set to Selected crop it plants the crop last chosen in the cultivator menu instead, and the harvested crop when none was chosen this session. The hover text identifies the replacement. Its full seed cost must be removed before it is planted, even with No cost enabled. Crafting's nearby chest setting also supplies these seeds. Wards, build restrictions and the crop's growth requirements still apply. Regrowing bushes and mushrooms are left to their own regrowth.

### No wasted seeds
A plant is refused where it would wither under the current growth rules, such as in the wrong biome, on uncultivated ground, outside a shield in extreme temperatures or under a roof. Grow space is ignored by default and can be required under Plant tuning. These checks are the same whatever other build mods are installed; with the Cheats setting No build limits on, the whole grid is planted without them. The ghost turns red for the plant under the crosshair and for each cell of a grid. With Plant whole grid only on, every cell must fit and be paid for before the grid is planted.

### Plant wild plants
The cultivator also plants berry bushes, mushrooms, flowers, wild crops and tree saplings and stones and branches, with crop resources available through an optional switch. Each plant costs one of its item (a crop resource, or any plant placed ripe, costs what its first pick gives), and appears in the menu once you have found that item. A placed plant is the game's own pickable. By default it starts picked and shows as a small plant while it grows, then returns to full size for harvest. After picking, every planted pickable that grows back stays visible as a small plant with its name, hover target and regrowth timer, and is seen from as far away as the full plant; players walk through it while it is small, and the cultivator can still remove it. That covers berry bushes, mushrooms, flowers, wild crops, stones and branches. The cultivator no longer offers vines. Vines planted in earlier versions still regrow and only lose their berries. Wild pickables the world grew show the same small plant while they grow back. Wild plants do not need cultivated ground, and they follow the grid. Wild plant spacing sets how far apart they stand, in a grid and side by side. On Auto each kind has its own: raspberry, blueberry and lingonberry bushes 1.5 m, cloudberry, smoke puff and fiddlehead 1 m, thistle and dandelion 0.75 m, mushrooms 0.5 m, and every other pickable from how wide its model is (0.5 to 2 m). A value in meters, from 0.25 to 3, replaces Auto for every kind. With Restyle game windows on, the cultivator's build window puts Grid, Rows, Columns, and Wild plant spacing on one row with the same values as the Farming page. Only the cultivator removes a planted wild plant; the hammer leaves it standing. Each kind has a switch on the page.

### Plant saplings and decorative plants
Plant Ancient, Yggdrasil, Autumn Birch, and Ashwood saplings from the cultivator. Plant tree saplings controls the full sapling group. The new saplings follow the grid, per-plant tuning, and growth timers. They grow into Valheim's trees. Plain Valheim shows an uncut growing sapling as an Ashlands fern and keeps it there. With Farming enabled again, the fern resumes as the marked sapling and the planted time counts toward growth. The native trees that already grew stay in the world.

The Decorative plants tab offers bushes, shrubs, ferns, and small snow firs. They stand at full size when planted and stay in the world without Farming. Plant decorative plants controls the tab. Wards still apply when placing or removing these plants. With Plant return and Wild plant return on, the cultivator can return a share of the material paid for a decoration. Plant return also applies to the new saplings while they are growing.

### Remove and get back
With Plant return on, the cultivator removes a planted crop or sapling and gives back part of what it cost. The game's ward and building rules still apply. The target's hover shows the return for each material while the cultivator is equipped. Counts round down: one seed returns zero at any percentage below 100%. Free-build worlds return zero, and so do planted wild plants unless Wild plant return is on. With it on, a wild plant that was planted small returns its planting cost at the same percent. A plant placed ripe, with Placed plants start picked off, gave its cost back as its first harvest and returns nothing, and so does a wild plant planted before this setting existed. A ripe planted wild plant, a vine included, is picked as it is removed, so its harvest drops; one that is still growing gives nothing. Removing a planted wild plant, crop or sapling plays the plant's pick effect in place of the structure sound, and planting a wild plant plays the cultivator's planting effect. Removal keeps that result when other build mods are installed. With Debris removal on, cultivating ground also clears picked plants that will not grow back, and removing a plant clears around it.

### Harvest an area
Use alt-interact (Shift+E with the default keyboard bindings) to pick a ready plant, stone, branch, flint or any other pickable and up to 50 more of the same kind within the harvest radius (5 m by default). Plain Use picks only the target. The localized hover prompt shows your bound alt and Use keys, the eligible target count including the target (at most 51), and the radius. Counts describe targets, not confirmed collection. All crops widens a crop harvest to other ripe crops; other pickables still take only the same kind. Alt-interact on a beehive takes honey from the other ready hives in the radius. Containers, item stands and warded targets are excluded. Items from the whole harvest, including the target and honey, go into your inventory through the game's pickup system. Carry weight and inventory space still apply; anything that does not fit stays where it dropped. Other ground items are left alone. Turn off Pick up harvested drops to leave those drops on the ground while keeping area harvesting.

A planted crop has a 5% chance by default to grow giant. The game rolls once when it grows. A giant crop is larger and yields three times as much when picked.

### See what is happening
Growth timers show on a growing crop how long until it is ready, or why it cannot grow, and on a picked plant that grows back how long is left. Elapsed timers show Growth pending until the game processes growth or regrowth. If the native growth clock is unavailable, the crop ETA is omitted. The timer includes the season's growth multiplier; winter slows growth rather than stopping it. Resource health shows the health of a tree, log or rock you point at.

### Change plants one by one
Plant tuning is the master for per-plant numbers and all four global growth switches. Off restores native values and growth checks while keeping saved choices. An explicit per-plant condition wins over its global default while tuning is on. Display names and wild planting remain separate.

Per-plant tuning changes what a plant costs, what it yields, how much room it needs, how large it grows, how long it takes and where it may grow. A crop or sapling's grow time is its shortest; the longest keeps the game's proportion. A wild plant's regrow time applies to planted copies only, never to plants growing wild. The Plants button on the Farming page opens a searchable list by localized or internal name and sets one plant at a time. Controls show captured native baselines when an override is absent. Only supported controls appear: pickable-only wild plants have no crop radius, grown scale, or growth-condition controls, and saplings without a harvest pickable have no yield control. If grown variants have different native yields, their amounts are shown without a single-value override. Invalid overrides appear in their field row; saved unsupported entries remain visible for clearing. Reset plant clears editable overrides for that plant while preserving every other plant and values you cannot edit. Plant keys are case-insensitive. The same values can be entered as lists in the config file. A name and a description in the lists give a plant your own wording in the cultivator's menu. An empty name list leaves the item's own name, and an empty description list leaves the description empty.

## Controls

Planting shortcuts work only with the cultivator equipped, a plant selected, and no window or text field active. Every planting shortcut is configurable on the Keys page. The controller shortcuts can be captured by holding LB and pressing a D-pad direction; the configuration writes these as an arrow plus JoystickButton4. With Grid planting on, the cultivator shows Place, Build menu and the planting shortcuts in the bottom hint bar, with row and column keys paired. The hints follow your keyboard bindings and the Key hints setting. The game's tool hints return when you put the cultivator away, switch off Grid planting or use a controller.

| Action | Keyboard | Controller |
| --- | --- | --- |
| Increase / decrease rows | Right Ctrl + Up / Down | LB + D-pad Up / Down |
| Increase / decrease columns | Right Ctrl + Right / Left | LB + D-pad Right / Left |
| Toggle grid planting | F4 | Unbound |
| Toggle grid snapping | F10 | Unbound |
| Toggle replant on harvest | F6 | Unbound |
| Toggle random spread | Left Shift + F6 | Unbound |
| Toggle random rotation | Left Shift + F10 | Unbound |
| Area harvest | Alt-interact (default Shift + E) | Native alt-interact |
| MeadWorks settings | F8 | Native settings control |

F8 always opens MeadWorks settings. F7 remains the creature compendium and F9 remains the game's controller control. The planting toggles can be rebound to controller buttons on the Keys page. Turning replanting on applies to later harvests even after putting the cultivator away.

With PlantEasily loaded, it handles grid placement and replanting. Farming yields its cultivator grid controls and planting shortcuts, including the shared Right Ctrl + arrows, F6 and F10. Lower, Reset, Ramp and terrain Undo stand down too. F8 still opens MeadWorks settings.

## Settings

Press F8 and open the Farming page. Every setting row has a hover tip describing its effect. Each page is feature cards in two columns. A row marked More sits under that card's More fold. A list is written as `plant=value` pairs with commas between them, using the game's internal plant names.

Rows marked Everyone (personal) keep your own value on servers.

| Id | Name | Default | Default permission | Page | What it does |
| --- | --- | --- | --- | --- | --- |
| farming.terrain_brush_size | Terrain brush size | 1 | Admins | Farming / Terrain (More) | Sets the brush size (1 to 5, with 1 for a single spot). Under More. |
| farming.terrain_brush_shape | Terrain brush shape | Square | Admins | Farming / Terrain (More) | Uses a square or round brush. Under More. |
| farming.terrain_tool | Terrain tool | Native | Admins | Farming / Terrain (More) | Select Level ground on the hoe. Lower cuts half a meter, Reset clears height and paint edits, and Ramp uses two placements with width set by Brush size. Under More. |
| farming.terrain_undo | Last terrain edit | Undo | Solo, host or joined MeadWorks players | Farming / Terrain (More) | Undo the last nearby terrain edit from this world session and recover its materials. Later terrain changes can prevent undo. Under More. |
| farming.hoe_clears_obstacles | Hoe clears obstacles | On | Admins | Farming / Terrain | Leveling, raising or smoothing ground with the hoe breaks trees, stumps and logs that the weakest tool breaks, leaving rocks, ore and built pieces alone. |
| farming.giant_crop_chance | Giant crop chance | 5% | Admins | Farming / Harvest | Chance that a planted crop grows giant (0% to 25%). |
| farming.plant_grid | Grid planting | On | Everyone | Farming / Planting | Change Rows and Columns on the Farming page or in the restyled cultivator build window. The default is 5 by 5. Set them to 1 by 1 to plant one. The grid follows the ghost's rotation. |
| farming.plant_rows | Rows | 5 | Everyone | Farming / Planting (More) | How many rows the planting grid has (1 to 10). Under More. |
| farming.plant_columns | Columns | 5 | Everyone | Farming / Planting (More) | How many columns the planting grid has (1 to 10). Under More. |
| farming.plant_whole_grid | Plant whole grid only | Off | Admins | Farming / Planting (More) | Nothing is planted unless every cell of the grid can be planted. Under More. |
| farming.plant_snap | Grid snapping | On | Everyone | Farming / Planting | Aligns the anchor with nearby plants of the same kind, or crops of the same spacing, on the nearest free spot. |
| farming.plant_world_grid | World grid | Off | Admins | Farming / Planting (More) | With nothing nearby to snap to, the plant goes onto a fixed grid of the world for its heading and spacing. Under More. |
| farming.plant_replant | Replant on harvest | Off | Everyone | Farming / Planting | Pays the seed cost and replants the same harvested crop. |
| farming.plant_replant_personal | Replant my harvest | On | Everyone (personal) | Farming / Planting (More) | Lets your harvest spend seeds and replant when Replant on harvest is on. Off also works on servers that enable replanting. |
| farming.plant_replant_style | Replant style | Harvested crop | Everyone | Farming / Planting (More) | Harvested crop replants what was picked. Selected crop replants the crop last chosen in the cultivator menu. Under More. |
| farming.plant_spread | Random spread | Off | Admins | Farming / Planting | Adds small cell offsets, a slight lean and extra spacing to preserve grow space. |
| farming.plant_rotation | Random rotation | On | Admins | Farming / Planting | Gives each plant a random yaw. |
| farming.area_harvest | Area harvest | On | Everyone | Farming / Harvest | Alt-interact picks nearby ready pickables; plain Use picks one. |
| farming.harvest_pickup | Pick up harvested drops | On | Everyone (personal) | Farming / Harvest | Picks up drops from your harvest while Area harvest is on. Off leaves them on the ground for normal pickup. |
| farming.harvest_radius | Harvest radius | 5 | Admins | Farming / Harvest (More) | How far around the pickable or beehive the harvest reaches, in meters (1 to 10). Under More. |
| farming.harvest_style | Harvest style | Same kind | Admins | Farming / Harvest (More) | Same kind picks matching pickables. All crops widens crop harvests to every ripe crop in reach. Under More. |
| farming.plant_return | Plant return | On | Admins | Farming / Planting | Removes native crops and saplings and returns the configured fraction of each material, rounded down. |
| farming.plant_return_percent | Plant return percent | 100 | Admins | Farming / Planting | How much of the planting cost comes back, in percent (0 to 100). |
| farming.plant_return_wild | Wild plant return | Off | Admins | Farming / Planting (More) | Removing a planted wild plant also returns its planting cost. A plant that was placed ripe returns nothing. Under More. |
| farming.debris_clear | Debris removal | On | Admins | Farming / Harvest | Cultivating ground also clears picked plants that will not grow back. |
| farming.plant_everything | Plant wild plants | On | Admins | Farming / Planting | The cultivator can plant wild plants, such as berry bushes and mushrooms. |
| farming.plant_regrow | Placed plants start picked | On | Admins | Farming / Planting (More) | A wild plant you place starts empty and has to grow before its first harvest. Under More. |
| farming.plant_spacing | Wild plant spacing | Auto | Admins | Farming / Planting | Meters between planted wild plants, in a grid and side by side (0.25 to 3). Auto gives each kind its own spacing from its size. |
| farming.planted_regrow_minutes | Planted regrow minutes | 60 | Admins | Farming / Planting (More) | How long a planted crop, sapling or edible plant takes to grow, in minutes (1 to 240). A per-plant grow time overrides one plant. The planted and picked times stay as the game wrote them: a shorter value can ripen a plant that has already waited longer, at its next check, and a longer value makes it take longer. Stones keep the game's time. Branches and flint keep their 240 minute respawn. Under More. |
| farming.plant_group_berries | Plant berry bushes | On | Admins | Farming / Planting (More) | Lets the cultivator plant the berry bushes. Under More. |
| farming.plant_group_mushrooms | Plant mushrooms | On | Admins | Farming / Planting (More) | Lets the cultivator plant the mushrooms. Under More. |
| farming.plant_group_flowers | Plant flowers | On | Admins | Farming / Planting (More) | Lets the cultivator plant the flowers. Under More. |
| farming.plant_group_crops | Plant wild crops | On | Admins | Farming / Planting (More) | Lets the cultivator plant the wild flax and barley. Under More. |
| farming.plant_group_resources | Plant crop resources | Off | Admins | Farming / Planting (More) | Lets the cultivator plant the crop pickables. A planted one gives one pick and is then gone. Under More. |
| farming.plant_group_trees | Plant tree saplings | On | Admins | Farming / Planting (More) | Lets the cultivator plant the tree saplings. Under More. |
| farming.plant_group_decorative | Plant decorative plants | On | Admins | Farming / Planting (More) | Offers decorative bushes, shrubs, ferns, and small snow firs in the cultivator. |
| farming.plant_group_debris | Plant stones and branches | On | Admins | Farming / Planting (More) | Lets the cultivator plant stones, flint, wood branches and Frostwood branches. Under More. |
| farming.plant_tuning | Plant tuning | On | Admins | Farming / Plant rules | Master for per-plant numbers and global growth switches; Off restores native values and growth checks. Saved choices are kept. |
| farming.plant_picker | Per-plant values (Plants button) |  | Edits follow each row’s permission | Farming / Plant rules | Search by display or internal name, edit supported values, or reset one plant without changing others. Invalid overrides appear in their rows. In multiplayer, admins set each override permission under Advanced → Plant overrides. |
| farming.plant_costs | Per-plant costs | empty | Admins | Farming / Plant overrides | What each plant costs to place, as plant=amount pairs. Under More. |
| farming.plant_yields | Per-plant yields | empty | Admins | Farming / Plant overrides | What each plant gives when harvested, as plant=amount pairs. Under More. |
| farming.plant_grow_radius | Per-plant grow radius | empty | Admins | Farming / Plant overrides | The room each plant needs around it, as plant=meters pairs. Under More. |
| farming.plant_grown_scale | Per-plant grown scale | empty | Admins | Farming / Plant overrides | How large each plant grows, as plant=size pairs. Under More. |
| farming.plant_grow_time | Per-plant grow time | empty | Admins | Farming / Plant overrides | Optional minutes for one crop, sapling or edible plant. Empty uses Planted regrow minutes. It does not change stones, flint, branches or other non-food pickables. Under More. |
| farming.plant_biomes | Per-plant biomes | empty | Admins | Farming / Plant overrides | Where each plant may grow, as pairs such as plant=Meadows\|Mountain. Under More. |
| farming.plant_cultivated | Per-plant cultivated ground | empty | Admins | Farming / Plant overrides | Which plants skip the cultivated ground check, as name=off pairs. name=on keeps the game's own check. Under More. |
| farming.plant_sunlight | Per-plant sunlight | empty | Admins | Farming / Plant overrides | Which plants skip the open sky check, as name=off pairs. name=on keeps the game's own check. Under More. |
| farming.plant_space | Per-plant grow space | empty | Admins | Farming / Plant overrides | Which plants skip the free room check, as name=off pairs. name=on keeps the game's own check. Under More. |
| farming.plant_any_biome | Any biome | Off | Admins | Farming / Plant rules | While Plant tuning is on, plants grow in every biome unless a plant has an explicit biome override. |
| farming.plant_any_ground | No cultivated ground | Off | Admins | Farming / Plant rules | While Plant tuning is on, plants need no cultivated ground unless a plant has an explicit ground override. |
| farming.plant_any_sun | Plants grow under roofs | Off | Admins | Farming / Plant rules | While Plant tuning is on, plants grow under roofs unless a plant explicitly requires sunlight. |
| farming.plant_any_space | Plants ignore grow space | On | Admins | Farming / Plant rules | While Plant tuning is on, plants skip grow-space checks unless a plant explicitly requires space. |
| farming.plant_names | Plant display names | empty | Admins | Farming / Plant overrides | Your names for plants, as plant=name pairs. Config storage used by Plants; hidden from the settings page. Under More. |
| farming.plant_descriptions | Plant display descriptions | empty | Admins | Farming / Plant overrides | Your descriptions for plants, as plant=description pairs. Config storage used by Plants; hidden from the settings page. Under More. |
| farming.plant_rows_up_key | Increase rows | Right Ctrl + Up | Local binding | Keys / Farming | Increases saved Rows while a cultivator plant is selected and no window or text field is active. Default: Right Ctrl + Up. On the Keys page. |
| farming.plant_rows_down_key | Decrease rows | Right Ctrl + Down | Local binding | Keys / Farming | Decreases saved Rows while a cultivator plant is selected and no window or text field is active. Default: Right Ctrl + Down. On the Keys page. |
| farming.plant_columns_up_key | Increase columns | Right Ctrl + Right | Local binding | Keys / Farming | Increases saved Columns while a cultivator plant is selected and no window or text field is active. Default: Right Ctrl + Right. On the Keys page. |
| farming.plant_columns_down_key | Decrease columns | Right Ctrl + Left | Local binding | Keys / Farming | Decreases saved Columns while a cultivator plant is selected and no window or text field is active. Default: Right Ctrl + Left. On the Keys page. |
| farming.plant_pad_rows_up_key | Controller increase rows | LB + D-pad Up | Local binding | Keys / Farming | Increases saved Rows while planting; default LB + D-pad Up. Arrow + JoystickButton4 represents LB + that D-pad direction. On the Keys page. |
| farming.plant_pad_rows_down_key | Controller decrease rows | LB + D-pad Down | Local binding | Keys / Farming | Decreases saved Rows while planting; default LB + D-pad Down. Arrow + JoystickButton4 represents LB + that D-pad direction. On the Keys page. |
| farming.plant_pad_columns_up_key | Controller increase columns | LB + D-pad Right | Local binding | Keys / Farming | Increases saved Columns while planting; default LB + D-pad Right. Arrow + JoystickButton4 represents LB + that D-pad direction. On the Keys page. |
| farming.plant_pad_columns_down_key | Controller decrease columns | LB + D-pad Left | Local binding | Keys / Farming | Decreases saved Columns while planting; default LB + D-pad Left. Arrow + JoystickButton4 represents LB + that D-pad direction. On the Keys page. |
| farming.plant_grid_key | Toggle grid planting | F4 | Local binding | Keys / Farming | Toggles grid planting while a cultivator plant is selected. F4 leaves F8 for MeadWorks settings, F7 for the compendium and F9 for native controls. On the Keys page. |
| farming.plant_snap_key | Toggle grid snapping | F10 | Local binding | Keys / Farming | Toggles grid snapping while a cultivator plant is selected. Default: F10. On the Keys page. |
| farming.plant_replant_key | Toggle replant on harvest | F6 | Local binding | Keys / Farming | Toggles paid replanting while a cultivator plant is selected; default F6. Harvesting still works after putting the cultivator away. On the Keys page. |
| farming.plant_spread_key | Toggle random spread | Left Shift + F6 | Local binding | Keys / Farming | Toggles random positional spread while a cultivator plant is selected. Default: Left Shift + F6. On the Keys page. |
| farming.plant_rotation_key | Toggle random rotation | Left Shift + F10 | Local binding | Keys / Farming | Toggles random yaw while a cultivator plant is selected. Default: Left Shift + F10. On the Keys page. |

MeadWorks handles settings sync. The host or an authorized admin can set gameplay and display rows to Admins or Everyone in game. The four global growth switches use a world-wide value even if Everyone can edit them. Other rows use the server value under Admins and each player’s own value under Everyone. Shortcut bindings always belong to each player. Solo players can edit every row.

## Known limits

- A paid terrain edit still waiting for the server when you leave settles in the world where you made it. Its hoe wear stays charged in other worlds and in a game without MeadWorks until you return.
- When Level ground has a material cost (from another mod or server), an edit you have not paid for yet becomes free if the server stops before you pay. The edit itself is kept.
- Rows and Columns start at 5. Set them to 1 for a single plant on the Farming page or in the restyled cultivator build window.
- Planted wild plants do not return their planting cost when removed unless Wild plant return is on; a ripe one drops its harvest.
- Debris removal only sweeps what your own game owns. Another player's leftovers wait for their cultivator.
- In multiplayer, collecting the harvest requires Farming on the peer that owns the plants or hives.
- Seeds come from chests only when Crafting is installed and its Use nearby chests setting is on. Otherwise the bag alone pays.
- Removal follows the game's ward and building rules, so another player's ward refuses it.
- A planted crop resource gives one pick and is then gone. It does not regrow.
- Stones, flint, branches and other non-food pickables keep the game's respawn time, planted or wild. Branches and flint respawn in the game's 240 minutes. A placed stone, flint or branch is not started picked. A stone an older build saved as picked loads as a stone again: the picked flag is cleared before the game deletes it, and the picked time is left alone.
- Changing Planted regrow minutes does not rewrite a plant's age. A world opened without MeadWorks uses the game's durations with those same times.
- On a server without MeadWorks, a MeadWorks client uses the game's durations.
- With World installed, the season scales crop growth time, and some weather can advance growth or regrowth.
- Replant confirmation uses the crop owner's harvest markers, so Farming must also run on that peer. Timed-out or unconfirmed harvests do not replant.

## Compatibility

Needs Core at exactly the same suite version. MeadWorks clients can join servers without MeadWorks and use other mods. A MeadWorks server refuses only a missing, wrong-version or mismatched MeadWorks install. The server and its players use the same Farming version for shared harvests and replanting.

## Install

Install with a mod manager, or put `meadworks.farming.dll` in `BepInEx/plugins`. Install Core as well. Install on each player who wants it, and on the server for admin settings and locks.

## License

MIT. Copyright (c) 2026 expDARE.
