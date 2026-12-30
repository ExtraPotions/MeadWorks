# MeadWorks World

Four seasons with changing landscapes and growth, biome weather and forecasts, flexible bed use, raid timing and server settings. Configure the module on the World page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Gentle rain](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/World/02-gentle-rain.png)
![Thunderstorm](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/World/03-thunderstorm.png)
![Spring](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/World/04-spring.png)
![Summer](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/World/05-summer.png)
![Fall](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/World/06-fall.png)
![Winter](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/World/07-winter-exposure-retake.png)

## [What it does](https://github.com/ExtraPotions/MeadWorks/wiki/World)

### [Seasons](https://github.com/ExtraPotions/MeadWorks/wiki/World-Seasons#seasons)

- **Winter floes.** In winter, groups of the game's shelf ice on deep water are solid: you can stand on them, jump across and climb from the water. Boats push them aside without damage, and items left on them go into a floating cargo crate before they melt. Nothing can be built on them. Winter floes is an admin switch, on by default. On a server without MeadWorks World the floes are only for show. Winter water keeps its icy tint.
- **Winter cold.** Winter adds Cold during the day and Freezing at night outside dungeon interiors and the Ashlands.
- **Winter snow.** In winter, snow settles on roofs and on floors and beams left under the open sky, and beach sand pales toward snow. Both grow as winter deepens and go as it ends. Anything under a roof stays clear.
- **New season notice.** The first morning of a new season shows one center message, such as "Summer begins".
- **Crop growth.** Crops take 1.0 times as long to grow in spring, 0.8 in summer, 1.0 in fall and 2.0 in winter.

### [What a season changes](https://github.com/ExtraPotions/MeadWorks/wiki/World-Seasons#what-a-season-changes)

- **Production speed.** Smelters, furnaces, kilns, spinning wheels, windmills, fermenters, beehives and cooking stations work faster or slower.
- **Harvest yield.** Berries, mushrooms, herbs and other pickables give more or less.
- **Fuel burn rate.** Fires, cooking stations and the smelter family burn fuel faster or slower.
- **Weather weights.** Makes kinds of weather more or less likely, as pairs such as `Winter=Snow:3`.
- **Raid chance and raid events.** Each raid lasts a random 3-10 minutes, chosen by the server and shared with everyone.
- **Trader stock.** What Haldor and Hildir sell in each season, as `Season=item:price` entries. `-item` removes an item.
- **Night length and light.** How long nights are in each season, how bright each season is, and the color of its light as `RRGGBB`.

### [Season looks](https://github.com/ExtraPotions/MeadWorks/wiki/World-Seasons#season-looks)

- **Season looks.** Ground, terrain and foliage take the season's colors, and the minimap follows them.

### [Built-in season profile](https://github.com/ExtraPotions/MeadWorks/wiki/World-Seasons)

- **Built-in season profile.** Rates multiply progress: summer production takes 0.8 times the native duration.

### [Season presets](https://github.com/ExtraPotions/MeadWorks/wiki/World-Presets#season-presets)

- **Quick start.** Copy `default.json` in `BepInEx/config/MeadWorks/seasons`, give the copy a new name, change the values you want, then type that name, without `.json`, into Season preset.

### [Worn footpaths](https://github.com/ExtraPotions/MeadWorks/wiki/World-Land#worn-footpaths)

- **Worn footpaths.** Repeated walks over wild grass in the Meadows and Black Forest can leave a dirt footpath.

### [Returning surface deposits](https://github.com/ExtraPotions/MeadWorks/wiki/World)

- **Returning surface deposits.** Fully mined obsidian, giant armor and swords, flametal spires, and Deep North shore ice can return at their original sites, including biome edges.
- **Maintenance hour.** Off by default. Surface deposits return only during one hour of the server's clock, 4 in the morning unless an admin picks another.
- **Maintenance preview.** An admin button on the World page counts the spent surface deposits within 1,500 m: which would return now, which wait and why. It changes nothing.

### [Room sound](https://github.com/ExtraPotions/MeadWorks/wiki/World-Land#room-sound)

- **Room sound.** Rooms, halls, and caves have a slight echo.

### [Weather](https://github.com/ExtraPotions/MeadWorks/wiki/World-Weather#weather)

- **Fishing Wind.** A wandering fish waits half as long before it approaches a fishing float in its biomes.
- **Rich Fog.** Each pickable gives one more item where this weather is on, crops included.
- **Fair Sailing.** Ships under sail get 25% more sail force.
- **Dead Calm.** Ships under sail get half the sail force. Rowing is unchanged.
- **Gale.** You are 10% slower, and ships under sail get 25% more sail force.
- **Weather lead-in.** In the last 90 seconds before the forecast weather arrives, the sun, the horizon fog, the clouds and the sway of trees lean toward it. A look only. Weather lead-in under More is your own switch.

### [Beds, altars and trophies](https://github.com/ExtraPotions/MeadWorks/wiki/World-Nights)

- **Torches, braziers and Snow Lanterns are fires.** A lit, player-built standing torch, wall torch, brazier or Snow Lantern counts as a fire within the campfire's heat radius: it keeps you warm, gives Rested under shelter, serves a sheltered bed and dries Wet, like a campfire.
- **Sleep without setting spawn.** Use an unclaimed bed, another player's bed, or your own old bed to sleep without changing ownership or your spawn point.
- **Sleep while wet, Sleep near enemies.** Admins can let a bed accept a Wet player, or a player with enemies nearby.
- **Players in bed to skip night (%).** The server chooses 1 to 100%, default 100% (native behavior).
- **Day length.** The server picks how long a day lasts: Short (20 min), Standard (30 min, the game's own), Long (45 min) or Very long (60 min). A change takes effect at once and keeps the day number and the time of day.
- **Claim beds without a roof.** Alternate use can claim a bed or set your spawn point without a roof.
- **Nearby bed respawn.** With Faster nearby bed respawn on, if you die within 128 m of your saved bed spawn, the initial wait to respawn there is capped at two seconds.
- **Status effects across logout.** Rested, Wet, and poison keep their remaining duration in character data, including across worlds.
- **Altar offerings from inventory.** A boss altar takes its offering straight from your inventory when you use it.
- **Raid banner.** A raid shows its name and the time left under the compass.

### [Smoother play on servers](https://github.com/ExtraPotions/MeadWorks/wiki/World)

- **Release objects of disconnected players.** (on): when a player leaves, the creatures, boats, carts and open chests their game was running are freed at once, so nothing stays frozen or stuck.
- **Keep recent terrain loaded.** Up to four areas stay loaded briefly after death or a long visit.
- **Arrival object budget (ms).** Object creation during a loading screen or teleport is spread across updates. 0 keeps the game's usual schedule.
- **Filter dungeon layer updates.** The server sends players outside a dungeon less about what is inside it, and players inside less about what is outside.
- **Coalesce tiny movement updates.** Very small movements are left out until they add up.
- **Loading times.** The Loading times button on the World page shows how long this computer's last few game starts, world loads and portal arrivals took. Nothing is sent anywhere.
- **World trouble report.** The host or an admin can list the problems their game has logged since the world loaded, such as missing prefabs, broken objects and unknown calls. It changes nothing.

### [Raids](https://github.com/ExtraPotions/MeadWorks/wiki/World-Nights)

- **Raids.** Raids last a server-chosen 3-10 minutes.

## [Preset format](https://github.com/ExtraPotions/MeadWorks/wiki/World-Presets)

- **Preset format.** One JSON object per preset file.

## [Settings](https://github.com/ExtraPotions/MeadWorks/wiki/World-Settings)

Press F8 and open the World page.

## Known limits

[World FAQ](https://github.com/ExtraPotions/MeadWorks/wiki/World-FAQ)

## Compatibility

MeadWorks clients can join servers without MeadWorks and can use other mods. On a MeadWorks server, only a missing, wrong-version or mismatched MeadWorks installation is refused. Keep Core and the installed MeadWorks modules at the same suite version on the server and its players.

## Install

Install with a mod manager, or put `meadworks.world.dll` in `BepInEx/plugins`. Install Core as well. Install on the server and every player.

## License

MIT. Copyright (c) 2026 expDARE.
