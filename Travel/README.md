# MeadWorks Travel

A searchable full map, selectable portal destinations, transport markers and a weather line under the minimap. Configure the module on the Travel page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Pin groups](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Travel/01-pin-groups.png)
![Hover card](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Travel/02-hover-card.png)
![Separated pin labels](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Travel/03-separated-pin-labels.png)
![Portal naming](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Travel/04-portal-naming.png)
![Connected portal](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Travel/05-connected-portal.png)

## What it does

### The full map
The full map has a side panel, and the map fills the rest of the screen inside one frame.

- The panel has Pins, Places and Players tabs, a search box, ten kind cells in two rows of five (Home, Portals, Bosses, Dungeons, Camps, Resources, Graves, Vehicles, Players and My pins) with a count on each, jump buttons for Me, Home, Grave and the tracked pin, the pin list grouped by kind, and the options: Visible to other players, Shared map when a cartography table gave pins, Pin names and Pin size.
- A cell shows or hides that kind. An off cell still counts its pins. Chartmaker dungeon entrances, camps and tar pits follow their own kinds. The All / n of m button shows all kinds, and a second press restores your previous selection.
- Pins lists every kind. Places lists portals, dungeons, camps, vehicles and graves. Players lists who is on the map and says when nobody else is visible. The tracked pin is first in its group and gold. Each group counts every match and shows up to 20 pins with an overflow count. When the server runs MeadWorks Dungeons, a short reset countdown appears in the row for pins near supported entrances. The map shows one readable countdown per entrance and can place it on a merged count badge. Bloodtrail shows the seconds it has left.
- A click on a row centers the map on that pin. A crossed-off pin is struck through. Jump to Me recenters on you. Home goes to the bed you respawn at, or the nearest bed or home pin when none is set. Home, Grave and Tracked center on that pin even if its kind is hidden. Hover over an unavailable jump to see why.
- Double click places a pin and opens a small box for its name and icon. A click on a pin shows its name, position and distance, with Ping and Remove. Ctrl+click crosses a pin off, or takes over a pin another player shared.
- Edit on that card changes the name and icon of a pin you placed. Checked-off pins stay checked off, and a shared pin keeps its owner. Cancel leaves the pin as it was.
- Undo brings back the last pin removed from the card or with right click. Only the latest removal is kept, and it lasts until you leave the world.
- Track marks one pin. It is drawn in gold, slightly larger, on the map, the minimap and the compass. Pin names stay inside the full map and clear of cards and strips. While a tracked pin is off the minimap it sits on the rim in gold. Track again, or Stop tracking, clears it. The last grave is unchanged.
- Map pin travel is off by default. Turn it on to give players **Go here** on visible pin cards. The trip checks the world's portal rules, including boss fights that block portals, carried items and whether you are on a ship or cart. Inventory's Portals take all items can override the world's cargo restriction. It uses the game's teleport loading and floor checks.
- With Map pin travel off and Cheats loaded, an eligible player can use the Cheats **Go here** action and then **Return** in the Cheats window’s Player tab. The return point lasts for the current world session.
- The legend, cursor biome and position, and scale are at the lower left. Equipment's Wisplight trail appears as dots that fade over the same 60 seconds as the world motes. The map keeps its zoom buttons and input hints.
- Pin and portal names use Valheim’s text filter in the lists and in search. The game's other clicks and keys work as before.
- With Equipment's Great drop alerts on, fresh Legendary or better loot leaves a star in its rarity color on your map and minimap, with either full map style. The star disappears when the loot is picked up or despawns, or after ten minutes. These stars are private, last only in the current session, and leave ordinary pin clicks available.

### Fewer pins when zoomed out
Your ordinary pins hide once the map is zoomed out past a point you set, so a map full of pins stays readable. Pins you have crossed off always stay. The pin you are placing, naming or picking from the list stays in sight.

### Pin clusters
Pins that overlap on screen fold into one badge with their most common icon and a count, and their names hide. Zooming out merges more of them; zooming in splits them, and fully zoomed in every pin shows. A selected or focused badge turns gold. Pointing at a badge lists its pins nearest first; pointing at a row brings that pin out with its name, clicking the badge keeps the list open and clicking a row zooms to that pin. Where the names of nearby pins would overlap, one name shows: the selected pin first, then your own pins, then the nearest.

### Weather and clock
A line under the minimap shows the day and time, with the name of the environment actually applied to the local player. Native Rain shows Rain rather than Clear. With World, it also shows the season, using a separate row when it would be wider than the minimap, and the next native or MeadWorks forecast such as `Next: Gentle Rain in 4:10`. The current weather name shows here only when a MeadWorks environment is not applied; World shows that weather and warnings in its panel to the left.

### Portals, boats and carts
A portal you have been near shows its tag on the map and the minimap. Its marker updates when another player renames it. A boat or cart you built, sailed or pulled shows where you left it, with the game's icon and its name. A label set on that vehicle is used when it has one. The mark updates when you leave the vehicle or it unloads, and it is removed if the vehicle is destroyed. These marks last for the current world and are not written into the map save. Transport markers, on the Travel page, turns them on or off.

Claimed beds you have seen get their own Owned bed pins. Travel remembers them with your character for that world and clears stale pins once it can confirm the bed was destroyed or changed owners.

### Ships and paved roads
On board, the HUD can show ship speed and hull health. Ship propulsion and Ship steering both start at 1, the game's usual sail, paddle and rudder response. Logging out aboard a ship remembers your spot on its deck. When the ship can be found and loaded on your next login in that world, you return to that spot, even if it moved. If the ship is unavailable or you saved a newer logout point with Travel disabled, the game uses its normal login point.

### Ship gates

Ship gates are off by default. Build two pillars on either side of each berth with native wood or stone pieces. For a route named Sound, place signs reading `Ship gate: Sound 1L` and `Ship gate: Sound 1R` at one berth, then `Ship gate: Sound 2L` and `Ship gate: Sound 2R` at the other. Label left and right as you face the direction a ship should travel through the gate. Use letters, numbers, hyphens or underscores for the route name and keep the berth clear of other boats and structures.

Turn on **Ship gates** on the Travel settings page. Stop a native ship anywhere between the pillars and choose **Open** on **Ship gate crossing**. In solo play or as the host, open it while aboard to cross with the ship. If you joined a MeadWorks server, open it from dry shore near the ship. Remote crossings leave players ashore and require both berths to be clear of active wards. Other players near the ship need to be on dry ground. Put loose cargo in the hold before crossing. The hold and any riders must pass the world’s portal item rules, including Inventory’s Portals take all items setting. The server loads distant berths as needed. In the plain game the pillars and signs are ordinary building pieces.

The hold and any rider crossing with the ship follow the world's portal item rules, including **Portals take all items**. If the item rule blocks a crossing, the message identifies the inventory to check. A refusal stays on screen and says why. After a crossing, or if the move is rolled back, the hold returns to the owner it had before the crossing.

The Paved-road bonus (%) defaults to 10. Jog and run faster and use less running stamina while on paved ground. The bonus does not apply on floors, aboard ships, while swimming or in the air.

### Picking a portal
Step into a portal and the full map opens with a mark on each portal open to you. Click a mark, or a row in the panel, to go there. Tags no longer pair portals: any portal can send you to any other one you are allowed to use, and its tag is simply what it is called on the map and in the list.

- The panel has a search box and lists your favorites, then the remaining portals from nearest to farthest with their distances. The star on a row marks a favorite; favorites are saved with your character, separately for each world, and their marks carry a gold ring.
- The world's portal cargo rules apply unless Inventory's Portals take all items overrides them. The black screen and the delay before a portal can be used again are the base game's, and Quick portals sets the wait.
- Close the map and nothing happens. Being moved away from the portal also closes it.
- A portal has one of three access settings. Public, which a freshly built portal has, is open to all players. Private is for its owner alone, plus solo players, the host and admins. Admin is for admins alone.
- A portal's owner is the account that built it, so every character on that account owns it. The server notes the owner when the portal is built.
- A portal that already stood before the server first ran this version of Travel has no owner. It stays Public. The account that built it can claim it by changing access while standing in it; otherwise only a solo player, the host or an admin can change its access.
- The panel shows the access of the portal you are standing in. Its owner can switch it between Public and Private there, and an admin can choose any of the three for any portal.
- While the map is open the list keeps itself current: a portal that someone closes, opens, builds, renames or removes shows up as it is within a few seconds.
- A portal closed to you is left off the list, stays dark, and shows the game's no-access text when you step into it. Its hover text names the access setting when that is not Public.
- In multiplayer the server or host keeps its own record of every portal's owner and access, and approves each trip and each access change from that record. An approved trip uses the portal you chose the destination from. Travel must be installed on the server for this. Without it there, portals behave as in the base game and you can still join.
- When picking a destination, the departure respects wards around the source. In solo and for the listen host, a ward over the landing spot can also refuse the trip, even if that area is unloaded.
- Portal travel, on the Travel page, chooses between Pick on map and the base game's Tag pairing, and in multiplayer the world uses the server value. When an admin keeps the setting at Admins and chooses Tag pairing, players use the game’s matching-tag portals and portal access modes are off.
- The host or an admin can open Portal management with Manage on the Travel page to search the portal list, change access or assign a new owner by account ID.
- Portal pieces from other mods are included: anything carrying the game's portal component is listed.
- With TargetPortal loaded, it handles portal entry and destination selection. Travel's ordinary transport markers still show on the map.

### Quick portals
Portal waits rise with distance. A fully loaded destination can skip the black screen and use a wait starting at 0.5 seconds. A trip needing loading keeps the black screen and the game's two-second delay before placement, then holds at the destination for 0.5 seconds nearby, rising to the native six-second hold at 10,000 meters (eight seconds total). Ground and objects must still pass the game's checks; loading can take longer and the native 15-second floor fallback stays unchanged. These timing gates are the same solo and on a dedicated client.

Skipping the fade also requires five seconds of uninterrupted residence in the destination's reference zone and its surrounding active, loaded sectors. Newly entered areas and destinations outside that area keep the black screen for the whole trip.

Portal effects starts at 50% and scales fire, light, hum and swirl. At 0% those effects are off. At 100% they are at the game’s usual strength.

### Pets and carts through portals
With **Bring pets and carts** on, the tamed animals that follow you and the cart you pull arrive beside you after a portal trip. You go first. Once you stand at the exit and it has loaded, the game that owns the world moves each of them once, to a spot that was checked first: your own game when you play alone or host, the server otherwise. It works with the game's own portals, the portal map and quick portals, between far portals and between portals in the same area. Dying, beds and admin teleports bring nothing.

- **Servers without MeadWorks.** On a server without MeadWorks, or without its Travel module, nothing there can move them safely. Pets and the cart stay at the portal you left, exactly as in the plain game, and a loaded cart never stops your trip there.
- **Animals.** An animal comes when it is tamed, follows you, and is within 10 meters of you in any direction as you step in. It arrives on ground that holds still at your level, with room for its whole body, still following, with its health, name, level, hunger and saddle. An animal somebody rides, one that follows nobody or another player, and summons the world does not keep stay as the game has them.
- **Cart.** Only the cart hitched to you comes. Its load follows the rule of your bag: if the world or that portal refuses an item in it, or its chest is open, you get the game's own message that you cannot teleport and nobody goes. The game unhitches it as you step in, as always. It arrives upright with its handles at you, on level ground under its whole body, clear of anything built, and is hitched to you again when the game allows it there.
- **When something stays.** When there is no good spot at the exit, the animal or the cart stays at the portal you left and one short message says so. The same goes for an animal somebody mounted, and a cart whose chest was opened or that was hitched by someone else, while you were on the way.
- **Nothing moves before you arrive.** A crash, a lost connection, death, another portal, logging out or switching this off on the way leaves everything at the portal you left. Once moved, each one stands at its checked spot and the world saves it there.
- **Other players.** An animal that another player's game is running comes too when that player has MeadWorks Travel: their game hands it over with everything it last wrote, so no feeding, name or health is lost. An animal or a cart run by a player without it stays, and so do animals another game runs while two players online share your character's name. A cart you pulled comes the same way when a player near the portal you left has taken over running it, unless they have opened its chest or hitched it.
- Wards, boss fights and worlds without portals stop the trip as they always do. Players can switch this off for themselves, and an admin can lock it for everyone.

### Keys and clicks

| Input | What it does |
| --- | --- |
| Ping crosshair (unbound) | Sends the game's ping at the first thing you aim at within 200 meters, up to once a second. With the map disabled, the game shows nearby pings in the world. |
| Double click on the map | Places a pin and opens its name and icon box. |
| Click a pin | Shows its name, position and distance, with Ping, Remove, Edit, Track and Undo. |
| Ctrl+click a pin | Crosses the pin off, or brings it back. |
| Click a row in the pin list | Centers the map on that pin. |
| Click a kind cell | Shows or hides that kind of pin. |
| Step into a portal | Opens the map with a mark on each portal open to you. |
| Click a portal mark or a portal row | Starts the trip to that portal. |
| Click the star on a portal row | Adds that portal to your favorites, or takes it out. |

## Settings

Press F8 and open the Travel page. Every setting row has a hover tip describing its effect. Each page is feature cards in two columns. A row marked More sits under that card's More fold.

| Id | Name | Default | Default permission | Page | What it does |
| --- | --- | --- | --- | --- | --- |
| travel.crosshair_ping_key | Ping crosshair | None | Everyone | Keys / Travel | Sends the game's ping at the spot under the crosshair, within 200 meters. |
| travel.portal_travel | Portal travel | Pick on map | Admins | Travel / Portals | Pick on map: stepping into a portal opens the map and you choose where to go among the portals open to you. Tag pairing: base-game portals, linked two by two through matching tags. |
| travel.portal_management | Portal management |  | Host or admins | Travel / Portals | Opens Manage to search portals and change access or ownership. |
| travel.quick_portals | Quick portals | On | Everyone | Travel / Portals | Scales portal waits with distance and keeps the game's loading checks. Skipping the black screen needs a fully loaded destination and five seconds in its reference zone. |
| travel.portal_shortest_wait | Shortest portal wait | 0.5 | Everyone | Travel / Portals | Minimum wait, or minimum hold after placement on loading trips (0.1 to 8 seconds, capped at the native hold). Loading can take longer. |
| travel.portal_far_range | Far portal range | 10,000 | Everyone | Travel / Portals | The distance in meters at which the game's full wait applies (100 to 20,000). |
| travel.portal_companions | Bring pets and carts | On | Everyone | Travel / Portals (More) | Tamed animals following you within 10 meters and the cart you pull arrive beside you after a portal trip. On a server without MeadWorks Travel they stay behind, as in the plain game. Under More. |
| travel.portal_effects | Portal effects | 50% | Everyone | HUD / World | Scales portal fire, light, hum and swirl from 0% (off) to 100% (the game's normal effects), in steps of 5%. On the HUD page. |
| travel.ship_gates | Ship gates | Off | Admins | Travel / Ships and roads | Allows a stopped ship and its hold to cross between paired gates. |
| travel.ship_gate_crossing | Ship gate crossing |  | Host and joined MeadWorks players | Travel / Ships and roads | Opens the crossing confirmation at a paired gate. On a remote server, stand ashore near the stopped ship. |
| travel.ship_propulsion | Ship propulsion | 1 | Admins | Travel / Ships and roads | Multiplies each ship's sail and paddle force, from 0.5 to 2 (1 keeps its original force). |
| travel.ship_steering | Ship steering | 1 | Admins | Travel / Ships and roads | Multiplies each ship's rudder response and steering force, from 0.5 to 2 (1 keeps its original steering). |
| travel.paved_road_bonus | Paved-road bonus (%) | 10 | Admins | Travel / Ships and roads | Increases jog and run speed and reduces running stamina use on paved terrain by this percent (0 to 20; 0 disables it). |
| travel.map_restyle | Restyle full map | On | Everyone | HUD / Map | Draws the full map with the MeadWorks side panel: search, filters and the list of pins. Off gives the game's own map back. On the HUD page. |
| travel.map_pin_names | Map pin names | On | Everyone | HUD / Map | Writes the names of pins on the map. On the HUD page. |
| travel.map_pin_size | Map pin size | 48 | Everyone | HUD / Map | How large pins are drawn on the map, in pixels (32 to 64). On the HUD page. |
| travel.map_pin_travel | Map pin travel | Off | Admins | Travel / Map | Adds Go here to visible pin cards on the restyled map. Go here uses the same cargo check, including Inventory's Portals take all items override. |
| travel.map_pin_hide_zoom | Hide pins beyond zoom | 0.15 | Everyone | HUD / Map | Hides your ordinary pins once the map is zoomed out past this point. Lower hides them sooner; 1 never hides them. Pins you have crossed off always stay. On the HUD page. |
| travel.pin_clusters | Cluster map pins | On | Everyone | HUD / Map | Pins that overlap on screen are drawn as one badge with a count. On the HUD page. |
| travel.clock_24h | 24-hour clock | On | Everyone | HUD / HUD | Shows the time as 14:30 rather than 2:30 PM. On the HUD page. |
| travel.transport_markers | Transport markers | On | Everyone | HUD / World | Shows a discovered portal's tag, and the last place you left a boat or cart you built or used. On the HUD page. |

The kind cells on the full map choose which pins show (Home, Portals, Bosses, Dungeons, Camps, Resources, Graves, Vehicles, Players and My pins) and keep that choice; they have no rows on the settings page. MeadWorks syncs settings. The host or an authorized admin can set each settings row to Admins or Everyone in game. Portal travel, Map pin travel, Ship propulsion, Ship steering, Ship gates and Paved-road bonus (%) use a world-wide value under either permission. Other rows use each player’s own value under Everyone and the server value under Admins. Solo players can edit every row.

## Known limits

- Hide pins beyond zoom affects only the five ordinary pin icons. Boss, portal, death, player and other special pins keep their own rules.
- The weather line is one of the minimap text lines. It shows only while the MeadWorks HUD and its Minimap text switch are on, both on the HUD page.
- Players, pings, shouts, event areas and area pins are never grouped.
- Tracking keeps one destination on the map, minimap and compass. It leaves the last-grave marker unchanged.
- Picking a portal needs the map. In a world played without one, portals pair by tag as in the base game, and a pair that includes a portal closed to you stays shut.
- The portal picker is used with the mouse.
- Ownership follows the account as the server sees it. An account that plays the same world once over Steam and once over crossplay, or hosts it and later joins it on a dedicated server through crossplay, may be seen as two owners.
- Transport markers are remembered for the current world only. A boat or cart you have not built, sailed or pulled is not marked.
- Pets and the cart arrive a moment after you: about a second alone, a little longer on a server. If you walk more than 6 meters from the exit before it has loaded, they stay at the portal you left.
- Pets and the cart stay behind on a server without MeadWorks Travel, and so does an animal or a cart that the game of a player without it is running.

## Compatibility

Supported map and minimap mods keep the panels they control. When another mod controls the full map, choose your portal destination in a separate window. Dismissing it keeps it closed.

Needs MeadWorks Core at the same suite version. MeadWorks clients can join servers without MeadWorks and can use other mods on MeadWorks servers. Joining is refused only for a missing, wrong-version or mismatched MeadWorks install on a MeadWorks server. This mod adds no console commands.

## Install

Install with a mod manager, or put `meadworks.travel.dll` in `BepInEx/plugins`. Install Core as well. Install on each player who wants it, and on the server for shared settings and portal access.

## License

MIT. Copyright (c) 2026 expDARE.
