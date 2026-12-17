# MeadWorks Creatures

Elite creatures with mutations, boss aspects, new creatures for dungeons and biomes, hordes, and a creature compendium. Configure the module on the Creatures page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Boss altar](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Creatures/02-boss-altar.png)
![Compendium](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Creatures/03-compendium.png)
![Boss compendium](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Creatures/04-boss-compendium.png)
![Elite nameplate](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Creatures/05-elite.png)

## What it does

### Elite creatures
A creature that spawns can be an elite. An elite has a level from 1 up to its difficulty preset's cap (Mild 3, Normal 3, Hard 7, Brutal 8; Custom uses Max elite level) on top of the game's stars, and carries mutations. Each level adds health, damage and drops and reduces damage taken. Elite loot multipliers share a ×5 cap per roll. By default, an elite has twice the base health at level 1, three times at level 2 and four times at level 3. Each level adds 25% of base damage and one set of drops and cuts damage taken by another 15 percentage points, up to a total reduction of 90% before mutation effects. After those effects, a hit that was not fully blocked still deals at least 10% of the damage it started with. Nameplates have three centered rows: space-separated mutation names in their group colors; the level star before the localized creature name, followed by tame status and the game's alert indicator; then the thin health bar. Creatures without mutations have no mutation row, and plain creatures show their name over health. Boss repeat-defeat stars also appear before the boss name, with boss health and aspects keeping their own HUD rows. Elites also have a body tint and a slightly larger body by level, and effect tells for auras, trails and death bursts. Elites keep their health percentage across saves. A base-game creature loaded without Creatures keeps that percentage of its ordinary maximum health.

- **How often.** Elite difficulty is Off, Mild, Normal, Hard, Brutal or Custom. Mild is a 5% chance with half the mutations and levels up to 3. Normal is 15% with levels up to 3. Hard is 25% with 125% of the mutations and levels up to 7. Brutal is 40% with 150% of the mutations and levels up to 8. Custom uses Elite chance %, Max elite level, the level weights and the mutation count under Advanced. Only Custom shows those controls. With Elite levels follow boss kills on, the highest elite level starts at 1 and rises as the world defeats its bosses: the first boss opens level 2, and Normal reaches level 3 after the fifth. When a first boss kill raises the cap for new elites, everyone in the world sees a message in the upper left with the new maximum level. Repeat kills, rejoining and changing difficulty are silent.
- **Levels and mutations.** An elite of level 1 to 8 carries 1, 2, 3, 4, 4, 5, 5 or 6 mutations. A mutation has a lowest level, and some only roll in certain biomes. Mutations never touch player items, containers or dropped items.
- **Tint.** The body tint comes from the group of the first mutation: red for Combat, teal for Movement, steel for Defensive, violet for Aura, orange for On death, blue for Elemental, pink for Tricks and green for Beneficial.
- **Skeleton surprise.** Enabled Ossuary fighters and the Crypt Headsman join the game's skeleton raid: each regular skeleton spawn has an even chance to be one of them, with at most one Headsman alive at a time, the raid keeps its native limit of 20, and the raid elite limit covers them. Their spawn switches control which fighters can appear.
- **Raid rosters.** After the spawn biome's boss is defeated, a share of a raid's regular spawns arrives as stronger kin: Ossuary fighters and the Crypt Headsman with the Bonemass army's skeletons, Draugr archers and a Draugr Elite with its draugr, Greydwarf Stonecasters with greydwarfs, Ulvs and Fenrings with drakes, Fenrings and a Cultist with wolves at night, Fuling archers with fulings, a Seeker Soldier with seekers, Charred Warlocks and a Fallen Valkyrie with the charred, Charred Warlocks with the charred twitchers, and dual-wielding Krigen and a Hexen with the Jotun. Raids keep their native limits. Custom creatures follow their spawn switches.
- **Raid elites.** No elites or mutations before the spawn biome's boss is defeated in the world. After that a raid can field one elite, plus one for every two bosses defeated (up to five), across waves and peers; saving and reloading does not refill the allowance. Deep North bases count once the Frozen King is defeated. The Ocean has no boss and stays plain.
- **Last wave.** In a raid's last third, groups grow by one and spawns come faster, within the same limits.
- **Never elite.** Bosses, training dummies, the freed prisoners of the Deep North, the Shadows, the Fallen Warrior, the Charred Gatewright and the Cairn Ulv.
- **Tamed elites.** A tamed elite keeps its level and mutations but drops no elite loot. Only the mutations that suit a tame act, and they hit only its enemies. Tamer's Friend still grants its health aura when the carrier is tamed. The young of a tamed elite are elite too, each mutation with half the chance (Offspring inherit elite).
- **Rewards.** Mutations that pay out when you kill (Eitr Font, Stamina Well, Swift Slayer, Reprieve) pay only the player who lands the kill, within 100 m.
- **Gem drops.** With Equipment’s gem sockets enabled, a boss has a 20% chance to drop a gem and a wild elite has an 8% chance by default. Set Gem boss drop chance % and Gem elite drop chance % on the Equipment page.

### Difficulty by world day

Enable **Difficulty grows with days** to make creatures stronger as the world ages. The default curve adds 5% every 10 full world days, up to +100%. Day 50 gives +25% and day 100 gives +50%. The Creature Compendium shows the current bonus when you open a creature entry.

The bonus multiplies health and damage after the usual scaling, including repeat boss stars. It multiplies the chance for an eligible new creature to roll elite, up to 100%, and increases eligible drops. Elite and boss loot multipliers share a ×5 cap per roll, even with day difficulty off. The day bonus leaves trophies and gems alone. Bosses still have at most six aspects. Changing the setting or loading the world without MeadWorks removes the day bonus without changing a creature's remaining health fraction.

### Mutations
The Compendium has a searchable Mutations page with every name, group color, effect, lowest elite level and allowed biomes. Effects use the Compendium's duration format, such as 1 min 30 s for Trainer. Hover or focus a Compendium mutation row for its full name and effect. Tough, Fast and Regen use neutral steel text; the other names use the group tints above. The nameplate toggle hides the mutation row without hiding stars or tame status.

Elites can roll 133 mutations. Their level and biome determine which mutations are available, and each group has a fixed share of eligible rolls. Tough (50% more health), Fast (30% faster) and Regen (heals 1% of its health a second) are separate from the eight mutation groups. Existing elites with Treadless keep it.

**Combat**

| Mutation | What it does |
| --- | --- |
| Savage | 25% more damage, attacks 15% faster. |
| Rending | Hits cause a stacking bleed, up to 3 stacks. |
| Venomous | Hits add poison worth 20% of the hit over 6 s. |
| Frostbitten | Hits slow the target 20% for 4 s. |
| Cleaving | Swings pass 40% of their damage to one more target within 2.5 m. |
| Crushing | Blocked hits cost the blocker 15 extra stamina. |
| Hamstring | Hits slow the target 50% for 3 s. |
| Executioner | 50% more damage against targets below 30% health. |
| Opening Strike | Its first hit of a fight deals double damage. |
| Flurry | Every fourth attack hits for 1.2 times damage. |
| Sundering | Hits make the target take 20% more damage for 5 s. |
| Rampant | 8% more damage for every hit in a row, up to 5 times. |
| Spiteful | Gains 40% damage for 6 s after being shot. |
| Piercing | Ignores 30% of the target's armor. |
| Whiplash | Attacks reach 1.5 m further but deal 10% less damage. |
| Bloodscent | 30% more damage against bleeding targets. |
| Concussive | Every fifth hit staggers the target, at most once per 15 s. |
| Snagging | Hits slow 40% for 5 s and root the target for 1.5 s. |
| Frenzied | After dealing 100 damage in a fight, attacks 20% faster for 8 s. |
| Duelist | 35% more damage to its current target, 35% less to anyone else. |
| Hushing | 25% chance per hit to muffle the target's hearing for 6 s. |
| Silencing | 25% chance per hit to block magic and guardian power for 4 s. |
| Blinding | 25% chance per hit to darken the target's vision for 4 s. |
| Mad | 25% faster but 20% less health. |
| Devouring | Swallows smaller wild creatures, one per elite level. Each meal makes it larger, stronger and slower. After two meals it hunts players. |
| Corrodent | Hits that get through double armor wear and remove another 2% of the affected piece's maximum durability. |

**Movement**

| Mutation | What it does |
| --- | --- |
| Lunging | Leaps 8 m at its target every 8 s. |
| Blinker | Teleports 6 m behind its target every 10 s. |
| Stampede | Every 12 s charges for 2 s with 60% more speed and heavy knockback. |
| Strafing | 30% faster while circling within 4 m of its target. |
| Ambusher | Its first strike deals 50% more damage. |
| Burrower | Once, at 40% health, moves 5 m away. |
| Skybound | Jumps twice as high. |
| Wallrunner | Climbs slopes up to 70 degrees, 50% faster on steep ground. |
| Swimmer | Swims twice as fast. |
| Treadless | 15% faster. |
| Shadowstep | Dashes 5 m away after a hard hit, every 10 s. |
| Pursuer | Notices and tracks targets from 120 m. |
| Tumbler | After 3 hits in 4 s, rolls aside and is untouchable for 0.4 s. |
| Glider | 50% more movement speed while airborne, including flight. No bonus on the ground or while swimming. |
| Skirmisher | After each attack, backs off for 1 s at 40% more speed. |

**Defensive**

| Mutation | What it does |
| --- | --- |
| Bulwark | Takes 30% less damage from the front. |
| Thorned | Reflects 10% of melee damage taken and shoves the attacker. |
| Shielded | A shield worth 20% of its health, recharging 12 s after the last hit. |
| Stoneskin | Takes 20% less slash and pierce damage but 10% more blunt. |
| Gristle | Removes 5 damage from every hit it takes. |
| Deflecting | 25% of ranged hits do no damage. |
| Second Wind | Once, at 25% health, heals 30% of its health over 4 s. |
| Last Stand | Once, at 10% health, cannot drop below 1 health for 3 s. |
| Resolute | Never knocked back, and not staggered above 50% health. |
| Wary | Backstab bonus against it is cut by 60%. |
| Hardy | Burn, poison and frost on it last half as long. |
| Dug In | Takes 40% less damage after standing still for 3 s. |
| Adaptive | Gains 15% resistance per hit to the damage type that last hit it, up to 45%. |
| Unyielding | Slows, roots and stagger on it are 50% weaker. |
| Leeching | Heals 15% of the damage it deals, and 1% of its health a second when idle. |
| Grieving | Takes 25% less damage for 10 s when an ally within 15 m dies. |
| Reflex | Fully blocks its first melee hit, then again every 10 s. |
| Plated | Physical armor of 6 plus 2% of its health, doubled while unhurt. |

**Aura**

| Mutation | What it does |
| --- | --- |
| Rallying | Allies within 12 m deal 15% more damage. |
| Pestilent | Poisons players within 6 m and leaves poison clouds as it walks. |
| Dread | Players within 10 m regain stamina 25% slower. |
| Warding Hum | Allies within 10 m take 15% less damage. |
| Renewing | Allies within 8 m heal 1% of their health a second. |
| Quickening | Allies within 12 m move 15% faster. |
| Withering | Players within 5 m deal 15% less damage. |
| Vigil | Allies within 8 m cannot be staggered. |
| Grim Pall | Players within 8 m regain health 50% slower. |
| Numbing | Players within 8 m attack 15% slower. |
| Veiled Pack | Creatures hostile to the pack within 12 m see 40% less far. |
| Pack Instinct | 10% more damage per ally within 10 m, up to 40%. |
| Shared Pain | Takes a quarter of the damage dealt to allies within 6 m. |
| Sanguine | Allies within 10 m heal 10% of the damage they deal. |

Leeching and Sanguine heal from a direct hit. Poison and burning ticks carry no attacker, so they pay no heal.

**On death**

| Mutation | What it does |
| --- | --- |
| Volatile | Bursts after 1.2 s for 40 damage in a 4 m radius. |
| Brood | Splits into 2 weaker copies that split once more, and drop nothing. |
| Death Rattle | Allies within 15 m deal 20% more damage for 10 s. |
| Rotting Cloud | Leaves a poison cloud for 5 s. |
| Marked for Death | Its killer takes 20% more damage for 15 s. |
| Mending Passing | Allies within 12 m heal 15% of their health. |
| Frost Burst | Creatures within 5 m are slowed 30% for 3 s. |
| Shockwave | Staggers creatures and players within 5 m. |
| Mourning Howl | Creatures within 40 m turn on its killer. |
| Smokescreen | Leaves smoke for 6 s that cuts creatures' sight by 80%. |
| Rise Again | Once, deadly damage leaves it at 1 health, and it rises after 5 s with 20% health. |
| Winded End | Its killer loses 30% of their stamina. |
| Bloated | 40% more health, and a death blast of 30 damage in a 4 m radius. |

**Elemental**

| Mutation | What it does |
| --- | --- |
| Scorching | Melee hits ignite for 3 damage a second over 4 s. |
| Static | 20% of melee hits stagger and add 6 bleed damage. |
| Lightning Arc | Hits also send half their damage to another player within 5 m. |
| Scorched Trail | Leaves burning patches that ignite players. |
| Frost Trail | Leaves icy patches that slow and make the ground slippery, and it heals there. |
| Stormborn | In rain deals 20% more damage and moves 15% faster. |
| Sunbound | Heals in daylight when idle, deals 10% less damage at night. |
| Moonbound | 25% more damage at night, 15% less by day. |
| Firebrand | 20% more damage and immune to fire. |
| Icebound | Immune to frost and takes 25% more fire damage. |
| Sparkhide | Melee attackers take 3 lightning damage. |
| Poison Blood | 20% chance melee attackers are poisoned. |
| Cinder Breath | Every 10 s burns its target within 6 m for 15 fire damage. |
| Soaking | Hits make the target wet for 8 s, and wet targets take 20% more. |

**Tricks**

| Mutation | What it does |
| --- | --- |
| Sentry's Howl | When it raises the alarm, creatures of its side within 30 m are alerted. |
| Veiled | Unseen beyond 15 m until it strikes. |
| Keen Eye | Sees twice as far. |
| Cowing Roar | Every 15 s staggers players within 6 m who are not blocking. |
| Feinting | 20% chance after a hit to pause its next attack for 0.5 s. |
| Cornered Fury | Below 30% health moves 40% faster but takes 25% more damage. |
| Territorial | 30% more damage within 25 m of where it spawned, 30% less beyond. |
| Echoing Swing | 15% of hits repeat 0.8 s later for half damage. |
| Gilded | Runs from its target below 50% health, and drops coins. |
| Mudbound | Leaves mud patches that slow players standing in them by 25%. |
| Cloning | Leaves a harmless decoy and hides for up to 8 s. A landed hit or breaking the decoy reveals it. Decoys drop nothing. |

**Beneficial**

| Mutation | What it does |
| --- | --- |
| Generous | Drops two extra rolls of its loot. |
| Docile | Tames 50% faster and never flees. |
| Trainer | Killing it gives 30% faster skill gain for 1 min 30 s. |
| Weary | Moves 25% slower and attacks 30% slower. |
| Frail | 30% less health and takes 20% more damage. |
| Healer's Gift | Killing it heals the killer 20% of their health over 8 s. |
| Harvest | Dying leaves a berry bush or mushroom pickable for 10 min. |
| Cartographer | Killing it reveals 60 m of map around it. |
| Hearth | Players within 12 m get +2 comfort and 15% longer Rested. |
| Eitr Font | Killing it gives 40% faster eitr regeneration for 1 min. |
| Stamina Well | Killing it gives 40% faster stamina regeneration for 1 min. |
| Vitality Aura | Heals players within 10 m by 4 health a second. |
| Pacifist | Never attacks, and if tamed flees from hostile creatures. |
| Beacon | Glows with warm light and reveals map within 40 m while you are near. |
| Lucky | Its Equipment loot drop is one rarity tier higher. |
| Warmth | Players within 12 m cannot be chilled or frozen. |
| Swift Slayer | Killing it gives 20% more movement speed for 30 s. |
| Sanctuary | Creatures within 15 m see and hear half as far. |
| Tamer's Friend | Tamed creatures of its kind within 12 m get 20% more health. |
| Reprieve | Killing it clears and blocks cold, wet and poison for 15 s. |

### Bosses
- **Boss order.** On by default. A boss's first summon requires the previous boss to have been defeated on that world: Eikthyr, The Elder, Bonemass, Moder, Yagluth, The Queen, Fader, then Kall Fimbulbringer. A boss already defeated on the world can always be summoned again. Kall Fimbulbringer counts once his final phase is defeated.
- **Aspects.** Hovering an aspect shows its title and description in the settings tooltip style. A boss can fight with any of 31 aspects: extra abilities that change the fight. Open the Boss aspects row to set the base count (1 by default, 0 to 2) and choose which aspects can roll. With Rotating altar aspects on, hover over an altar to see the aspects its boss will have and the time until they shift. Every 15 seconds, the altar rolls from all enabled aspects. Everyone sees the same roll at the same altar. Summoning locks in the aspects shown when you press, including the element for Elementalist and the extra aspects from repeat stars. Repeat stars do not rotate. Draining and Sundering, Unshakable and Brutal, Warcaller and Summoner, and Steadfast and Shielded never roll together. With rotation off, aspects roll at random when the boss appears.
- **Repeat boss stars.** A boss shows one star for every time it has been defeated before, up to ten. Each star adds 20% health and 10% damage, and with Equipment 5 percentage points to the boss gear and gem drop chances. Each also adds one aspect to the base count, up to six total, subject to the enabled aspects and their exclusions. With the default base, bosses have two aspects at one star, three at two stars and six from five stars on.
- **Boss damage board.** Tracks each player's boss damage and shows the results after the boss dies, with Player, Damage dealt and Damage taken columns. It stays for 30 seconds and closes with Escape or its Close button. Turn off Show boss damage popup to hide it on your screen while the world still collects totals.
- **Boss hints.** Traders and the forge give a hint about the next boss the world has not defeated.
- **Boss loot for every player.** When a boss dies, every player within 50 m gets a full set of its drops.
- **Boss health line.** A wide health bar with the numbers, the stars and a chip for each aspect.

The altar hover describes each aspect and shows the combined loot multiplier, capped at ×5. The multiplier applies once to each player’s set of the boss’s own drops, including coins and excluding trophies and gems. A fraction of an item drops by chance, and multiplication stops at 200 per stack.

| Aspect | Loot | What it does |
| --- | --- | --- |
| Colossal | ×1.2 | 50% more health, 30% larger, moves 25% slower. |
| Brutal | ×1.2 | 25% more damage, and its hits always stagger heavily. |
| Enraged | ×1.2 | Below 30% health, attacks 20% faster and deals 30% more damage. |
| Nightfall | ×1.3 | At night deals 20% more damage and takes 25% less. |
| Elementalist | ×1.2 | Adds 20% of each hit as fire, frost, lightning or poison. |
| Reflective | ×1.4 | Returns 15% of the melee damage it takes to the attacker. |
| Shielded | ×1.1 | A shield worth 25% of its health, refilling after 20 s without a hit. |
| Adaptive | ×1.3 | Takes 20% less from the damage type that hurt it most in the last 10 s. |
| Fixated | ×1.3 | Locks onto the player who hurt it hardest for 15 s and hits that player 25% harder. |
| Bountiful | ×2.0 | Doubles its own drops, including coins, except trophies and gems. |
| Portalbound | ×1.2 | Portals cannot be used within 50 m of the boss while it is engaged. |
| Phantom | ×1.3 | Every 20 s it vanishes for a second and blinks to a random spot within 10 m. |
| Mending | ×1.3 | Below 50% health it heals 1% of its health a second for 10 s, up to 3 times. |
| Tethered | ×1.2 | Players who fought it in the last 30 s and are over 30 m away lose 5% of their health each second. |
| Summoner | ×1.5 | Every 30 s calls 2 minions of the local biome, up to 6 alive. |
| Twin | ×1.3 | At 50% health it spawns a copy of itself with 30% of its health, once. |
| Stormbound | ×1.2 | Every 12 s marks up to 2 players within 25 m, and lightning strikes that spot 1.5 s later. |
| Gravitic | ×1.3 | Every 15 s a one-second pull drags players within 15 m toward it. |
| Echoing | ×1.3 | Its projectile and area attacks repeat 1.5 s later at half damage. |
| Earthshaker | ×1.3 | Every 18 s it stomps. Players on the ground within 8 m are knocked down for 1 s. A jump at the right moment avoids it. |
| Sundering | ×1.2 | Blocking its hits costs twice the stamina and wears shields three times as fast. |
| Draining | ×1.2 | Each hit it lands also drains stamina equal to half the damage dealt. |
| Death Throes | ×1.1 | When it dies it glows for 2 s, then bursts within 8 m for heavy damage, at most half your maximum health, hitting players only. |
| Bone-plated | ×1.2 | Takes 40% less from slash and pierce, and 40% more from blunt. |
| Steadfast | ×1.4 | No single hit can take more than 5% of its health. |
| Unshakable | ×1.2 | Cannot be staggered or knocked back. |
| Devourer | ×1.3 | Heals 10% of its health whenever a creature dies within 15 m: its minions, your tames or your summons. |
| Wintry | ×1.2 | Players within 30 m are Cold and Wet while it is engaged, unless they stand near a fire. |
| Hexing | ×1.2 | Every 20 s it curses one player for 8 s: stamina regen is halved. The curse shows in the effects list. |
| Warcaller | ×1.4 | Creatures within 30 m join the fight when they can see the target, deal 20% more damage and move 15% faster. |
| Ember Trail | ×1.3 | Where it walks, the ground burns for 4 s, in its biome's element: fire, frost or poison. |

### New creatures
Fifteen creatures join the world. Each has a spawn switch under Advanced → Custom creatures, and all fifteen are on by default. In crypts they join the skeleton and draugr spawners at low weight. Most carry a look of their own: props from the game's meshes, a larger or different held weapon, and eyes in a color of their own. Drops marked Equipment, and the trophies, need Equipment installed.

| Creature | Where | Drops |
| --- | --- | --- |
| Ossuary Knifer | Black Forest at night, and crypts | Bone Fragments, Ossuary Trophy 10% |
| Ossuary Blademan | Black Forest at night, and crypts | Bone Fragments, Ossuary Trophy 10% |
| Ossuary Hewer | Black Forest at night, and crypts | Bone Fragments, Ossuary Trophy 10% |
| Ossuary Crusher | Black Forest at night, and crypts | Bone Fragments, Ossuary Trophy 10% |
| Ossuary Lancer | Black Forest at night, and crypts | Bone Fragments, Ossuary Trophy 10% |
| Ossuary Reaper | Crypts only | Bone Fragments, Ossuary Trophy 10% |
| Ossuary Archer | Black Forest at night, and crypts | Bone Fragments, Feathers, Ossuary Trophy 10% |
| Ossuary Bolter | Crypts only | Bone Fragments, Feathers, Ossuary Bolter Trophy 10% |
| Crypt Headsman | Crypts only, at most one in each, Burial Chambers and Sunken Crypts | Copper Ore (Iron in Sunken Crypts after Eikthyr and The Elder), Bone Fragments, Crypt Headsman Trophy 10%, and a 5% chance of an Equipment weapon within the dungeon biome and world boss progression |
| Greydwarf Stonecaster | Black Forest forest groups of one or two, more at night | Greydwarf Eye, Resin, Fine Wood, Stonecaster Trophy 10% |
| Rimehide Jotun | Mountain in cold weather, rare and alone | Freeze Gland, Silver, Crystal, Rimehide Jotun Trophy (Equipment) 10% |
| Cairn Ulv | Mountain at night, in packs of two or three; leaves at dawn | Stone |
| Abyssal Tendriler | Deep open ocean, very rare | Serpent Meat, Serpent Scale, Abyssal Tendriler Trophy (Equipment) 10%, Abyssal Aegis (Equipment) 12%, always from three stars up |
| Charred Gatewright | One per eligible Charred Fortress in the Ashlands | None |
| Coffer Lurker | Burial Chambers and Sunken Crypts. It takes the place of a real loot chest: each chest has a 15% chance when the crypt generates or resets, at most one per room. On average that is just under one Lurker per Burial Chamber (4 to 6 chests) and one to two per Sunken Crypt (7 to 11 chests). Crypts generated earlier get theirs at their next reset. | The chest's own loot, plus Coins, Amber, Coffer Lurker Trophy 10% |

- **The Ossuary fighters.** Knifer: a fast knife that circles its target. Blademan: a plain sword fighter. Hewer: slower axe swings with more health and damage. Crusher: a slow mace with strong stagger. Lancer: a spear with long reach. Reaper: an atgeir with a wide sweep. Archer: a skeleton bow. Bolter: iron bolts from an arbalest, slowly.
- **Crypt Headsman.** With Headsman moves on, he throws his axe at a target 4 to 10 m away after a one second amber warning ring, and swings behind him at flankers. With Headsman rise pair on (off by default), a landed axe raises up to two Ossuary Blademen beside it that last 35 seconds and drop nothing.
- **Greydwarf Stonecaster.** Throws stones while circling at 8 m, and fights in melee up close.
- **Rimehide Jotun.** With Frost shell on, a wild Jotun starts with three shell stages that cut physical damage by 60%, 40% and 20%. Fire or lightning of at least 5 damage after blocking strips a stage. The shell refills after 60 quiet seconds and taming removes it. With Jotun slam on, it winds up for 1.35 seconds and then slams the ground, followed by a frost wave.
- **Cairn Ulv.** A stone-gray Ulv that stands still while it is on any player's screen and hunts while it is on nobody's. On screen means within 30 m of that player's camera, inside the picture, and not hidden behind terrain, rock or a building. The pack tries to come at its target from three sides. It moves again a quarter of a second after the game that runs it learns that the last player looked away, so with other players in the world the wait can be a little longer. A hit on a still one lands as usual, and a push does not move it. One that swims does not stand still. It has 150 health and the Stone Golem's resistances: blunt works, a pickaxe works best, slash and pierce do half, and fire, frost, poison and spirit do nothing. It never staggers, cannot be tamed, and never joins a horde or a raid.
- **Abyssal Tendriler.** A sea creature with a bite and a sweeping tendril attack. It moves only along water. Wild ocean spawns can reach three stars, which guarantees an Abyssal Aegis with Equipment installed.
- **Coffer Lurker.** The crypt chest stays still until someone presses Use or hits it. Its stone lid opens to reveal fangs and a red tongue. With Lurker moves on, it lunges and bites, lashes at retreating targets with its tongue, and slams down after a windup where the floor has room. Block or parry the bite and lash, sidestep the tongue, or move out of the slam's landing ring. The lid tumbles off when it dies, and the chest's loot drops immediately. Turning Lurker moves off restores the Blob's original attack.
- **Charred Gatewright.** Guards an exterior door if there is a clear place to fight it from the ram approach. It keeps the Charred Mage's firebolt. When the door is at 60% health or less, has taken a hit in the last 18 seconds, and a player is within 20 m, the Gatewright can channel for four seconds. A hit that damages the Gatewright stops the cast and spends its attempt. A finished cast restores up to 10% of maximum door health. A destroyed door stays open until a fortress reset. A Dungeons fortress contents reset renews the encounter.

- **Attack warnings.** The Headsman, Jotun and Tendriler show a warning before their special attacks. Off hides only the warnings; the special attacks still happen.
- **Examples.** Eleven disabled example definitions (Boar, Greydwarf, Skeleton, Draugr, Wolf, Fenring, Goblin, Lox, Seeker, Troll and Ghost) are included as file examples. Their spawn switches are available only in Debug builds.

### Hordes
With Horde spawns on, hostile creatures spawn in larger groups and each one is weaker to match. Passive animals such as deer and hares never form hordes. Horde size is how many times larger a group is (2 by default). Off by default.

### See the creatures
- **Creature compendium.** F7 opens a searchable window with the creatures you have seen, grouped by biome. A creature's page shows its trophy, name and biome, kill and sighting figures, drops, body, the mutations you have seen and the elites you have seen.
- **Damage numbers.** Floating numbers for the damage you deal and the healing you get.
- **Mutations on nameplates.** Group-colored mutation names above the creature name. Full effects are listed in the Compendium.
- **Effect density.** How many of the mutations' particle effects and lights are drawn on your screen: Off, Low, Normal or High.

Creatures enter the Compendium when they are in camera view within 40 m with a clear line of sight. Unkilled entries are dimmed. First seen is saved from that sighting; First kill is a separate date. Old saved kill dates stay kill dates, and an unknown sighting date stays blank until you see the creature. Creatures and mutations both participate in the Compendium search.

Kill credit goes to every connected player who dealt damage, including damage over time. A tame's damage counts for its current follow target or its last commander, including while it stays. Command an existing tame once to establish that commander. Contributors travel with the creature through ownership changes and saves; its owner announces the death and the server awards each contributor once. The boss damage board is independent and stays Off by default.

### Your own drops and creatures
- **Loot rules.** `BepInEx/config/MeadWorks/creatures/loot.json` sets drops per creature name. Each rule has a `mode`: `Vanilla` (no change), `Add` (extra entries on top of the normal drops), `Replace` (the entries instead of the normal drops) or `Multiply` (normal amounts times `factor`, 0 to 10). Entries have `item`, `min`, `max`, `chance` (0 to 1) and `per_star` (the amount doubles per star). Gems and trophies are never multiplied, removed or added, and bosses take only `Add`. The file is written once as an example with every rule set to `Vanilla`. For example, `{"Boar":{"mode":"Add","drops":[{"item":"LeatherScraps","min":1,"max":2,"chance":0.5,"per_star":true}]}}` gives every boar a half chance of one or two more leather scraps, and more with each star. An invalid file or one over 256 KB logs a warning and the drops stay as they were. On a server, the server's file applies.
- **Creature rules.** A file you write, `BepInEx/config/MeadWorks/creatures/rules.json`, gives single creatures and whole biomes an elite chance of their own, 0 to 100 percent, and single creatures their own health and damage, 10 to 1000 percent of the game's, for example `[ { "biome": "Mistlands", "chance": 30 }, { "creature": "Deer", "chance": 0 }, { "creature": "Troll", "health": 150, "damage": 80 } ]`. A row names a creature by prefab name, a biome, or both; the closest row wins, and a chance of `0` means never elite. The Elite difficulty still sets the levels, the level cap and the mutation count, and Off stays off. Health and damage go on a row that names a creature and no biome; they apply to every creature of that kind, tamed ones and bosses too, with stars, elite levels and boss aspects on top. A bad row is skipped with one log line, a bad file keeps the last valid table, and `[]` turns the table off. The file is read at game start and at the start of a world you own; on a server, the server's table applies.
- **Custom creatures.** `BepInEx/config/MeadWorks/creatures/definitions.json` holds your own creatures as a JSON array, added to the built-in creatures. Eleven disabled example definitions remain available for file examples; their switches are Debug-only. Each needs a `Name`, a `BasePrefab` and a `SettingsKey`, and may set scale, tint, health and damage ratios, weapons, biome spawn rows and drops. A custom creature's `Enabled` controls its spawning. For example: `[{"Name":"MW_CustomBoar","BasePrefab":"Boar","SettingsKey":"custom_boar","Enabled":true,"HealthRatio":2,"Spawns":[{"Biome":"Meadows"}]}]`. The file is limited to 65,536 bytes, 40 custom creatures, 16 entries in each list and 128 characters per text. Unknown or repeated fields, wrong types, bad names and out-of-range values reject the whole file, and the last good set stays in use. Edit between sessions and restart the server, or leave and reopen the host world.

## Settings

Press F8 and open the Creatures page. Every setting row has a hover tip describing its effect. Each page is feature cards in two columns. A row marked More sits under that card's More fold. MeadWorks syncs settings. The host or an authorized admin can set each settings row to Admins or Everyone in game. Rows that control the world use a shared value under either permission. Display rows use each player’s own value under Everyone and the server value under Admins. The compendium key belongs to each player. Solo players can edit every row.

Rows marked Everyone (personal) keep your own value on servers.

| Id | Name | Default | Default permission | Page | What it does |
| --- | --- | --- | --- | --- | --- |
| creatures.elites | Elite creatures | On | Admins | Creatures / Elites | Some creatures spawn stronger, with elite levels and mutations. |
| creatures.elite_chance | Elite chance % | 15 | Admins | Creatures / Elites (More) | The chance that a creature spawns as an elite, in percent. Only the Custom difficulty uses and shows it. Under More. |
| creatures.elite_preset | Elite difficulty | Normal | Admins | Creatures / Elites | How often elites appear and how high their levels go. Custom uses the weights and mutation count under Under More. |
| creatures.elite_max_level | Max elite level | 3 | Admins | Creatures / Elites (More) | The highest level an elite can spawn at on Custom difficulty (1 to 8). Only shown for Custom. Under More. |
| creatures.elite_world_tiers | Elite levels follow boss kills | On | Admins | Creatures / Elites | The highest elite level starts low and rises as the world defeats its bosses. |
| creatures.harder_raids | Harder raids | On | Admins | Creatures / Raids and hordes | Raids field stronger kin, allow more elites as bosses fall, and press harder in their last third. Only after the biome's boss is defeated. Off: Skeleton surprise keeps its roster and a raid fields one elite. |
| creatures.elite_star_standdown | Defer to another level mod | On | Admins | Creatures / Elites (More) | Stops elite levels from adding health, damage, drops and stars when another level mod is loaded, while mutations still roll. Under More. |
| creatures.elite_custom_weights | Custom level weights | `70,25,5,3,2,1,1,1` | Admins | Creatures / Elites (More) | For the Custom difficulty: how likely each elite level from 1 to 8 is, as up to eight whole numbers with commas between them. Under More. |
| creatures.elite_custom_mutations | Custom mutation count % | 100 | Admins | Creatures / Elites (More) | For the Custom difficulty: how many mutations elites carry, in percent of the usual number. Under More. |
| creatures.elite_health_step | Health per level | 1 | Admins | Creatures / Elites (More) | How much health each elite level adds, as a part of the creature's own health. Level 1 has twice the health, level 2 three times, level 3 four times. Under More. |
| creatures.elite_defense_step | Defense per level | 15 | Admins | Creatures / Elites (More) | How much less damage an elite takes per elite level, in percent, up to a total reduction of 90%. At 15%, an elite takes 85%, 70% and 55% at levels 1, 2 and 3, and 10% at levels 6–8, before mutations. Under More. |
| creatures.elite_damage_step | Damage per level | 0.25 | Admins | Creatures / Elites (More) | How much damage each elite level adds, as a part of the creature's own damage. Under More. |
| creatures.elite_drop_step | Drops per level | 1 | Admins | Creatures / Elites (More) | How much each elite level adds to what the creature drops, within the combined ×5 loot cap. Under More. |
| creatures.elite_tame_inherit | Offspring inherit elite | On | Admins | Creatures / Elites (More) | The young of a tamed elite are elite too. Under More. |
| creatures.day_difficulty | Difficulty grows with days | Off | Admins | Creatures / Elites | Raises creature and boss health and damage, elite chance and eligible loot as the world ages. |
| creatures.day_difficulty_growth | Growth per 10 days % | 5 | Admins | Creatures / Elites | How many percentage points the world day bonus gains every 10 days (0 to 100). |
| creatures.day_difficulty_cap | Maximum day bonus % | 100 | Admins | Creatures / Elites | The highest percentage the world day bonus can reach (0 to 1000). |
| creatures.boss_order | Boss order | On | Admins | Creatures / Bosses | Bosses must be beaten in order the first time on a world. Previously defeated bosses can always be summoned again. |
| creatures.boss_aspects | Boss aspects | On | Admins | Creatures / Bosses | Bosses fight with aspects: extra abilities that change the fight. Open this row to choose which aspects can roll. Each aspect is on by default and has its own server permission. |
| creatures.boss_aspect_slots | Aspects per boss | 1 | Admins | Creatures / Boss aspects | In the Boss aspects subpage. Base aspect count (0 to 2). Each repeat star adds one, up to six total. |
| creatures.boss_altar_choice | Rotating altar aspects | On | Admins | Creatures / Bosses | Shows the next boss aspects and a countdown on the altar. The roll shifts every 15 seconds; summoning locks in the current roll. |
| creatures.boss_repeat_stars | Repeat boss stars | On | Admins | Creatures / Bosses | A boss gains one star per prior defeat, up to ten. Each adds 20% health, 10% damage and one aspect, up to six aspects total. |
| creatures.boss_damage_board | Boss damage board | Off | Admins | Creatures / Bosses | Tracks each player's boss damage and shows the results after the boss dies. |
| creatures.boss_damage_popup | Show boss damage popup | On | Everyone (personal) | Creatures / Bosses (More) | Shows your boss damage window when the world runs the boss damage board. |
| creatures.boss_hints | Boss hints | On | Everyone | HUD / World | Traders and the forge give a hint about the next boss the world has not defeated. On the HUD page. |
| creatures.boss_loot_every_player | Boss loot for every player | On | Admins | Creatures / Bosses | When a boss dies, every player near enough gets a full set of its drops. |
| creatures.horde_spawns | Horde spawns | Off | Admins | Creatures / Raids and hordes | Hostile creatures spawn in larger groups, and each one is weaker to match. |
| creatures.horde_multiplier | Horde size | 2 | Admins | Creatures / Raids and hordes (More) | How many times larger a horde is than a normal spawn (1 to 4). Under More. |
| creatures.ossuary_knifer | Ossuary Knifer | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.ossuary_blademan | Ossuary Blademan | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.ossuary_hewer | Ossuary Hewer | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.ossuary_crusher | Ossuary Crusher | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.ossuary_lancer | Ossuary Lancer | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.ossuary_reaper | Ossuary Reaper | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.ossuary_archer | Ossuary Archer | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.ossuary_bolter | Ossuary Bolter | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.crypt_headsman | Crypt Headsman | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.greydwarf_stonecaster | Greydwarf Stonecaster | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.rimehide_jotun | Rimehide Jotun | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.cairn_ulv | Cairn Ulv | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.coffer_lurker | Coffer Lurker | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.abyssal_tendriler | Abyssal Tendriler | On | Admins | Creatures / Custom creatures | Allows this creature to spawn. In Custom creatures. |
| creatures.charred_gatewright | Charred Gatewright | On | Admins | Creatures / New creatures (More) | Lets an eligible fortress get a Gatewright. Off stops new ones and repairs; existing Gatewrights still fight. |
| creatures.attack_warnings | Attack warnings | On | Admins | Creatures / New creatures (More) | The Headsman, Jotun and Tendriler show a warning before their special attacks. Off hides only the warnings; the special attacks still happen. Under More. |
| creatures.headsman_moves | Headsman moves | On | Admins | Creatures / New creatures (More) | The Crypt Headsman uses his own moves, such as the axe throw. Under More. |
| creatures.headsman_rise | Headsman rise pair | Off | Admins | Creatures / New creatures (More) | When the Crypt Headsman's axe lands, it can raise short-lived fighters near the spot. Headsman moves must be on. Under More. |
| creatures.frost_shell | Frost shell | On | Admins | Creatures / New creatures (More) | The Rimehide Jotun grows frost plates that cut physical damage. Fire and lightning break them. Under More. |
| creatures.jotun_slam | Jotun slam | On | Admins | Creatures / New creatures (More) | The Rimehide Jotun uses its ground slam. Under More. |
| creatures.lurker_moves | Lurker moves | On | Admins | Creatures / New creatures (More) | The Coffer Lurker bites with its lid, lashes its tongue and slams after its prey. Off, it uses the Blob's attack. Under More. |
| creatures.compendium_key | Creature compendium key | F7 | Local binding | Keys / Creatures | Opens and closes the creature compendium. |
| creatures.damage_numbers | Damage numbers | On | Everyone | HUD / World | Shows floating numbers for the damage you deal and the healing you get. On the HUD page. |
| creatures.nameplate_mutations | Show mutations on nameplates | On | Everyone | HUD / World | Shows group-colored mutation names above an elite's name. Mutation effects are listed in the Compendium. On the HUD page. |
| creatures.effect_density | Effect density | Normal | Everyone | HUD / World (More) | How many of the mutations' particle effects are drawn on your screen. On the HUD page. |
| creatures.loot_rules_data | Loot rules data (synced) | empty | Admins | Creatures / Creatures (More), edited in its window | The loot rules the server sends to its players. The server fills in this internal value. |

### Boss aspect settings

Open the Boss aspects row to find these switches and the Aspects per boss slider. Effects and loot multipliers are listed under Bosses.

| Id | Name | Default | Default permission | Page |
| --- | --- | --- | --- | --- |
| creatures.boss_aspect_colossal | Colossal | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_brutal | Brutal | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_enraged | Enraged | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_nightfall | Nightfall | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_elementalist | Elementalist | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_reflective | Reflective | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_shielded | Shielded | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_adaptive | Adaptive | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_fixated | Fixated | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_bountiful | Bountiful | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_portalbound | Portalbound | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_phantom | Phantom | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_mending | Mending | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_tethered | Tethered | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_summoner | Summoner | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_twin | Twin | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_stormbound | Stormbound | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_gravitic | Gravitic | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_echoing | Echoing | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_earthshaker | Earthshaker | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_sundering | Sundering | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_draining | Draining | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_deaththroes | Death Throes | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_boneplated | Bone-plated | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_steadfast | Steadfast | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_unshakable | Unshakable | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_devourer | Devourer | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_wintry | Wintry | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_hexing | Hexing | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_warcaller | Warcaller | On | Admins | Creatures / Boss aspects |
| creatures.boss_aspect_embertrail | Ember Trail | On | Admins | Creatures / Boss aspects |

## Known limits

- Glider increases airborne movement speed; it does not slow falling or grant flight.
- Elite creatures follow Valheim's ownership handoffs. A dedicated server can hold creature data while a nearby player simulates the creature.
- Creature definitions, custom spawns, elites, mutations, boss aspects and creature loot changes stay off while you are on a server without MeadWorks. They return when you leave it.
- Creatures that MeadWorks adds are deleted from a world when a game without Creatures loads the area they are in: a solo world, a hosted world or a server. They do not come back when Creatures is installed again. They carry no items, so nothing else is lost. To keep them, keep a copy of the world from before that game loaded it.
- Creature drops that are MeadWorks items need Equipment on the server and the players.
- Edits to the creature definition file apply only after you restart the server or reopen the host world.

## Compatibility

When using MeadWorks inventory changes, loading chests or graves without MeadWorks cuts oversized stacks to native sizes and discards the excess. Keep those containers in a matching installation.

Auga and SeneaL UI control enemy health bars and nameplates when installed.

MeadWorks clients can join servers without MeadWorks and can use other mods. On a MeadWorks server, only a missing, wrong-version or mismatched MeadWorks installation is refused. Keep Core and the installed MeadWorks modules at the same suite version on the server and its players.

## Install

Install with a mod manager, or put `meadworks.creatures.dll` in `BepInEx/plugins`. Install Core as well. Install on the server and every player.

## License

MIT. Copyright (c) 2026 expDARE.
