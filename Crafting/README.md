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

## What it does

### Crafting

- **MeadWorks recipes.** Adds 20 optional recipes for existing items, including material conversions, larger batches and substitutes for loot. Bulk batches charge extra materials for fewer craft actions. The advanced **MeadWorks recipes** switch on the Core settings page is On by default, is admin-controlled on MeadWorks servers, and also controls the Equipment catalog's recipes. A saved Equipment recipe switch is kept on that Core switch.
The crafting window opens from your inventory or at a station as the first tab of the window's tab row, with the tabs Craft, Fletching, Upgrade, Recycle and Enchant. It opens on Craft. A station with no craft tab, such as the Forge of Potential, opens on Upgrade and hides Craft, and its rows stay on Upgrade. The Forge of Potential lists an item once its own station can't take it further, so you don't risk it on a step that station makes safely. Late gear whose station can't reach the needed level stays listed. The Forge stops offering upgrades when an item reaches ★10 by default, in either crafting window. Existing gear keeps its quality. Stations that make only food or mead (the cauldron, the food preparation table, the mead ketill) show only the Craft tab. Turn it off with Crafting search, batch and tabs to get the game's window back.

- **Material recipes.** Craft flint, fine wood, resin, leather scraps, bone fragments, guck and barley flour.
- **Bulk recipes.** Make 60 fire, obsidian or carapace arrows, 15 ooze bombs, 9 bile bombs or 15 ceramic plates per batch.
- **Loot substitutes.** Craft red jute, Fenris hair, crystal, chitin, serpent scales, blue jute and a Dvergr extractor.
- **Fletching (1.3.1).** Bow arrows and crossbow bolts have their own tab at stations where you know an ammunition recipe. Fletching shares Craft's search, favorites, batch queue and nearby chest materials. Recipe links open the matching tab. Fishing bait, bombs, catapult ammunition and turret bolts stay in Craft.
- Search by recipe name or a localized ingredient name, with favorites, category filters, and Ready and Missing groups, in a list or a grid. Tankards and drinking horns appear under Other.
- Recipe rows show ingredients on one line and shorten longer lists with an ellipsis. The recipe name on hover appears beside the list.
- The detail shows the stats that apply to the output, including food health, stamina, eitr, duration and regen when present.
- Click an ingredient to see the recipes that use it, then select a recipe from that list. An upgrader resource is listed at the upgrade station. Choosing it opens an existing item's Upgrade row at that station, and never a Craft row.
- Upgrading an item at a station that upgrades past a recipe's maximum shows the game's own warning, beside Upgrade, that the attempt can fail and destroy the item. Upgrade stays off until that warning is on screen.
- Set the quantity and press **Track** on a recipe to pin it under **Tracked** on the HUD. The pin shows up to two missing materials, with a count for any others, or **ready** when you have them all. It counts your bag and eligible chests when **Use nearby chests** is on. Your character keeps up to three pins across sessions. A fourth replaces the oldest. Crafting the item counts down the quantity and clears the pin when complete. Press **Track** again to clear it yourself. Pins hide while you are dead or enemies are targeting you.
- Craft, Fletching and Upgrade retain recipe selection and scroll position when switching tabs. Gamepad navigation follows list rows and grid columns, including partial rows.
- A recipe shows its stats, the upgrade baselines, and each requirement with what you carry and what the chests near you hold, as one line.
- Hovering a recipe row, a grid tile, the detail icon or an item picked on the Upgrade, Recycle or Enchant tab shows the item card. With Equipment installed and its Compare tooltip on, the card and the recipe detail also show how the item it makes (at the quality it would have, shown with its quality star) differs from the item you wear in that slot, or the best item of its kind in your bag: green where the new item is better, red where it is worse.
- The craft amount can be typed. Digits only, from 1 to the current maximum. Enter or leaving the field applies it. Set a quantity or press Max, then press Craft to start. Press the same button, now labeled Add to queue, to add batches in order. Open the queue from the strip to see the current craft and waiting jobs, remove individual jobs, pause new starts, or clear the queue. The drawer stays responsive while a craft runs. A blocked head stays in place and shows why it cannot start. Clear uses the same cancellation as Cancel. Closing the inventory clears the queue and resets Pause. Materials already requested from shared chests still arrive in your inventory once, even when the craft is canceled.
- A PvP switch, the station level and Repair all sit at the top. Gamepad navigation follows the active crafting tab and returns to the item grid when the inventory opens.
- Crafting, building, upgrading and enchanting also use the materials in chests near you, within the chest range, and the chest you have open. Turn off Use chests for my actions to keep your own requests bag-only, including on servers that allow chest materials. A chest whose Used for crafting switch is off (set with Inventory) is left out. A chest another player's game owns is asked for and held only while a craft runs, you stay within reach of the station, and the chest is within range and holds something the craft needs. With Shared chests on (the default), a chest another player has open still supplies crafting: the server holds the chest and applies each take. On a server with Shared chests off, a chest another player has open is left out until they close it, so the counts show only what a craft can take; if a chest is opened just as you craft or build, nothing is taken and a message names the chest as in use. An idle chest that another player's game still holds is asked for first: a craft, Reroll, Ascend, Cut socket or Fuse gems waits up to three seconds after asking for it and then runs by itself, but only if you changed nothing in between (same recipe, item, amount, tab and station, window still open); a build names the chest instead and the next press places the piece where you then aim. While a craft is being paid from an idle chest, and for a second or two after, another player who tries to open that chest gets the game's "Someone else is using it"; the next press opens it with the cost already gone. Quality upgrades use the station's own upgrade craft. Reroll, Ascend, Cut socket and Fuse gems use the same chests: the bag pays first, and the rest leaves a chest your game edits only as the action runs, so a full bag does not stop it. Materials in a chest the server holds come into the bag first and need room there; they go back to that chest if the action is then not paid.
- With Auto repair at stations on, using a crafting station repairs the damaged gear it can handle. Turn it off to repair only when you choose. Without a station, Repair all repairs damaged gear whose recipe requires no crafting station.
- Gear and building repairs cost materials by default. The cost is up to 25% of each material in the gear's base recipe plus upgrades through its current quality or in the piece's build recipe. It scales with damage and rounds up. Repair uses your bag first, then chests marked Used for crafting within Chest range. Hover over Repair all for each item's cost, bag and chest counts, and any missing materials. Repairs you cannot afford are named and skipped.
- Turning Repair costs materials off makes station and building repairs free. Without a station, Repair all then uses one of each material in the level-1 recipe. Repairs in no-cost mode and through Cheats are free. Free crafting and building world modifiers also make the corresponding repairs free. Gear that can already be repaired with a missing or disabled recipe and pieces with no build materials have no material cost.
- Station reach multiplies how far you can stand from a crafting station and still use it. It changes crafting stations only, not doors or chests.

### Recycle and Enchant
- **Recycle.** Pick an item in the left list to see its quality and rarity, the result, and the exact materials and gems you get back. Press Recycle, then Confirm Recycle; with Confirm recycling off, one press recycles, except worn and action bar items, which still ask. Recycle does not enter the craft queue. The button stays off while a craft is running, and while a queued upgrade still points at this item. Quality 2 or higher items lose one quality level and return a share of that level's upgrade materials, keeping their augments, custom data, and crafter. A level above the recipe's maximum was paid with an upgrader resource: recycling it returns nothing for that level and still lowers the item by one, and the card shows that empty return before you confirm. Levels at or below the recipe maximum keep the usual returns. Quality 1 items are consumed and their socketed gems go back to your bag with their rarity. Expendable items can be recycled for their gems alone. Materials, crafted ones such as Bronze and nails included, are not listed. Trinkets and fireworks are. A variant that shares its name with another item uses that item's recipe. A stack too small for a whole batch stays listed. For recipes that make several items at once, recycling consumes whole batches. Durability does not affect returns. Equipped and hotbar items appear in the list, and equipped items are unequipped before recycling. While you work at any station, a station of the recipe's kind and level must be in reach. Stationless recipes can also be recycled from your inventory. The bag is checked for free cells and for stacks that can hold the actual return. The status line names a missing station or shows Full when the return does not fit, and those materials stay on the item. Recycle return share sets the percentage of materials returned.
- **Gear materials.** With Equipment installed, the recipe card shows when a craft uses upgraded gear, what cannot carry over, and how many gems will return to your bag. The card asks you to take off worn gear when the recipe needs it. A queued craft pauses with the new note if its donor changes before it starts or while its timer runs. A craft refused before payment stays queued and paused.
- **Locked materials.** With Inventory installed, crafting, building, planting, terrain tools, enchanting, and paid repairs leave locked bag slots alone. The recipe card names a locked ingredient when unlocking it would cover the cost. Materials fetched into the bag for a payment need room in unlocked slots. You can still use a locked item by hand or offer it at a station.
- **Enchant tab.** Torches and other expendable items cannot gain rarity or be enchanted. Wisplights are listed like other utility gear. Select gear on the left to see its quality, rarity, sockets, and bonuses. Scythes and shovels show socket controls. Select an empty socket and a gem to insert it: the gem press is the insert. **Extract** on a filled socket returns that gem. **Cut socket** adds an empty socket to eligible rarity gear with none, from its own button. **Reroll** beside a bonus runs that reroll. The group chips on Bonuses choose Random, Offense, Defense or Utility before that press. Random is used when none is chosen. With Confirm enchanting on, choosing another group re-arms the confirm. The card shows the odds. Reroll keeps rarity, other bonuses, sockets, and gems. **Ascend** on the rarity row runs the ascend and previews the next rarity, stat and slot changes, and new bonus rolls. Select a gem on the left and press **Fuse gems** to fuse three matching gems into one at the next rarity. The card shows the outcome and cost with bag and nearby chest counts. With Confirm enchanting on, the action press then a confirm runs insert, extract, cut socket, reroll and fuse. With it off, that press alone runs them. Ascend uses Confirm upgrades the same way. The footer button confirms when the setting is on. None of these enter the craft queue. Their buttons stay off while a craft is running, and on an item a queued upgrade still points at. A second press of the same action on the same item in the same moment does nothing. A confirm for a changed item does not apply. Reroll, Ascend, Cut socket, and Fuse gems can use nearby crafting chests for their materials, including steering trophies. The gems you can insert include those in nearby crafting chests, and the one you choose is taken from wherever it is. Runes and Rune Dust are retired. Needs Equipment and a usable station.

Both tabs use the same two-column layout as the recipes: the items on one side, the item and its action on the other.

### Build
- **Build costs.** Chests in reach count toward what a piece costs, as for crafting, and the game's build panel stops flashing a cost red when the chests cover what your bag lacks. The open build menu updates when chest settings change. The hammer and cultivator keep the game's own build menu, layout and behavior; its look follows Restyle game windows (Core), and the cost amounts in the build panel show a shortfall in the theme's warning color.
- **Hammer sort.** Orders the hammer's pieces by the game's own order, by name, by material or by crafting station.
- **Show piece stability.** With the hammer out, pointing at a building piece shows how far it is from collapsing, in percent. The number means the same for every material: at 0% the piece falls.
- **Repair nearby pieces.** With the hammer's Repair tool, alt-use (Shift + Interact with the default keys) repairs damaged pieces within the repair radius (10 m by default) and shows how many were repaired. A plain click repairs the piece you aim at and shows its material cost in the build HUD. Ward access, station rules, stamina, and hammer wear apply.
- **Floors.** A floor overhead (within 10 m) counts as a roof: the room under it is sheltered from rain, building pieces under it take no rain wear, and it counts as cover for resting, getting wet and fires. Fires, smelters, kilns, furnaces and refineries can be placed on floors, and floors do not wear down in the rain.
- **Auto doors.** Player-built doors open as you walk up and close once you have left. Range is measured from the doorway center. Matching wood doors, wood gates, darkwood gates, Dvergr doors, ashwood doors, iron gates and flametal gates with opposite outer hinges act as a double door when each has only the other as a matching neighbor: both open away from you and wait to close until you have left both and both doorways are clear. Closing either leaf by hand releases both until you walk away. A door you open by hand is left alone.

### Station inputs and chest feeding
Open Automation from the Automation button on the Crafting page, or from its tab in the crafting window. It lists the stations near you with contents, progress and Actions.

- Link chest, on a station's Actions, ties that station to the chest you have open. The open chest counts even when the feed list would skip it while it is open. Unlink clears the tie.
- Point at a station input to see the items you can supply in rows of up to eight icons under the prompt. White counts come from your bag, tan counts from the station's nearby chests, and gold marks what a plain Use would add. Locked bag slots and chest reserves are left out. Cooking stations, ovens, fermenters, and running smelters show the items in progress above the supplies. Matching pieces in the same state share a tile with the soonest time.
- At a cooking rack or oven food input, hold the game's alternate-use binding and press Use (Left Shift + E by default) to collect all cooked and burnt food, or fill the empty slots if nothing is ready. At the oven's fuel input the same binding fills fuel. Cooking Fill uses unlocked bag supplies and draws from the station's feed chests when Feed from chests and Use nearby chests are on. A peer with MeadWorks can hand over the station for a verified Fill. On a plain server, cooking Fill is available when your game owns the station.
- At a smelter, kiln, furnace, refinery, windmill or spinning wheel input, hold the game's alternate-use binding and press Use to fill that input from your bag. With Use nearby chests on, Fill can draw the shortfall from the station's feed chests. Fill works with Feed from chests off, including from Actions at smelters, cooking stations, ovens and fermenters. What the station cannot take stays in your bag. Presses at the same time stay within the station's remaining capacity. Aim at the fuel input to fill it with fuel. Plain Use adds one. If the station owner does not advertise bulk Fill support, the input uses the game's normal one-item action.
- A cooking station or fermenter input you add by hand is kept. Chest feeding does not replace it. A chest-fed input for a cooking rack, oven, fermenter, kiln, smelter or fireplace leaves your bag only when that station accepts it. A fermenter skips a reserved input when another base is available. Leave each item in chests is the reserve, and the chest's owner applies it when a station, including one another player is running, takes supplies from a shared chest.
- These stations' input and fuel capacity scale with Inventory's **Stack multiplier**, using the server's value in multiplayer. Without Inventory, the native limits apply. A station owned by an unrecognized or plain-game peer uses native limits. An explicit Everlit fuel capacity applies while a supported station is covered.
- Smelters, kilns and furnaces take ore and fuel from chests near them: up to five fuel and five ore every three seconds.
- Cooking stations, ovens and fermenters are filled from chests, and emptied into chests when they are done while Store station output in chests is on.
- The spinning wheel and the blast furnace working sounds are 60% quieter.
- What a smelter, kiln, furnace, refinery, windmill, spinning wheel, beehive or sap collector makes goes into a nearby chest, but only when one chest takes the whole batch. Otherwise the station does what the game does, so a batch is never split between a chest and the ground.
- Feed from chests is the main switch for feeding, cooking and storing.
- Stations are listed as Working, Busy, Ready, Stalled or Unloaded. A fermenter that can be collected shows Ready. Stalled rows name the condition stopping the station, such as missing fuel or full output. Working production stations can show the recorded recipe timer. Unloaded rows show distance and a fuel snapshot where available, and read-only, with station activity unknown. The window searches the station range from you (40 m by default), and the list holds the nearest 40 stations and 20 fires. Fires and torches are listed only while loaded, and a station inside a ward that shuts you out is not listed.
- Feed and Everlit are global settings that start at Admins. Station Actions retain owner, ward and reach checks.
- Ingredients from a craft or build that could not be finished are kept for you and handed back, also after you leave and come back.

| Station | Takes from chests | Puts output in a chest | Everlit |
| --- | --- | --- | --- |
| Smelter, kiln, furnace | Ore and fuel | Yes | Smelters only, when switched on. Kilns never |
| Blast furnace | | | Only when switched on |
| Refinery, windmill, spinning wheel, beehive, sap collector | | Yes | Eitr refineries |
| Cooking station, fermenter | What they cook or ferment | Finished food and drink | |
| Torch, fire, hot tub, oven, frost foundry | | | Yes |
| Shield generator | | | Only when switched on |

Station range sets how far from you stations are listed and how far each station reaches for chests to fill from and store output in. It also sets how far station upgrades can connect to their matching crafting station, preserving any longer native range.

### Everlit
Everlit keeps torches, fires, hot tubs, ovens, eitr refineries and frost foundries lit without fuel. Smelters, blast furnaces and shield generators are covered only if you switch them on. A covered piece needs no fuel and burns none. Its hover says "Needs no fuel" and hides the fuel count and add-fuel prompts. It runs with an empty store, and Everlit never fills or changes what is stored, so destroying the piece returns exactly what players put in. Turning a switch off brings the game's own fuel use back with the stored amount unchanged. A charcoal kiln and a frigid kiln are never covered, because their wood and ice are what they work on.

Everlit scope picks all kinds, only torches or only fires. The Snow Lantern is a torch for that scope, for torch fuel capacity, and for Night-only torches. Everlit leaves alone lists pieces to skip. Everlit inside wards only covers only what stands inside a ward. Smoke chokes Everlit fires lets a covered fire go out when its smoke cannot escape. Fuel capacity sets how much can be added by hand for every covered kind; Native keeps the game's amount. A kind with its own capacity is listed while any kind is set, and that amount is the one used for it.


### Keys
| Key | What it does |
| --- | --- |
| Ctrl+B | Toggles a free-flying camera while the hammer, hoe or cultivator is out. The movement keys fly the camera, the character stands still, the camera stops at the Build camera range, and pieces place, repair and remove anywhere inside the workbench radius it can see. |
| Alt-use (default Shift + Interact) | With the hammer's Repair tool, repairs affordable damaged pieces in range. |

## Settings

Press F8 and open the Crafting page. Every setting row has a hover tip describing its effect. Each page is feature cards in two columns. A row marked More sits under that card's More fold. The last column is the permission a setting starts with; the host or an admin can change it in game (see MeadWorks Core). Admins settings take the server's value for every player. Both Forge quality settings are always Admins. Solo players, hosts and admins can edit every setting.

Rows marked Everyone (personal) keep your own value on servers.

| Id | Name | Default | Who can change | Page | What it does |
| --- | --- | --- | --- | --- | --- |
| crafting.crafting_panel | Crafting search, batch and tabs | On | Everyone | Crafting / Stations | Adds search, batch amounts, chest counts and the Recycle and Enchant tabs to the crafting window. |
| crafting.recycle_confirm | Confirm recycling | On | Everyone | Crafting / Stations | Recycle asks for a second press before it runs. Worn and action bar items always ask. It does not enter the craft queue. |
| crafting.enchant_confirm | Confirm enchanting | On | Everyone | Crafting / Stations | The enchant row asks for a second press before it runs. |
| crafting.upgrade_confirm | Confirm upgrades | On | Everyone | Crafting / Stations | The Ascend row asks for a second press before it runs. |
| crafting.station_reach | Station reach | 2.5 | Admins | Crafting / Stations (More) | Multiplies how far you can stand from a crafting station and still use it. 1 is the game's own reach (1 to 10). Under More. |
| crafting.recycle_return_share | Recycle return share % | 50 | Admins | Crafting / Stations (More) | The share of an item's materials that recycling gives back, in percent (0 to 100). Under More. |
| crafting.craft_speed | Craft speed | 1 | Admins | Crafting / Stations (More) | Multiplies crafting and upgrade speed, with 1 keeping the current speed (0.1 to 10). Under More. |
| crafting.forge_cap | Cap Forge quality | On | Admins (fixed) | Crafting / Stations | Limits upgrades at the Forge of Potential. Off restores the game's uncapped upgrades. |
| crafting.forge_max_quality | Forge max quality | 10 | Admins (fixed) | Crafting / Stations | Highest quality the Forge of Potential can reach while Cap Forge quality is on (5 to 100). Quality 100 takes 108 seconds per attempt at normal craft speed, and the off switch allows higher qualities. |
| crafting.rested_delay | Rested delay | Native (0) | Admins | Crafting / Stations (More) | Seconds of rest before Rested is granted; 0 preserves the native delay (0 to 60). Under More. |
| crafting.hammer_sort | Hammer sort | Vanilla | Everyone | Crafting / Building | The order of the pieces in the hammer's menu: the game's own, by name, by material or by crafting station. |
| crafting.build_camera_key | Build camera key | Ctrl+B | Everyone | Keys / Crafting | Toggles a free-flying camera while the hammer, hoe or cultivator is out. |
| crafting.build_camera_range | Build camera range | 30 | Admins | Crafting / Building | How far the camera can fly from the player, in meters (5 to 50). It stops at the edge. |
| crafting.repair_cost | Repair costs materials | On | Admins | Crafting / Repair | Gear and building repairs use part of the recipe. Off makes station and building repairs free and restores the one-per-material cost for repair without a station. |
| crafting.repair_on_open | Auto repair at stations | On | Everyone (personal) | Crafting / Repair | Repairs eligible damaged gear as you open a station and pays any material cost. Manual Repair and Repair all still work when off. |
| crafting.nearby_repair | Repair nearby pieces | On | Admins | Crafting / Repair | Alt-use with the hammer's Repair tool repairs affordable damaged pieces in range. |
| crafting.repair_radius | Repair radius | 10 | Admins | Crafting / Repair (More) | How far that repair reaches, in meters (1 to 50). Under More. |
| crafting.auto_doors | Auto doors | On | Everyone | Crafting / Building | Doors open as you walk up to them and close once you have left. |
| crafting.auto_doors_range | Auto door range | 1.5 | Everyone | Crafting / Building (More) | How near you must be for a door to open, in meters (0.5 to 8). Under More. |
| crafting.automation_chests | Use nearby chests | On | Admins | Crafting / Automation | Crafting, upgrading, enchanting, and repairs also use materials in nearby crafting chests. |
| crafting.automation_player_chests | Use chests for my actions | On | Everyone (personal) | Crafting / Automation (More) | Lets your crafting, building, upgrading, enchanting, repairs, and station presses draw from nearby chests when the server allows it. Automatic station feeding keeps its own setting. |
| crafting.automation_chest_range | Chest range | 30 | Admins | Crafting / Automation (More) | How far from you a chest can be and still be used, in meters (5 to 64). Advanced. Shown only without Inventory, which has the same setting for both modules. |
| crafting.automation_master | Feed from chests | On | Admins | Crafting / Automation | Feeds smelters, furnaces, kilns, cooking stations, ovens and fermenters from chests, including fuel added to torches, hearths and campfires. Also enables output storage. Manual Fill is available with automatic feeding off. |
| crafting.automation_output | Store station output in chests | On | Admins | Crafting / Automation | Everything a station makes goes into a chest near it, cooked food and drink included. Otherwise finished food and drink stay on the station. Feed from chests must be on. |
| crafting.automation_panel | Automation (Open button) |  | Everyone | Crafting / Automation | Opens the automation window, which lists the stations near you with contents, progress and Actions. |
| crafting.automation_station_range | Station range | 40 | Admins | Crafting / Automation (More) | How far from you stations are listed, and how far each station reaches for chests to fill from and store output in, in meters (10 to 100). Also how far station upgrades connect; longer native ranges are preserved. Under More. |
| crafting.automation_leave | Leave each item in chests | 0 | Admins | Crafting / Automation (More) | Leaves this many of each item in each chest when feeding stations or tames (0 to 100). The owner applies the reserve when granting station supplies from a shared chest. Under More. |
| crafting.kitchen_rate | Kitchen rate | 1 | Admins | Crafting / Stations (More) | Multiplies cooking, fermentation and sap collection speed together with seasonal rates (0.1 to 10). Under More. |
| crafting.kitchen_no_burn | Food never burns | Off | Admins | Crafting / Stations (More) | Keeps cooked food from turning into coal while leaving already burned food unchanged. Under More. |
| crafting.tames_from_chests | Tames eat from chests | Off | Admins | Crafting / Automation (More) | Hungry tames eat accepted food from accessible direct chests within their eating range. Under More. |
| crafting.honey_rate | Honey rate | 1 | Admins | Crafting / Stations (More) | Multiplies honey production speed together with the season, with 1 keeping the current rate (0.1 to 10). Under More. |
| crafting.everlit | Everlit | Off | Admins | Crafting / Everlit | Covered stations stay lit without fuel and burn none of the fuel that is in them. |
| crafting.everlit_scope | Everlit scope | All | Admins | Crafting / Everlit (More) | What Everlit keeps lit: torches, fires, hot tubs, ovens, refineries and frost foundries, or only torches, or only fires. Under More. |
| crafting.everlit_leave | Everlit leaves alone | empty | Admins | Crafting / Everlit (More) | Torches and fires Everlit never keeps lit. Use the game's internal piece names with commas between them. Under More. |
| crafting.everlit_ward_only | Everlit inside wards only | Off | Admins | Crafting / Everlit (More) | Everlit keeps only what stands inside a ward. Under More. |
| crafting.everlit_smoke_choke | Smoke chokes Everlit fires | On | Admins | Crafting / Everlit (More) | A fire kept lit by Everlit still goes out when its smoke cannot escape. Under More. |
| crafting.night_torches | Night-only torches | Off | Admins | Crafting / Building (More) | Keeps player-placed torches, including the Snow Lantern, from burning during the day. Under More. |
| crafting.everlit_stations | Lit stations |  | Admins | Crafting / Everlit | Opens the list of the three switches below. Under More. |
| crafting.everlit_smelters | Everlit smelters | Off | Admins | Crafting / Everlit (More) | Everlit keeps this kind running without fuel. In the Lit stations list. |
| crafting.everlit_blast_furnaces | Everlit blast furnaces | Off | Admins | Crafting / Everlit (More) | Everlit keeps this kind running without fuel. In the Lit stations list. |
| crafting.everlit_shields | Everlit shield generators | Off | Admins | Crafting / Everlit (More) | Everlit keeps this kind running without fuel. In the Lit stations list. |
| crafting.everlit_capacity | Fuel capacity | Native (0) | Admins | Crafting / Everlit (More) | How much fuel a covered station holds, 0 to 1000; 0 keeps the native amount (the game's capacity times Stack multiplier for refineries, smelters and blast furnaces). A kind with its own capacity set uses that. Under More. |
| crafting.everlit_torches_capacity | Torch fuel capacity | Native (0) | Admins | Crafting / Everlit (More) | Fuel capacity, 0 to 1000; 0 preserves the native amount. Listed under More only while one of these rows is off its default. |
| crafting.everlit_fires_capacity | Fire fuel capacity | Native (0) | Admins | Crafting / Everlit (More) | Fuel capacity, 0 to 1000; 0 preserves the native amount. Listed under More only while one of these rows is off its default. |
| crafting.everlit_hot_tubs_capacity | Hot tub fuel capacity | Native (0) | Admins | Crafting / Everlit (More) | Fuel capacity, 0 to 1000; 0 preserves the native amount. Listed under More only while one of these rows is off its default. |
| crafting.everlit_ovens_capacity | Oven fuel capacity | Native (0) | Admins | Crafting / Everlit (More) | Fuel capacity, 0 to 1000; 0 preserves the native amount. Listed under More only while one of these rows is off its default. |
| crafting.everlit_refineries_capacity | Refinery fuel capacity | Native (0) | Admins | Crafting / Everlit (More) | Fuel capacity while covered, 0 to 1000. Native uses the game's capacity times Stack multiplier. Listed under More only while one of these rows is off its default. |
| crafting.everlit_smelters_capacity | Smelter fuel capacity | Native (0) | Admins | Crafting / Everlit (More) | Fuel capacity while covered, 0 to 1000. Native uses the game's capacity times Stack multiplier. Listed under More only while one of these rows is off its default. |
| crafting.everlit_blast_furnaces_capacity | Blast furnace fuel capacity | Native (0) | Admins | Crafting / Everlit (More) | Fuel capacity while covered, 0 to 1000. Native uses the game's capacity times Stack multiplier. Listed under More only while one of these rows is off its default. |
| crafting.everlit_shields_capacity | Shield fuel capacity | Native (0) | Admins | Crafting / Everlit (More) | Fuel capacity, 0 to 1000; 0 preserves the native amount. Listed under More only while one of these rows is off its default. |
| crafting.everlit_frost_foundries_capacity | Frost foundry fuel capacity | Native (0) | Admins | Crafting / Everlit (More) | Fuel capacity, 0 to 1000; 0 preserves the native amount. Listed under More only while one of these rows is off its default. |

Crafting search, batch and tabs, Hammer sort, Auto doors, Auto door range, and Build camera key start at Everyone. On a server, the rest start at Admins and take the server's value.

## Known limits

- After a server crash, a craft paid from a shared chest can leave you with the crafted item while the chest gets its materials back, as with a rollback in the plain game.
- If a station's owner disconnects during a remote bulk Fill, that batch can be lost, as with the plain game's add.
- With Shared chests off, an idle chest held by another player's game, or by no one, is counted before it can be taken from: the first craft waits for it and the first build names it. On a dedicated server a chest that no player's game holds cannot be handed over until the server gives it to a nearby player, which takes a few seconds; until then a craft from it ends with the chest named as in use and nothing taken.
- Switching Shared chests on while players are in the world shares the chests that are already loaded once they are closed and every ready player can share. Until then each stays the game's own, and is left out while another player has it open. A chest with a take-all grant from the game stays native until the world session ends. A server that starts with Shared chests on shares each chest when it first loads.
- The wait for an idle chest ends after three seconds without an answer. If the game of the player who holds the chest freezes for longer than that, the craft ends with the chest named as in use and nothing taken; the next press works.
- A chest left marked open by a player who crashed or left is counted again once a player's game holds it and that player crafts, builds or opens the crafting window near it, or opens and closes the chest.
- A smelter on a raised wooden deck falls under the game's own building physics, since it needs stronger support than wood gives off the ground. Give it a stone or iron-reinforced base, or use a floor at ground level.
- When a supported crafting interface owns the recipe panel, it keeps its layout. MeadWorks recipes and station automation still work.
- The Enchant tab is locked unless Equipment is installed.
- Smelters, blast furnaces and shield generators are not covered by Everlit until you switch them on.
- A charcoal kiln and a frigid kiln always use up their wood and ice.
- Stations that are not loaded cannot be switched from the Automation list.
- A craft or build that would take materials from chests is refused, with nothing taken, while your character cannot keep a refund.
- A station puts its output into a chest only when one chest has room for the whole batch.
- Shared chests and chest preferences are set in Inventory. Without Inventory installed, saved exclusions still apply.

## Compatibility

Needs Core at exactly the same suite version. MeadWorks clients can join servers without MeadWorks and use other mods. A MeadWorks server refuses only a missing, wrong-version or mismatched MeadWorks install. Solo players, hosts and admins retain control of every setting; settings at Everyone stay each player's own.

## Install

Install with a mod manager, or put `meadworks.crafting.dll` in `BepInEx/plugins`. Install Core as well. Install on each player who wants it, and on the server for admin settings and permissions.

## License

MIT. Copyright (c) 2026 expDARE.

Existing worlds: old per-object Feed and Everlit flags remain in saves and are ignored. Previously disabled stations now follow global settings. Retired cooking, smelter-feed and per-fire-switch config entries are ignored.
