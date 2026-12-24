# MeadWorks Travel

A searchable full map, selectable portal destinations, transport markers and a weather line under the minimap. Configure the module on the Travel page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Pin groups](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Travel/01-pin-groups.png)
![Hover card](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Travel/02-hover-card.png)
![Separated pin labels](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Travel/03-separated-pin-labels.png)
![Portal naming](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Travel/04-portal-naming.png)
![Connected portal](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Travel/05-connected-portal.png)

## [What it does](https://github.com/ExtraPotions/MeadWorks/wiki/Travel)

### [The full map](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Map#the-full-map)

- **The full map.** The full map has a side panel, and the map fills the rest of the screen inside one frame.

### [Fewer pins when zoomed out](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Pins#fewer-pins-when-zoomed-out)

- **Fewer pins when zoomed out.** Your ordinary pins hide once the map is zoomed out past a point you set, so a map full of pins stays readable.

### [Pin clusters](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Pins#pin-clusters)

- **Pin clusters.** Pins that overlap on screen fold into one badge with their most common icon and a count, and their names hide.

### [Weather and clock](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Map#weather-and-clock)

- **Weather and clock.** A line under the minimap shows the day and time, with the name of the environment actually applied to the local player.

### [Portals, boats and carts](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Pins#portals-boats-and-carts)

- **Portals, boats and carts.** A portal you have been near shows its tag on the map and the minimap.

### [Ships and paved roads](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Ships#ships-and-paved-roads)

- **Ships and paved roads.** On board, the HUD can show ship speed and hull health.

### [Ship gates](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Ships#ship-gates)

- **Ship gates.** Two signed pillar pairs can carry a ship from one berth to the other.

### [Picking a portal](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Portals#picking-a-portal)

- **Picking a portal.** Step into a portal and the full map opens with a mark on each portal open to you.

### [Quick portals](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Portals#quick-portals)

- **Quick portals.** Portal waits rise with distance.

### [Pets and carts through portals](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Portals#pets-and-carts-through-portals)

- **Servers without MeadWorks.** On a server without MeadWorks, or without its Travel module, nothing there can move them safely.
- **Animals.** An animal comes when it is tamed, follows you, and is within 10 meters of you in any direction as you step in.
- **Cart.** Only the cart hitched to you comes.
- **When something stays.** When there is no good spot at the exit, the animal or the cart stays at the portal you left and one short message says so.
- **Nothing moves before you arrive.** A crash, a lost connection, death, another portal, logging out or switching this off on the way leaves everything at the portal you left.
- **Other players.** An animal that another player's game is running comes too when that player has MeadWorks Travel: their game hands it over with everything it last wrote, so no feeding, name or health is lost.

### [Keys and clicks](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Map#keys-and-clicks)

- **Ping crosshair.** Sends the game's ping at the first thing you aim at within 200 meters, up to once a second.
- **Map pins.** Double-click places a pin. Click a pin for its name, distance, Ping, Remove, Edit, Track and Undo. Ctrl+click crosses it off.

## [Settings](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-Settings)

Press F8 and open the Travel page.

| Id | Name | Default |
| --- | --- | --- |
| travel.crosshair_ping_key | Ping crosshair | None |
| travel.portal_travel | Portal travel | Pick on map |
| travel.portal_management | Portal management |  |
| travel.quick_portals | Quick portals | On |
| travel.portal_shortest_wait | Shortest portal wait | 0.5 |
| travel.portal_far_range | Far portal range | 10,000 |
| travel.portal_companions | Bring pets and carts | On |
| travel.portal_effects | Portal effects | 50% |
| travel.ship_gates | Ship gates | Off |
| travel.ship_gate_crossing | Ship gate crossing |  |
| travel.ship_propulsion | Ship propulsion | 1 |
| travel.ship_steering | Ship steering | 1 |
| travel.paved_road_bonus | Paved-road bonus (%) | 10 |
| travel.map_restyle | Restyle full map | On |
| travel.map_pin_names | Map pin names | On |
| travel.map_pin_size | Map pin size | 48 |
| travel.map_pin_travel | Map pin travel | Off |
| travel.map_pin_hide_zoom | Hide pins beyond zoom | 0.15 |
| travel.pin_clusters | Cluster map pins | On |
| travel.clock_24h | 24-hour clock | On |
| travel.transport_markers | Transport markers | On |

## Known limits

[Travel FAQ](https://github.com/ExtraPotions/MeadWorks/wiki/Travel-FAQ)

## Compatibility

Supported map and minimap mods keep the panels they control. When another mod controls the full map, choose your portal destination in a separate window. Dismissing it keeps it closed.

Needs MeadWorks Core at the same suite version. MeadWorks clients can join servers without MeadWorks and can use other mods on MeadWorks servers. Joining is refused only for a missing, wrong-version or mismatched MeadWorks install on a MeadWorks server. This mod adds no console commands.

## Install

Install with a mod manager, or put `meadworks.travel.dll` in `BepInEx/plugins`. Install Core as well. Install on each player who wants it, and on the server for shared settings and portal access.

## License

MIT. Copyright (c) 2026 expDARE.
