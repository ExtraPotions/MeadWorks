# MeadWorks Skills

Forsaken powers can run passively and grow with every defeat of their boss. The inventory gains tabs for perks, catch records, achievements, trophies and texts. Settings are on the Skills page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Passive powers hud](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Skills/01-passive-powers-hud.png)
![Achievements](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Skills/02-achievements.png)
![Trophies](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Skills/03-trophies.png)
![Texts tab](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Skills/04-texts-dream.png)

## What it does

### Passive Forsaken powers
An earned Forsaken power can run as a passive even when another power is selected. A boss counts for you when you are within the kill credit range as it dies. On a server, the server checks that the boss died where the report says before it counts.

Attuned powers and skill perks count toward the shared stat caps with gear. A passive can reduce each of fire, frost, lightning and poison damage by up to 75%, and gear can take the combined reduction to 90%. Attuned Eikthyr uses 60 points of the 75% run, jump and swim stamina caps at level 1. The native effect of a timed cast applies separately.

At level 1, Moder gives 50% frost resistance, the Queen gives 50% poison resistance, Yagluth gives 50% lightning resistance and Fader gives 50% fire resistance. The elemental resistance percentages below include that native resistance where it applies.

- **Attuning.** Open the Trophies tab of the inventory and switch Attune on or off for each earned power. Your most recently attuned powers run, up to the Attuned power limit (3 by default, 0 for unlimited). Switching another power on at the limit switches off the oldest attunement. Picking a power at its stone attunes it as the newest and keeps your other choices. A saved choice outside the running limit reads Over limit. The selected power also says Ready or counts down its cooldown.
- **Mastery.** Each power has seven levels. Level 1 is the power itself. Each further defeat of its boss, counted for your character, raises the level by one, up to level 7. Hover a power in the Trophies tab or an attached boss trophy at its stone to see whether you have earned it, your kills, its level, the bonuses you have now and what the next level adds, an active buff's tooltip shows that same level and those bonuses, and its HUD row shows the level after the power's name with those bonuses under it. While a power's buff is active, its Trophies power row also shows the buff's own details. This works while the crafting window covers the HUD effects column. Mastery bonuses come on top of the power:

| Power | Level 2 | Level 3 | Level 4 | Level 5 | Level 6 | Level 7 |
| --- | --- | --- | --- | --- | --- | --- |
| Eikthyr | Run stamina -5% | Jump stamina -5% | Speed +3% | Run stamina -5% | Stamina regen +10% | Speed +3% |
| The Elder | Woodcutting speed +10% | Mining speed +10% | Tool stamina -5% | Woodcutting speed +10% | Mining speed +10% | Tool stamina -5% |
| Bonemass | Health regen +5% | Poison resist 50% | Health regen +10% | Stagger buildup -5% | Poison resist 75% | Health regen +15% |
| Moder | Frost resist 75% | Swim speed +5% | Frost resist stays at 75% | Swim stamina -10% | Cold stamina regen +10% | Swim speed +10% |
| Yagluth | Eitr regen +5% | Lightning resist 60%. Fire, frost, poison and spirit resist 10% | Eitr regen +10% | Eitr +1/s | Lightning resist 75%. Fire, frost, poison and spirit resist 25% | Eitr regen +15% |
| The Queen | Health regen +5% | Carry weight +25 | Poison resist 75% | Eitr regen +5% | Carry weight +50 | Health regen +10% |
| Fader | Damage +3% | Health, stamina and eitr regen +5% | Damage +3% | Carry weight +25 | Health, stamina and eitr regen +5% | Damage +3%. Fire resist 60%, other damage resist 10% |
| Frozen King | Frost resist 50% | Cold stamina regen +5% | Frost resist 75% | Health regen +5% | Speed +3% | Health regen +10% |

A tool that both chops and mines gets the larger of its two bonuses, never both.

- **Effects list.** With Passive powers HUD on, your passive powers are rows in your active effects, each with the power's icon and name, in the game's own order. An attuned power reads Active. The power you picked at the altar reads Ready or counts down its cooldown. Each row shows the power's mastery level after its name and, on a smaller line under it, the mastery bonuses, such as "Health regen +15%, Poison resist 75%".
- **Strength.** Mastery bonuses are always at full strength.

### Saved with the character
- **Attunements.** Your choices and their order are saved with your character and follow it to any world or server. A newly earned power is attuned by default. Earning another power or lowering the limit leaves your choices saved. Raising the limit brings the older attunements back.
- **Mastery.** Each power's kill count is saved on the character too, with a receipt for each counted boss death, so one death never counts twice.
- **On a server.** A MeadWorks server checks boss kill credit and controls the attune limit. Your local limit applies in solo play, when you host, and on servers without MeadWorks. A stricter server limit pauses the oldest excess attunements until the limit allows them to run again. Passive Forsaken powers starts at Everyone.

### Existing characters
The first time Skills loads a character, a Forsaken power it already holds from the game counts as earned at level 1. Each defeat after that adds one level. Earlier kills are not counted back from the game's statistics. A power you had switched off under the old passive settings starts unattuned on characters without a saved choice for it.

### Admin
Grant all, for a solo player, the host or an admin, gives your own character every boss power and leaves mastery you already earned in place. Reset progression clears that character's mastery counts, attunement choices and kill receipts, and it asks first. Both are disabled for non-admin clients and leave the game's own powers and the world's boss progress alone. There is no per-boss give or reset.

### Skill gains
While Pickups and skill gains is on (HUD page), a skill that reaches a new level adds one row to the pickup feed: the skill, the progress that filled the level, and the percent left to the next level. The row keeps adding while that skill levels again before it fades. Experience that stays inside the same level is quiet. The game's own level-up message still appears. The row reads the skill after the game has applied the gain, so a skill raised on the way to something else is included. A player who had the earlier Show skill gains row off gets Pickups and skill gains switched off once, on the first start after the update.

### Skill perks

Open **Perks** in the inventory to see skill levels and hover for their effects. The 24 base-game skills gain 2.5 effective skill points at each milestone (25, 50, 75 and 100), up to the game's cap of 100. The four added skills save their levels and progress with your character. Each uses the same milestones.

- **Sailing.** Train for every 10 seconds you steer a ship moving at least 1 m/s. Each milestone adds 2.5% sail force while you steer, up to 10%.
- **Foraging.** Train by picking wild resources such as berries and mushrooms. Crops that already grant Farming experience still train Farming. Each milestone cuts sneaking stamina cost by 2.5%, up to 10%.
- **Husbandry.** Train by petting a tamed animal that takes no commands, at most once per minute per character. Each milestone adds 2.5 effective Riding points, up to 10 bonus points and a total effective level of 100.
- **Defense.** Train by successfully blocking attacks. Each milestone cuts blocking stamina cost by 2.5%, up to 10%.

### Skill catch-up

Catch up starts on. When a skill falls below its highest recorded whole level, it earns twice the usual training progress until it reaches that level again. This includes the four added skills. Death applies the game's usual skill loss, and an existing character's current levels are recorded when it loads.

### Chopping and mining

- **Timed strikes.** Hit the same standing tree or mineable rock or vein with the right tool 0.9–1.3 seconds after your previous hit to deal 15% more damage. The final chop sends the log along the horizontal direction of the blow.
- **Rich finds.** About 5% of mineable rock and vein sections are rich. When you break a rich section with a pickaxe and it yields drops, it gives one extra copy of a normal drop. Each section can yield its find once.

### Fishing

- **Bite and tension.** A valid bite with the right bait shows **Bite**. Once a fish is hooked, the pickup feed shows tension in 20-point steps. Reeling raises tension faster while the fish fights or the line snags on terrain. Higher-quality fish build tension faster under strain, and Fishing skill slows it. Release reel to lower tension, or reposition if you see **Snag**. At 100% tension the fish escapes. Bite, Snag and tension prompts use Core's **Pickups and skill gains** setting.
- **Sooner bites.** A fish in reach of a float that carries bait it takes waits half as long before it looks at the floats again, so it notices yours in about half the usual time. The chance that it picks the float, the hook, the fight, stamina and the catch are the game's own. The moment a pull would hook the fish, the player holding the rod hears a short click, wherever the float is. The click is the same every time. With World's Fishing Wind the two multiply: a quarter of the usual wait. With Equipment, a float that Tidecaller's Cast has attuned counts over its wider reach and with any bait the fish knows, exactly where the fish may pick it. The speed-up runs on the game that moves the fish, so a fish another player's game moves follows that player's setting.
- **Catch log.** The inventory tab shows how many fish of each kind you have landed and the highest quality caught, saved per character. A fish counts when it enters your bag. If your bag was full when you reeled it in, you have 30 seconds to free space and pick that fish up.

### Progressive powers
Forsaken powers grow with your progress. For each boss defeated beyond the one that grants the power (any boss that grants a guardian power counts, Hildir's minibosses do not), the power lasts longer, its effects get stronger and its cooldown gets shorter. The percentages per boss sit under More, and the Forsaken powers list on the Trophies tab shows the Effect, Duration and Cooldown bonus you have now. The powers that grant a resistance (Bonemass, Yagluth) or sailing control (Moder) grow only in duration and cooldown, because their effect has fixed steps.

Casting an attuned power gives the timed effect with its progression bonuses. Mastery applies while the power is attuned. Switching off attunement during a cast leaves the timed effect running for its remaining duration.

### Inventory tabs
Perks and Catch log sit in the inventory's tab row. The **Skills tabs in the inventory** switch shows or hides the three tabs below.

- **Achievements.** Six categories (Bosses, Exploration, Creatures, Gathering, Crafting & food and Building), each with its progress. Filter by All, In progress, Done or Tracked, and switch Track on for up to three unfinished achievements. The ones you track stay on the character and show under Tracked on the HUD. Finishing one leaves a short completion line, then drops it. Tracking a fourth releases the one you tracked first.
- **Trophies.** Every trophy you can collect, with filters for All, Bosses, Collected and Missing, and a search box. A trophy you have not collected stays unnamed in search, unless it is a boss you have already seen. Choose a collected trophy to see its name, where its creature lives and its base drop chance. With Creatures installed, a button opens the creature's page. The Forsaken powers with their Attune switches are below the trophies.
- **Texts.** The runestones, the raven's messages and the dreams you have found, in groups with a search box. Reading a runestone records where it stands, and Show on map marks it in that world. Texts found earlier without a place stay listed until you read them again.

The Inventory skills key opens Achievements in the inventory or, when a supported interface controls crafting, in a separate window. It has no key by default; set one on the Keys page. It does nothing while you are dead, teleporting or in a menu, and if the inventory is already open it only switches the tab.

## Vitals

The Vitals section of the Skills page changes how fast stamina and eitr come back, what actions spend, what food gives, and the health and stamina you have before food. Every slider starts on the game's own number. Leaving it there changes nothing. They start at Admins, so on a server the server's values apply to everyone; a solo player and the host still choose their own.

## Settings

Press F8 and open the Skills page. Every setting row has a hover tip describing its effect. Each page is feature cards in two columns. A row marked More sits under that card's More fold. The Vitals rows sit together in the Vitals section. The last column is the permission a setting starts with; the host or an admin can change it in game (see MeadWorks Core). Admins settings take the server's value for every player. Solo players, hosts and admins can edit every setting.

| Id | Name | Default | Who can change | Page | What it does |
| --- | --- | --- | --- | --- | --- |
| skills.passive_powers | Passive Forsaken powers | On | Everyone | Skills / Powers | The Forsaken powers you have attuned work all the time, with the mastery bonuses you have earned. |
| skills.passive_kill_range | Kill credit range | 50 | Admins | Skills / Powers (More) | How near you must be when a boss dies to be counted in the kill, in meters (10 to 200). Under More. |
| skills.attune_limit | Attuned power limit | 3 | Admins | Skills / Powers (More) | How many passive powers can be active at once (0 to 9; 0 is no limit). Under More. |
| skills.grant_all_powers | Grant all | Grant | Solo, host or admin | Skills / Powers | Gives your character every boss power. Mastery you earned stays. Solo players, hosts and admins can use it. |
| skills.reset_progression | Reset progression | Reset | Solo, host or admin | Skills / Powers | Clears this character's boss mastery, attunement and kill receipts after you confirm. Solo players, hosts and admins can use it. |
| skills.hud_powers | Passive powers HUD | On | Everyone | HUD / HUD | Lists your passive powers among your effects on the HUD. On the HUD page. |
| skills.catch_up | Catch up | On | Admins | Skills / Skills | A skill below its highest level trains twice as fast until it is back there. Death still takes the game's own share. |
| skills.fish_bite | Fish bite sooner | On | Admins | Skills / Skills | A fish near a float with bait it takes notices it in about half the time, and a short sound plays when one bites. The hook chance, the fight and the catch stay the game's own. |
| skills.progressive_powers | Progressive powers | On | Admins | Skills / Powers | A Forsaken power grows with every boss defeated beyond the one that grants it. |
| skills.progressive_effect | Effect per boss, % | 10 | Admins | Skills / Powers (More) | How much stronger a power's effect gets for each further boss, in percent (0 to 50). Under More. |
| skills.progressive_duration | Duration per boss, % | 10 | Admins | Skills / Powers (More) | How much longer a power lasts for each further boss, in percent (0 to 50). Under More. |
| skills.progressive_cooldown | Cooldown cut per boss, % | 5 | Admins | Skills / Powers (More) | How much shorter a power's cooldown gets for each further boss, in percent (0 to 20). Under More. |
| skills.skills_screen_key | Inventory skills key | None | Everyone | Keys / Skills | Opens Achievements in the inventory or, when a supported interface controls crafting, in a separate window. |
| skills.skills_screen | Skills tabs in the inventory | On | Everyone | Skills / Skills | Adds the Achievements, Trophies and Texts tabs to the inventory. |
| skills.stamina_regen | Stamina regen | 1 | Admins | Skills / Vitals (More) | How fast stamina comes back, times the game's rate (0 to 3). Under More. |
| skills.stamina_delay | Regen delay | 1 | Admins | Skills / Vitals (More) | How long stamina and eitr wait before they start coming back, times the game's wait (0 to 3). Under More. |
| skills.eitr_regen | Eitr regen | 1 | Admins | Skills / Vitals (More) | How fast eitr comes back, times the game's rate (0 to 3). Under More. |
| skills.stamina_use | Stamina use | 1 | Admins | Skills / Vitals (More) | Multiplies the stamina that running, jumping, dodging, swimming, sneaking, blocking, attacks and tools spend (0 to 3). 1 is the game's own cost. Each action's own row multiplies this one and is listed only while any of those rows is not 1. Under More. |
| skills.run_stamina | Run stamina | 1 | Admins | Skills / Vitals (More) | How much stamina running spends, times the game's cost (0 to 3). Listed under More only while one of these rows is off its default. |
| skills.jump_stamina | Jump stamina | 1 | Admins | Skills / Vitals (More) | How much stamina jumping spends, times the game's cost (0 to 3). Listed under More only while one of these rows is off its default. |
| skills.dodge_stamina | Dodge stamina | 1 | Admins | Skills / Vitals (More) | How much stamina dodging spends, times the game's cost (0 to 3). Listed under More only while one of these rows is off its default. |
| skills.swim_stamina | Swim stamina | 1 | Admins | Skills / Vitals (More) | How much stamina swimming spends, times the game's cost (0 to 3). Listed under More only while one of these rows is off its default. |
| skills.sneak_stamina | Sneak stamina | 1 | Admins | Skills / Vitals (More) | How much stamina sneaking spends, times the game's cost (0 to 3). Listed under More only while one of these rows is off its default. |
| skills.block_stamina | Block stamina | 1 | Admins | Skills / Vitals (More) | How much stamina blocking spends, times the game's cost (0 to 3). Listed under More only while one of these rows is off its default. |
| skills.base_health | Base health | 25 | Admins | Skills / Vitals (More) | Health before food, in health points (1 to 200). The slider rests on the game's own base. Under More. |
| skills.base_stamina | Base stamina | Native player base (50 in the current game) | Admins | Skills / Vitals (More) | Stamina before food, in stamina points (1 to 300). The slider rests on the game's own base. Under More. |
| skills.attack_stamina | Attack stamina | 1 | Admins | Skills / Vitals (More) | How much stamina a weapon attack spends, times the game's cost (0 to 3). Listed under More only while one of these rows is off its default. |
| skills.tool_stamina | Tool stamina | 1 | Admins | Skills / Vitals (More) | Multiplies stamina spent on building and attacks marked as home items by the game, such as hammer or hoe work (0 to 3). Listed under More only while one of these rows is off its default. |
| skills.food_health | Food health | 1 | Admins | Skills / Vitals (More) | Food health multiplier (0.05 to 3). Under More. |
| skills.food_stamina | Food stamina | 1 | Admins | Skills / Vitals (More) | Food stamina multiplier (0 to 3). Under More. |
| skills.food_eitr | Food eitr | 1 | Admins | Skills / Vitals (More) | How much eitr a food gives, times the game's amount. 1 is the game's own amount (0 to 3). Under More. |
| skills.food_duration | Food duration | 1 | Admins | Skills / Vitals (More) | How long a food lasts, times the game's time (0.05 to 3). Under More. |
| skills.food_eat_again | Eat again | 0.5 | Admins | Skills / Vitals (More) | The share of a food's time still left at which it can be eaten again (0 to 1). 0.5 is halfway. Higher means sooner. Under More. |
| skills.food_slots | Foods eaten at once | 3 | Admins (fixed) | Skills / Vitals (More) | How many foods can be eaten at once (1 to 5). 3 is the game's own count. Each eaten food shows on the HUD effects panel. Under More. |

Settings at Admins use the server's values while connected. Solo players, hosts and admins retain edit access. HUD, inventory tabs, keys and the passive-power switch start at Everyone.

## Known limits
- Food scaling applies to the foods in the game, on the ground and in players' inventories. Foods stored in a chest, and foods that another mod adds later, can keep their old values until the next time the values are applied. If another mod also changes food values, the later change can be overwritten.
- Attack and Tool stamina scale the final equipment cost without changing weapon data. Weapon tooltips still show the unscaled attack cost.

- Skill gain rows use the pickup feed. They stay hidden while Pickups and skill gains is off.
- Catch up stores each skill's highest level on the character. Resetting that skill, or a world that clears skills, forgets it. Death still uses the game's own loss.
- Texts found before this version have no place recorded. They stay under Texts until you read them again, and Show on map works for runestones read since.
- A power the game does not have in this world shows as Unavailable and takes no attunement slot.
- A food already eaten picks up a new food multiplier on its next tick, about a second later.
- Eaten foods show on the MeadWorks HUD effects panel under the minimap: one tile each, in the order eaten, at every Foods eaten at once value. Lowering the count, or removing the mod, leaves every saved food on the character.
- No separate food row is drawn. With the HUD's Effects switch off, eaten foods have no tiles: the Stats tab still lists every one, and a Food cell that holds that food, or is empty, still shows its time. With the MeadWorks HUD off, the game's own HUD draws its three food icons. Supported HUD replacements control food and power displays.
- When a supported crafting interface controls the inventory tabs, the Skills shortcut opens a separate window for perks, the catch log, achievements, trophies and texts. Supported HUD replacements control food and power displays.

## Compatibility

Needs MeadWorks Core at the same suite version. MeadWorks clients can join servers without MeadWorks and can use other mods on MeadWorks servers. Joining is refused only for a missing, wrong-version or mismatched MeadWorks install on a MeadWorks server. This mod adds no console commands.

## Install

Install with a mod manager, or put `meadworks.skills.dll` in `BepInEx/plugins`. Install Core as well. Install on each player who wants it, and on the server for admin settings and permissions.

## License

MIT. Copyright (c) 2026 expDARE.
