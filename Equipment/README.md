# MeadWorks Equipment

New weapons, shields, trinkets, robes, wands and packs, item rarity with gems and rolled bonuses, a secondary move for every weapon, spells and summons. Switch each part on or off on the Equipment page of the MeadWorks menu (F8). Needs Meadworks: Core at exactly the same version.

Questions, ideas and news: join the [Discord](https://discord.extrapotions.com). If you enjoy the mods, you can support them on [Ko-fi](https://ko-fi.com/expdare).

![Compare tooltip](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Equipment/01-compare-tooltip.png)
![Legendary loot glow](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Equipment/02-legendary-loot-glow.png)
![Spellbook](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Equipment/03-spellbook.png)
![Preset comparison](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Equipment/04-preset-comparison.png)
![MeadWorks foods with drawn icons](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Equipment/05-food-icons.png)
![Socketed gems on a weapon](https://raw.githubusercontent.com/ExtraPotions/MeadWorks/main/assets/Equipment/06-gem-sockets.png)

## What it does

### Fight
- **Dual wield.** Drop a one-handed sword, axe, mace, club or knife from the bag onto OFF HAND to pair it with a compatible main weapon. Drop onto MAIN HAND to choose the main weapon. This includes Splitbark Hatchet and other MeadWorks weapons in those families. Paired attacks alternate and block uses the main hand.
- **Hand choices.** Bag right-click, use and hotbar equip keep the native hand rules. A shield replaces the left-hand item and keeps a one-handed main weapon or torch. Bows and two-handed weapons clear both old hands; hammers and pickaxes keep their native hand restrictions. The fist-weapon shield setting keeps its existing exception.
- **Saved hands.** Dual-wield pairs retain their hand across reloads, sheathing and automatic grave recovery. Ordinary equip actions ignore old hand marks. Death still follows the world's and Inventory's item-retention rules. Manually unequipping an item clears its hand choice. Native controls are unchanged.
- **Shields with fist weapons.** A shield can be held together with a fist weapon.
- **Adrenaline holds in a fight.** For 10 seconds after you hit an enemy, or after one hits you, adrenaline does not fade with time. Blocked hits and perfect dodges count, and so does a fight with another player while PvP is on. A hit the game refuses does not count. Missed swings and hits you do not block still cost adrenaline, and every gain is unchanged. Tamed animals, friends, trees and rocks do not count as a fight.
- **Secondary attacks.** A weapon that has no secondary attack borrows one from a similar weapon, for example clubs from maces. With Secondary moves on, the opening hit keeps its native reach or extends it. Secondary attack stamina scales most secondary costs. Flurry spends the stamina of one primary swing per strike. Secondary cooldown scales the wait between secondary attacks.
- **Secondary moves.** Every weapon family has its own move on the secondary attack, with a cooldown. While the move cools down, its key chip beside the weapon name dims and shows the seconds left. No key changes: the move is on the secondary attack.

| Weapon | Move | Cooldown | What it does |
| --- | --- | --- | --- |
| Knife | Shadow Lunge | 3 s | Dash up to 6 m toward the crosshair. The first enemy hit takes full secondary damage (3×). |
| Sword | Skyward Thrust | 5 s | A full-strength thrust (3×) reaches at least 3 m and launches the first enemy hit for about a second. It cannot act, and your next hit on it deals 1.5 times damage. Heavy enemies and bosses are staggered instead. |
| Axe | Cleaving Arc | 5 s | Hit once per enemy in a 240° arc within 4 m. The first foe takes full secondary damage (1.5×), and the others take 85% primary damage. The arc doubles primary stagger. |
| Mace and club | Launch Slam | 6 s | Full secondary damage (2.5×) and stagger (2×) at a reach of at least 2.5 m. The first enemy hit is staggered and pushed back. |
| Spear | Skewer Throw | 5 s | A thrown spear that pierces up to 3 enemies. |
| Atgeir | Whirling Sweep | 6 s | The normal sweep followed by two more within 3.5 m at 40% damage each. The last sweep knocks enemies back. |
| Greatsword | Sundering Cleave | 7 s | The normal secondary damage in a 180° sweep within 4 m. The enemy straight ahead takes all of it, and others share the way the game's wide swings do. Enemies hit take 20% more damage for 5 s. |
| Battleaxe | Savage Rend | 7 s | A 60° swing at triple secondary damage. Enemies hit bleed for 40% of the damage dealt over 5 s. |
| Sledge | Earth Tremor | 8 s | A slam at 120% normal damage, followed by two shock rings out to 7 m. Each enemy can be hit once and staggers if the hit deals damage. |
| Bow | Volley | 6 s | Fires up to three equipped arrows at full draw in a tight horizontal fan. Uses one draw's stamina and one arrow per shot. |
| Crossbow | Bolt Breach | 6 s | The next bolt from a loaded crossbow pierces 2 enemies and staggers them. |
| Staff | Arcane Surge | 6 s | For 3 s attacks cost no eitr. It covers Dundr. Wands are excluded. |
| Unarmed (bare hands) | Iron Kick | 4 s | A kick with twice the push, staggering the enemy. |
| Claws and fist weapons | Flurry | 4 s | Three quick strikes at one enemy in front within 2 m, the first at full damage and the next two at 40%. The first builds full secondary stagger. The third staggers. Each costs one primary swing's stamina, and the flurry stops if you run out or the enemy is out of reach. |
| Pickaxe | Fault Strike | 6 s, shorter with Pickaxes skill | The pickaxe swing at twice the stamina and durability, then a 5 m crack in the ground that damages enemies, rocks, ore and trees along it for 1.5 s. It never hits players, tamed animals or anything you or anyone built. |

Moves hit enemies you can see, never through terrain or walls, and only hit another player when both are in PvP. Both players need Equipment for the moves to act. With Secondary moves off, secondaries keep the game's own behavior with the name Secondary Strike.

- **Quickstep.** The dodge becomes a quick step of 2.5 meters for 70% of the stamina, and you are safe only during the step. The dodge key stays the one the game uses. Off by default.
- **Bow, crossbow and bomb presets.** Balanced makes them cheaper, quicker and straighter. Hardcore does the opposite and lowers damage. Vanilla is the default. The tables below list every value. Per-weapon values can also be set in `BepInEx/config/MeadWorks/equipment/attacks.json`, and Attack overrides turns the presets and the file off together.
- **Special arrows.** Adds sixteen special arrows and sixteen special bolts with combat and utility effects.
- **Summons.** Blood Magic summons can have a preset (Balanced or Hardcore), extra levels, a different lifetime and limit, extra damage by Blood Magic skill and a shield. All are Advanced settings. Damage and shields are fixed when a creature is summoned, so a change affects new summons only.

### Gear

- **Great drop alerts.** Hear one quiet chime through the game's effects volume when fresh Legendary, Mythic or Ascendant loot drops within 24 meters. The switch is on by default under HUD → World and also turns Travel's temporary loot stars on or off. Only loose loot triggers the alert. Gear inside a chest must fall to the ground, for example when the chest breaks.
- **Gear titles.** On item and comparison cards, the first socketed gem with a matching effect can give Legendary gear a title such as Coalwake Iron Sword. Mythic and Ascendant weapons, shields, armor and capes have names from their gear family. The line below shows the tier and the item's own name. Use that name to find it in search, recipes and the Compendium.
- **Gear as a crafting material.** Weapon conversions, Wisplight kinds and other recipes that use gear follow the same rule. They use plain pieces from your bag, then eligible nearby chests. Quality-only pieces pay next, from your bag before chests. Gear with enchantments pays last and comes from your bag. The result keeps the best donor’s compatible rarity, sockets, gems, inscriptions, quality and crafter and starts at full durability. A quality-only donor leaves the new item’s own rarity roll in place. Gems that cannot carry over go back to your bag, and the craft stops if they cannot fit. Both crafting windows warn you before the craft, and worn gear stays in place.
- **Signatures.** Item and comparison cards show the signature for each of the 58 gear entries. Open Compendium → Signatures for the item's conditions, numbers, and shared caps. Signatures on the Augur robes require all three pieces. The Thornfell Claymore counts toward the Troll leather set, and the Longbarrow Greatsword stays with you through death.
- **Weapon signatures.** Deepvein Pick digs twice as deep in soil with the usual pickaxe swing cost. Mirelight Focus applies Wet to wand and staff hits that carry no other status effect. Rivetspitter fires half-damage rivets when you run out of bolts. Needlefall loads up to two bolts in one reload that takes twice as long. Swapping away clears its loaded state, and unfired bolts stay in your bag. Gravewind Halberd's thrust pulls a light foe toward you instead of pushing it away: about 1 m on a Greydwarf or Draugr, more with Polearms skill, and never past you. Bosses and heavy creatures do not move, and its sweep pushes as usual.
- **Pairings.** Two matching pieces activate the set bonus shown on the item card. Sheathed hand items and Inventory's second utility and trinket slots count. The table lists the pieces and effects.

| Pairing | Pieces | Bonus |
| --- | --- | --- |
| Traveling | Chartmaker's Belt and Traveler Knot | Run +10 |
| Meadow Arms | Any two of Hearthwood Ward, Hearthflint Dirk, and Splitbark Hatchet | Blocking +10 |
| Barkwood | Rainbark Mantle and Barkwarden Heater | Wood cutting +15 |
| Wand sets | Kindling and Hollowglass Focus, Rootwhisper and Mirelight Focus, Rimeshard and Rimeheart Focus, Stormreed and Stormwall Bulwark, or Cinder and Cinderlock Rampart | Elemental Magic +5 for each complete pair |
| Mining | Deepvein Pick and Miner Charm | Pickaxes +10 |
| Wolf Hunter | Wolfsong Pike and Wolfsbane Ring | Spears +10 |
| Climbing | Rimeclaw Gauntlets and Cragfoot Harness | Jump +15 |
| Fieldsmith | Stubble Spear and Fieldsmith's Belt | Dodge +10 |
| Mistlands | One Wisplight and one of Boulderfall Maul, Rivetspitter Crossbow, Needlefall Arbalest, Husk Gate, Mistveil Ward, or Veilglow Focus | Worn mist clearing +3 m, up to 40 m |
| Seafarer | Any two of Seafarer Band, Driftline Girdle, and Abyssal Aegis | Swim +15 |

- **Item rarity.** Most fresh crafts have no rarity. Torches and other expendable items cannot gain rarity or be enchanted. Crafting starts at 3%, plus 1.5 percentage points per native boss defeated in this world, up to 15%. Personal boss history and guardian powers do not count. A successful roll can be Common. Eikthyr and The Elder unlock Uncommon; Bonemass and Moder unlock Rare; Yagluth and The Queen unlock Legendary; Fader unlocks Mythic. Earlier pairs must also be defeated. Each higher tier is half as likely, starting with Common. Native quality upgrades keep the existing rarity. The Enchant tab's Ascend raises rarity within the same world cap. Quality stars come from the game's Upgrade tab, Forge of Potential, and recipes that carry over a material's quality. Weapons, shields, armor, capes, packs, trinkets and tools use the same rules, including custom MeadWorks gear. Tankards and other novelty items do not. Native creatures can drop rarity gear from the biome where they die, starting at 0.5% and gaining 0.5 percentage points per boss, up to 4.5%. One star doubles the chance and two stars triple it. Tamed creatures, summons, player-raised creatures and bosses are excluded from this roll. Creature and chest rolls follow the same boss steps through Rare. Elites also have a separate 5% chance to drop gear. Before Lucky and Rarity Find, their Common, Uncommon, Rare and Legendary odds are 42/35/20/3% at level 1, 34/35/25/6% at level 2, and 26/35/30/9% at level 3 or higher. Common elite drops are plain gear and do not glow. Bosses roll a 17% Mythic drop and end-game bosses roll a 100% Ascendant drop. With Creatures, each repeat boss star adds 5 percentage points to the boss gear and gem chances. Ascendant stays drop-only and owner-bound. Random gear uses the lower of the death or chest biome and the biome unlocked by consecutive world boss defeats. Meadows starts unlocked, Eikthyr unlocks Black Forest, and each boss through Fader unlocks the next biome. An empty gear pool tries lower biomes. Bosses use their own biome, and only the final Frozen King phase rolls gear or gems. Gear needs both its recipe materials and station tier, including any specific boss keys. Deep North includes Frost Foundry gear and Gold variants. The fishing hat, Dyrnwyn and entitlement items stay out of random pools. Random rarity gear excludes tools.

| Tier | World bosses required for crafting / Ascend | Craft weight when unlocked | Damage, armor and block | Durability | Bonuses |
| --- | --- | --- | --- | --- | --- |
| Common | None | 1 | x1 | x1 | 0 |
| Uncommon | Eikthyr + The Elder | 0.5 | x1.05 | x1.1 | 1 |
| Rare | Also Bonemass + Moder | 0.25 | x1.1 | x1.25 | 2 |
| Legendary | Also Yagluth + The Queen | 0.125 | x1.35 | x2 | 2 |
| Mythic | Also Fader | 0.0625 | x1.5 | x2.5 | 3 |
| Ascendant | End-game boss drops only | 0 | x1.7 | x3 | 3 |

- **Rarity frames, loot glow, and pillars.** Bag, hotbar, equipment and dedicated item slots show a border in the tier color (nothing is tinted over the icon), including after an item is equipped or moved. Dropped gear glows on the ground, at most 64 drops at once. At most four drops cast light, within 20 meters. Rare and better stand under a pillar of light.
- **Stacked element effects.** When two or more of Burning, Frost, Lightning, Spirit and Poison show on the same target, their visuals get smaller and dimmer. A lone effect looks as usual.
- **Quality upgrades.** Native quality upgrades preserve rarity, bonuses, sockets and crafter data.
- **Bonuses.** Gear rolls bonuses automatically when it gains rarity from crafting, creature drops, chest loot or Ascend. The catalog is listed under Inscriptions below. Each class of gear rolls from its own pool: armor, shields, bows and general tools have pools of their own. Existing bonus rolls stay unchanged.
- **Gems and sockets.** Gear with rarity has sockets for 21 kinds of gem. Taking a gem out returns it with its rarity and needs a free bag cell. Beads above the durability bar show each socket. The original gems use rarity colors at Mythic and Ascendant. The three work gems keep their own colors, and empty sockets appear as dark holes with light rims. Three matching gems fuse into one of the next tier, up to Mythic.
- **Enchant.** The crafting window's Enchant tab has five actions: Socket, Cut socket, Fuse gems, Reroll and Ascend. It needs Crafting and a usable crafting station.
- **Trinkets.** Eight crafted trinkets, worn in a slot of their own: Hearth ring, Ember ring, Seafarer band, Wolfsbane ring, Miner charm, Forager charm, Traveler knot and Wardstone pendant. With Inventory the Character tab has two trinket slots, so two different trinkets can be worn at once.
- **Packs.** Hide, Troll-hide and Lox-hide packs add 25, 50 or 75 carry weight and, with MeadWorks Inventory, 1, 2 or 3 rows to the bag. They are worn on your back, flush against your body and armor, with a cape hanging clear of them, and other players see them. Packs need Inventory and its Backpacks switch (on by default).
- **Compare tooltip.** Tooltips of weapons, shields, armor, ammo and trinkets become a flat card. Inscriptions fit on one line, in the rarity color. Tankards and drinking horns are left out of weapon comparisons. A socketed gem is listed once. When you wear an item in the same slot, a second card beside it shows that item and the lines that differ, green where the hovered item is better and red where it is worse. With nothing worn in that slot, the card shows the best item of the same kind in your bag (axe with axe, bow with bow, arrows with arrows, a helmet with a helmet; highest tier, then highest quality). Its heading says whether the item is worn or in your bag. It works wherever an item is hovered: bag, chests, carts, ships and the hotbar, and in the crafting window's recipe detail when Crafting is installed. On by default. Interactive item cards show mouse or controller action hints; food shows Eat, and unsupported actions are omitted.
- **Set line.** An item tooltip says how many pieces of its set you wear out of how many are needed, and whether the set effect is active.
- **New equipment.** 23 weapons, the Rainbark Mantle cape, the Husk Gate tower shield, seven ward shields, four offhand foci, four Augur robe sets, five wands, a spellbook with eight scrolls, six eitr foods, three packs, eight trinkets, 21 gems, special arrows and bolts, the Abyssal Aegis, and seven trophies from new creatures, all listed below. MeadWorks recipes, on the Core page, controls whether they can be crafted. A saved Equipment recipe switch is kept there. Existing equipment now uses the shared item catalog.
- **Armor and item stands.** Solo players and hosts can hang MeadWorks items with a vanilla fallback when stand saving is available. The fallback may be the item's model donor or another compatible item. Save the world with Equipment before removing it. A plain game can show and drop the fallback, and Equipment restores the original with its saved details if the matching fallback is still on the same stand. A completed world save after taking or replacing the fallback gives up the original. Guests and dedicated-server clients can place eligible MeadWorks items, including Wisplights, on a MeadWorks server (see Wisplights below). Items without a fallback are still refused for new placements. Another player with MeadWorks can take a just-placed item right away. If the server crashes before its next save, one extra copy can remain. If you place the same kind of item again before the server saves the earlier pickup, only you can take it until the new placement saves.
- **Loose items and cooking racks.** A saved drop becomes a nonstackable vanilla carrier that takes its own bag cell in a plain game. Reinstall in the same world to restore the item from the ground or from the solo player's or host's bag. Existing Tendril foods from older saves save as native meat supported by the rack, and return when that same food is still there.
- **Wisplights.** The game's Wisplight clears 15 m of mist while worn. With **Wisplight kinds** on, ten more kinds are crafted at the Galdr Table (level 1). Each recipe takes one Wisplight, 5 Wisps, 5 Refined Eitr and the themed material in the table below. Every kind clears the same 15 m worn mist, shares the features below, and adds one fixed role. With two utility slots from Inventory you can wear two Wisplights at once. Two different kinds give both roles, each with its own status and cooldown; the features every Wisplight shares run once. Each ball clears the mist around itself at the same radius, so two balls a little apart clear a slightly wider patch than one. Two of the same kind, or two of the game's own, give the role once; their gems and inscriptions count like those of any two utility items. Each flies its own ball, one at each shoulder, and the two keep a ball's width apart. The cooldown indicator shows the role that is ready last. With one utility slot, putting on another swaps the first into the bag cell you used. Every Wisplight takes rarity, sockets, gems and inscriptions like other utility gear: a crafted one can roll a tier, the Enchant tab ascends it, cuts sockets and sets gems, and what it holds counts while worn. Kind recipes follow the gear material rules above. The plain Wisplight has one entry in the end-game bosses' owner-bound Ascendant gear pool. Galdr Table conversions can carry its rarity to a kind. Kinds can appear in Mistlands chest variety without a tier and get one at a station.

| Kind | Material | While worn |
| --- | --- | --- |
| Vex Wisplight | 2 Seeker mandibles | Zaps an enemy fighting you for 15 damage every 2 s within 10 m (half spirit, half ordinary). |
| Bastion Wisplight | 2 Carapace | Takes 15 damage off one hit after armor, then recharges for 20 s; the ball dims while recharging. |
| Thunderhead Wisplight | 1 Thunderstone | Every 5 s, 18 lightning damage to one fighting enemy within 10 m, then 12 and 8 to up to two more enemies within 6 m of the last hit. |
| Shiver Wisplight | 2 Freeze glands | Melee enemies that hit you are slowed 30% for 3 s (15% on bosses), at most once per enemy every 6 s. |
| Decoy Wisplight | 3 Blood clots | When you are hit, draws that attacker toward the wisp for 3 s; bosses ignore it. 30 s cooldown after it works. |
| Salve Wisplight | 5 Royal jelly | Out of combat, heals you and nearby players and tames for 1.5 health every 3 s within 10 m; several Salve wisps do not stack. |
| Wellspring Wisplight | 5 Sap | +25% eitr regeneration while you are in combat (counts toward the suite eitr regen cap). |
| Kindle Wisplight | 2 Surtling cores | Holds off Cold from weather and night; Freezing still reaches you. |
| Gleaning Wisplight | 10 Dandelions | Up to 12 ready pickables within 15 m sparkle (berries, mushrooms, flint and the like); only you see them. |
| Shade Wisplight | 3 Black cores | While you crouch, its light goes out and enemies must come 25% closer to see you (counts toward the sight range cap). |

**Rarity makes the ability stronger.** A Wisplight with a rarity uses its rarity's column below instead of the number in the table above; reach and timing stay as they are. A Wisplight you already upgraded gets the stronger ability at once. A kind keeps the 15 m of worn mist at every rarity. The game's own Wisplight, and any kind while **Wisplight kinds** is off, clears a wider ring instead.

| Kind | What grows | No rarity | Uncommon | Rare | Legendary | Mythic | Ascendant |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Vex | Damage per zap | 15 | 17 | 20 | 24 | 30 | 38 |
| Thunderhead | First bolt; the two jumps grow by the same share | 18 | 21 | 24 | 29 | 36 | 45 |
| Bastion | Damage taken off one hit | 15 | 17 | 20 | 24 | 30 | 38 |
| Shiver | Slow on enemies that hit you; half on bosses | 30% | 32% | 35% | 39% | 44% | 50% |
| Decoy | Seconds the attacker is drawn away | 3 | 3.4 | 4 | 4.8 | 6 | 7.5 |
| Salve | Health healed every 3 s, out of combat | 1.5 | 1.7 | 2 | 2.4 | 3 | 3.8 |
| Wellspring | Eitr regeneration in combat | +25% | +28% | +31% | +35% | +40% | +45% |
| Kindle | Cold is always held off; Freezing is weaker by | 0% | 10% | 20% | 35% | 50% | 65% |
| Gleaning | Things that sparkle, and how far | 12, 15 m | 14, 17 m | 16, 20 m | 19, 24 m | 24, 30 m | 30, 38 m |
| Shade | How much closer enemies must come while you crouch | 25% | 28% | 31% | 35% | 40% | 45% |
| Wisplight | Mist cleared around you | 15 m | 16 m | 17 m | 18 m | 19 m | 20 m |

**Wisplight enchantments.** Seven enchantments roll only on Wisplights, each only on the kinds it does something for. A Wisplight also keeps every enchantment other utility gear can roll. The numbers are for a plain roll, from the enchantment's first rarity up to Ascendant; one item can show up to 15% less or more.

| Name | From rarity | Effect | Rolls on |
| --- | --- | --- | --- |
| Brightspark | Uncommon | The wisp's ability is 15.1% to 26.2% stronger. | Every kind |
| Farglow | Uncommon | The wisp reaches 20% to 34.8% farther, never past 40 m. | Vex, Thunderhead, Salve, Gleaning |
| Lingerlight | Rare | Your trail in the mist lasts 117 to 150 s instead of 60 s, and creatures the wisp warns of stay outlined 3.9 to 5 s. | Every Wisplight, the game's own too |
| Restless Wisp | Rare | The wisp is ready again 14.2% to 21.8% sooner. | Vex, Thunderhead, Bastion, Shiver, Decoy, Salve |
| Soulspark | Legendary | Each time the wisp strikes, shields, slows, lures or heals, you get 6.5 to 8.7 stamina, at most every 3 s. | Vex, Thunderhead, Bastion, Shiver, Decoy, Salve |
| Kinlight | Legendary | Players within 10 m get half of the wisp's ability. | Wellspring, Kindle, Shade |
| Twinlight | Mythic | While you wear two different Wisplight kinds, both abilities are 26.7% to 30.5% stronger. | Every kind |

Rarity and enchantments together never make an ability more than 3 times what it is with no rarity; Kindle's share stops at the 90% Cold cap. Slow still stops at 60%, eitr regeneration at 50%, and the sneaking and healing limits stay as they are. Each of two worn Wisplights uses its own rarity and its own enchantments. Two of one kind count once, as the stronger of the two. Twinlight needs two different kinds, and the game's own Wisplight is not one. With two Soulsparks worn the 3 s are shared. With Kinlight, a player near you gets half of your Wellspring's eitr regeneration while that player fights, half of your Shade's cut while that player crouches, and from your Kindle half of Cold's penalties and half of its Freezing share. The strongest wearer near counts, two never add up, a player's own Wisplight of that kind counts instead when it is stronger, and that player's own caps apply. Item cards, the worn status, the Enchant tab and the Compendium show each Wisplight's own numbers. Gems in a Wisplight keep doing what they do now.

**Shared while any Wisplight is worn.** **Way-finder:** in mist, leaves a mote every 4 m you travel; each lasts 60 s (about 160 m of trail per wisp); with Lingerlight they last longer and the trail is as much longer, up to about 400 m. In the Mistlands, map reveal radius is +20% (100 m becomes 120 m before other bonuses). **Sentinel:** when a Seeker, Seeker soldier, Seeker brood, Gjall or Tick enters the mist radius, the ball flares for 0.5 s and leans toward it; on your game the creature rims in the wisp's color for 2 s (4 s and 22 m reach on the plain Wisplight), or for a Lingerlight's seconds when those are longer. The same creature cannot trigger it again for 20 s; only you see the rim glow. **Light:** in caves, crypts and other interiors, and outdoors at night, the ball's own light rises to 60% of a held torch's range and brightness; crouching turns the boost off. **Personality:** after 3 s standing still out of combat the ball rests on your right shoulder; sitting or sleeping keep it on the shoulder at 40% light; in combat it circles faster; a hit jerks it away briefly. **Loot glint:** for 20 s after combat ends it hovers over nearby fight drops you did not make (5 drops for 6 s each on kinds, 8 for 10 s on the plain Wisplight), never picking anything up and staying within 12 m of you (8 m in mist). Attack kinds never strike players, tames or passive creatures; they only hit enemies already fighting you.

**On item stands and in lanterns.** On the flat or wall item stand, press the Wisplight's hotbar key while looking at the stand to place it in a small cradle; hold Use to take it back. The same hotbar gesture seats a Wisplight inside any of the five lantern pieces (Dvergr wall and pole lanterns, hooded lantern, lava lantern, Snow Lantern); hold Use to take it back. On the Snow Lantern a tap of Use still adds fuel. The lantern light takes the wisp's color. A seated or stand-mounted wisp clears 30 m of mist on every MeadWorks game while that object is loaded; each game keeps the 8 nearest seated wisps active. Aboard any ship your worn ring widens from 15 m to 30 m until you step off, easing over 3 s; Wispheart radius bonuses and every field cap at 40 m. Breaking the stand or lantern drops the wisp.

**Guests and dedicated servers.** When your game does not write the world file, placing a wisp on a stand or in a lantern needs a MeadWorks server. The item leaves your bag but stays reserved in your character save until the server confirms it after a world save. Other players see the mist, and another player with MeadWorks can take the wisp right away. If the server crashes before its next save, one extra copy can remain. If you seat the same kind of wisp again before the server saves the earlier pickup, only you can take it until the new placement saves. A plain server without MeadWorks still refuses these placements. Until MeadWorks is installed again, a plain game shows an empty stand but still holds the Wisplight; hold Use to take it. A kind on a stand is saved as a plain Wisplight carrier and restores when MeadWorks loads. A wisp seated in a lantern is kept in the world file and returns when MeadWorks loads; it cannot be taken out in a plain game.

**Plain server with MeadWorks on your client.** A worn kind still clears mist, keeps its light and cues on you, and Vex and Thunderhead use the game's damage calls. Decoy's pull needs MeadWorks on the game that simulates the creature, and Shiver slows only creatures your own game simulates. Salve heals only on games that run MeadWorks. A Wisplight's rarity and enchantments count on your own game for everything it does there. Decoy's pull and Salve's heal of another player or a tame are applied by the game that simulates them: with this version there they use your Wisplight's numbers, with an older MeadWorks there they use the numbers of a Wisplight with no rarity, and Soulspark pays for another game's heal only when that game runs this version. Kinlight reaches players whose game runs this version. With **Wisplight kinds** off the ten recipes hide and a worn kind acts as a plain Wisplight; nothing is deleted.

### Cast spells
Wands pair with a focus or shield. Reading a scroll teaches its spell and confirms learning without food effects. The Spellbook, or the Compendium Spellbook tab, lists every spell and selects the one a wand casts. Selecting the active spell again puts it away and the wand casts its own attack. The Next spell key, unbound by default, steps through the known spells. A spell cooling down shows its seconds on the hotbar. Spells, wands, foods and robes are listed below.

### Move and survive
- **Torches keep you warm.** A lit torch in your hand keeps you warm in cold weather. In freezing weather it lowers Freezing to Cold, or does nothing when In freezing weather is Off.
- **Equip while running.** You can equip and unequip while running without slowing down.
- **Gear in water.** Your weapons and tools stay in your hands while you swim.

### World chest loot
World loot chests in dungeons, camps and villages have a 15% chance on each fill or refill to add one stack in a free cell. The slot can give food, mead or ammunition from an unlocked biome, a native item from another chest table in the same biome, or a plain MeadWorks item at quality 1. Dungeon and fortress rewards stay out of overworld sibling pools. Thin pools have lower weight. Native loot takes priority.

Rarity gear and gems each roll independently at the first open after a fill when the chest has space. Rarity uses the opener's Magpie's Eye and the world's unlocks through Rare. The chest tracks which variety items it has given across all three variety families. On a server without MeadWorks, a fill run by a MeadWorks client gives the MeadWorks share to native supplies when available.

| Default chance | First fill | Refill |
|---|---:|---:|
| Variety stack | 15% | 15% |
| Rarity gear | 3% to 15% by world boss progress | 1.5% to 7.5% |
| Gem | 5% | 2.5% |

Wooden weapons appear on the first fill. When the first opener already knows one, its cell is exchanged for a native supply or sibling pick. At 0% variety or when those pools lack a replacement, the exchange draws from the original table.

## Settings

Press F8 and open the Equipment page. Every setting row has a hover tip describing its effect. Each page is feature cards in two columns. A row marked More sits under that card's More fold. The last column is the permission a setting starts with; the host or an admin can change it in game (see MeadWorks Core). Admins settings take the server's value for every player. Solo players, hosts and admins can edit every setting.

| Id | Name | Default | Who can change | Page | What it does |
| --- | --- | --- | --- | --- | --- |
| equipment.chest_item_chance | Chest variety % | 15 | Admins | Equipment / Rarity and loot | Chance per fill or refill to add one supply, sibling loot or MeadWorks stack (0 to 100). At 0, a known wooden weapon exchanges from its original table. Includes Dungeons refills. |
| equipment.dual_wield | Dual wield | On | Admins | Equipment / Combat | A second one-handed weapon can be held in the off hand. |
| equipment.fist_shields | Shields with fist weapons | On | Admins | Equipment / Combat | A shield can be held together with a fist weapon. |
| equipment.secondary_attacks | Secondary attacks | On | Admins | Equipment / Combat | A weapon without a secondary attack gets one borrowed from a similar weapon. |
| equipment.secondary_stamina | Secondary attack stamina | 1 | Admins | Equipment / Combat (More) | Multiplies the stamina cost of secondary attacks other than Flurry. 1 is normal (0.25 to 2). Under More. |
| equipment.secondary_cooldown | Secondary cooldown | 1 | Admins | Equipment / Combat (More) | Multiplies the wait between secondary attacks. 1 is normal and 0 removes it (0 to 2). Under More. |
| equipment.secondary_moves | Secondary moves | On | Admins | Equipment / Combat | Weapons have their own special moves on the secondary attack. |
| equipment.quickstep | Quickstep | Off | Admins | Equipment / Combat (More) | Dodging becomes a quick step: 2.5 meters for 70% of the stamina, and you are safe only during the step. Under More. |
| equipment.attack_overrides | Attack overrides | On | Admins | Equipment / Combat (More) | Applies the bow, crossbow and bomb presets and the changes in the server's attack file. Off leaves every weapon attack as the game made it. Under More. |
| equipment.bow_preset | Bow preset | Vanilla | Admins | Equipment / Combat (More) | Balanced makes bows cheaper and quicker to draw, with faster and straighter arrows. Hardcore does the opposite and lowers damage. Under More. |
| equipment.crossbow_preset | Crossbow preset | Vanilla | Admins | Equipment / Combat (More) | Balanced makes crossbows cheaper and quicker to reload, with faster and straighter bolts. Hardcore does the opposite and lowers damage. Under More. |
| equipment.bomb_preset | Bomb preset | Vanilla | Admins | Equipment / Combat (More) | Balanced makes bombs cheaper to throw, with a faster, straighter throw and a wider blast. Hardcore does the opposite. Under More. |
| equipment.attack_overrides_data | Attack overrides data (synced) | empty | Admins | Equipment / Combat (More), edited in its window | The attack changes the server sends to its players. The server fills it in; leave it as it is. Under More. |
| equipment.special_arrows | Special arrows | On | Admins | Equipment / Combat | Adds sixteen special arrows and sixteen special bolts with combat and utility effects. |
| equipment.adrenaline_hold | Adrenaline holds in a fight | On | Admins | Equipment / Combat | Adrenaline does not fade for 10 seconds after you hit an enemy or one hits you, even if you block or dodge. A missed swing or an unblocked hit still costs adrenaline. |
| equipment.summon_preset | Summon preset | Vanilla | Admins | Equipment / Magic (More) | Balanced gives summons more levels, time, numbers, damage and a shield. Hardcore gives fewer levels, less time and fewer summons. Under More. |
| equipment.summon_quality | Summon quality | 0 | Admins | Equipment / Magic (More) | Extra levels for summoned creatures, on top of the preset. Summons never go above level 6 (0 to 3). Listed under More only while one of these rows is off its default. |
| equipment.summon_lifetime | Summon lifetime % | 100 | Admins | Equipment / Magic (More) | How long summons last and how far they may stray from you, in percent of the preset (25 to 400). Hardcore caps lifetime at five minutes. Listed under More only while one of these rows is off its default. |
| equipment.summon_limit | Summon limit % | 100 | Admins | Equipment / Magic (More) | How many creatures can be summoned at once, in percent of the preset, rounded to whole creatures (50 to 300). Listed under More only while one of these rows is off its default. |
| equipment.summon_empower | Summon damage bonus % at skill 100 | 0 | Admins | Equipment / Magic (More) | Extra summon damage at Blood Magic 100, added to the preset's bonus (0 to 100). Lower skill gives less. Listed under More only while one of these rows is off its default. |
| equipment.summon_shield | Summon shield % of health | 0 | Admins | Equipment / Magic (More) | Extra shield for new summons, in percent of their health, added to the preset's shield (0 to 100). Listed under More only while one of these rows is off its default. |
| equipment.rarity | Item rarity | On | Admins | Equipment / Rarity and loot | World boss pairs unlock tiers in order: Eikthyr + Elder Uncommon, Bonemass + Moder Rare, Yagluth + Queen Legendary, then Fader Mythic; Common needs none and Enchant Ascend uses the same cap. |
| equipment.rarity_craft_chance | Craft rarity chance | 3% | Admins | Equipment / Rarity and loot (More) | Base chance for a fresh craft or a world chest to gain rarity (0 to 100%). Refills use half the resulting chest chance. Under More. |
| equipment.rarity_craft_per_boss | Craft rarity per boss | 1.5% | Admins | Equipment / Rarity and loot (More) | Percentage points added to crafting and world-chest rarity per world boss. The Frozen King counts on its final phase. Under More. |
| equipment.rarity_creature_chance | Creature rarity chance | 0.5% | Admins | Equipment / Rarity and loot (More) | Base chance for an eligible creature to drop rarity gear (0 to 100%). One star doubles it and two stars triple it. Under More. |
| equipment.rarity_creature_per_boss | Creature rarity per boss | 0.5% | Admins | Equipment / Rarity and loot (More) | Percentage points added to creature rarity per world boss before the star multiplier. Under More. |
| equipment.rarity_tiers | Rarity tier strength | Normal | Admins | Equipment / Rarity and loot (More) | Normal uses the built-in multipliers of every tier. Custom shows the ten tier sliders below; saved values that are not the built-in ones start as Custom and are kept. Under More. |
| equipment.rarity_stat_uncommon | Uncommon damage, armor and block | 1.05 | Admins | Equipment / Rarity and loot (More) | Tier multiplier (1 to 3). Shown under Custom. |
| equipment.rarity_stat_rare | Rare damage, armor and block | 1.1 | Admins | Equipment / Rarity and loot (More) | Tier multiplier (1 to 3). Shown under Custom. |
| equipment.rarity_stat_legendary | Legendary damage, armor and block | 1.35 | Admins | Equipment / Rarity and loot (More) | Tier multiplier (1 to 3). Shown under Custom. |
| equipment.rarity_stat_mythic | Mythic damage, armor and block | 1.5 | Admins | Equipment / Rarity and loot (More) | Tier multiplier (1 to 3). Shown under Custom. |
| equipment.rarity_stat_ascendant | Ascendant damage, armor and block | 1.7 | Admins | Equipment / Rarity and loot (More) | Tier multiplier (1 to 3). Shown under Custom. |
| equipment.rarity_durability_uncommon | Uncommon durability | 1.1 | Admins | Equipment / Rarity and loot (More) | Tier multiplier (1 to 4). Shown under Custom. |
| equipment.rarity_durability_rare | Rare durability | 1.25 | Admins | Equipment / Rarity and loot (More) | Tier multiplier (1 to 4). Shown under Custom. |
| equipment.rarity_durability_legendary | Legendary durability | 2 | Admins | Equipment / Rarity and loot (More) | Tier multiplier (1 to 4). Shown under Custom. |
| equipment.rarity_durability_mythic | Mythic durability | 2.5 | Admins | Equipment / Rarity and loot (More) | Tier multiplier (1 to 4). Shown under Custom. |
| equipment.rarity_durability_ascendant | Ascendant durability | 3 | Admins | Equipment / Rarity and loot (More) | Tier multiplier (1 to 4). Shown under Custom. |
| equipment.rarity_elite_drop_chance | Elite drop chance % | 5 | Admins | Equipment / Rarity and loot (More) | The chance that an elite creature drops gear, including utility gear and trinkets, from its boss-capped biome pool. Higher elite levels are more likely to drop higher rarities. Under More. |
| equipment.rarity_boss_drop_chance | Boss drop chance % | 17 | Admins | Equipment / Rarity and loot (More) | The chance that a boss drops a Mythic piece, in percent. Each repeat boss star adds 5. Under More. |
| equipment.rarity_endgame_drop_chance | End-game boss drop chance % | 100 | Admins | Equipment / Rarity and loot (More) | The chance that an end-game boss drops an Ascendant piece, in percent. Under More. |
| equipment.rarity_endgame_bosses | End-game bosses | Fader, FrozenKing, FrozenKing_p3 | Admins | Equipment / Rarity and loot (More) | The bosses that count as end-game, as a list of their names with commas between them. The Frozen King rolls on its final phase only. Under More. |
| equipment.rarity_frames | Rarity frames | On | Everyone | General / Game windows | Item slots show a frame in the color of the item's rarity. On the General page. |
| equipment.great_drop_alerts | Great drop alerts | On | Everyone | HUD / World | Plays a quiet chime when Legendary or better loot drops nearby. Travel also marks the spot with a temporary star. |
| equipment.loot_glow | Loot glow | On | Everyone | HUD / World | Dropped gear with a rarity glows softly on the ground. Rare and better drops stand under a pillar of light. On the HUD page. |
| equipment.bonuses | Bonuses | On | Admins | Equipment / Gems and bonuses | Gear rolls bonuses with rarity, including MeadWorks equipment. Weapons, armor, shields, bows, capes, packs, trinkets and tools qualify, and each class rolls from its own pool. |
| equipment.sockets | Gems | On | Admins | Equipment / Gems and bonuses | Rarity gear has sockets. Gems can be returned or fused at a station. |
| equipment.gem_chest_chance | Gem chest chance % | 5 | Admins | Equipment / Gems and bonuses (More) | Independent gem chance at first open after a fill. Refills use half this chance. Under More. |
| equipment.gem_creature_drop_chance | Gem creature drop chance % | 1 | Admins | Equipment / Gems and bonuses (More) | Gem chance for eligible non-elite creatures. One star doubles it and two stars triple it. Under More. |
| equipment.gem_elite_drop_chance | Gem elite drop chance % | 8 | Admins | Equipment / Gems and bonuses (More) | The chance that an elite creature drops a gem, in percent. Under More. |
| equipment.gem_boss_drop_chance | Gem boss drop chance % | 20 | Admins | Equipment / Gems and bonuses (More) | The chance that a boss drops a gem, in percent. Each repeat boss star adds 5. Under More. |
| equipment.trinkets | Trinkets | On | Admins | Equipment / Gems and bonuses | Adds trinkets, worn in a slot of their own. |
| equipment.compare_tooltip | Compare tooltip | On | Everyone | General / Game windows | An item's tooltip, and a recipe in the crafting window, compares it with what you wear in the same slot, or the best item of its kind in your bag. On the General page. |
| equipment.next_spell_key | Next spell | None | Everyone | Keys / Equipment (More) | Switches to the next spell you have learned. Under More. |
| equipment.warm_torch | Torches keep you warm | On | Admins | Equipment / Gear | A lit torch in your hand keeps you warm in cold weather. |
| equipment.warm_torch_freezing | In freezing weather | Cold | Admins | Equipment / Gear | What a torch does in freezing weather: Cold leaves you only cold, Off leaves you freezing. |
| equipment.wisplight_kinds | Wisplight kinds | On | Admins | Equipment / Gear | Adds ten Wisplight kinds, made at the Galdr Table, each with one role of its own. Off hides their recipes and a worn kind acts as a plain Wisplight; none is removed. |
| equipment.wisplight_brightness | Wisplight brightness | 100 | Everyone | Equipment / Gear | How bright Wisplight balls look to you, your own and other players': only your view changes. While you or the wearer crouch it counts as 100%, so sneaking is not affected. |

On a server, every setting above that starts at Admins takes the server's value for all players. An admin can switch any row to Admins or Everyone.

## Known limits

- Hearthflint, Gloamfang, Rootwhisper, Miner Charm, Wolfsong, Mistveil, and Abyssal run on the game simulating the affected creature or rock. On a plain server they work when your game owns the affected creature or rock. For a remote miner, the owner's game reads the trinket slot shared by Valheim.
- Thornsong uses the bird owner's game. Seafarer's rowing bonus uses the ship owner's game. For a remote helmsman it reads the visible trinket slot.
- Secondary moves act only when both players have Equipment.
- Quickstep and the Advanced presets are off or at Vanilla by default. Compare tooltip starts on.
- A modified client can ignore attack, move and summon numbers, because the attacker's own game applies them.
- The Enchant tab needs Crafting.
- A pack is an item only MeadWorks adds: without MeadWorks it stays in the character file and returns when MeadWorks is installed again. Items in dedicated slots, a worn pack's rows, the coin purse and bag stacks above the game's normal sizes are in the character's own item list and drop at your feet in a game without MeadWorks. Chests and graves are saved in the game's own format; items that format cannot hold stay with the world and return when MeadWorks is installed again. Save the world with MeadWorks before removing it.
- The attack file must be strict JSON of at most 256 KB and 128 items. Otherwise one warning is logged and everyone gets the normal attacks. On a server the server's file applies to everyone and a client's own file is ignored. Edits apply on the next world start.
- Summon birth shields and damage are stored on the creature. Settings changed later affect new summons only.
- Existing Tendril foods from older saves need Equipment on the cooking station's owner. A client without it can clear an unknown cooking slot and lose the food.
- Seated wisps in lantern pieces are kept in the world file without MeadWorks and cannot be taken out until MeadWorks loads again.
- A kind on an item stand looks empty in a plain game; the carrier Wisplight is still there and restores when MeadWorks loads.
- Decoy needs MeadWorks on the game that simulates the affected creature. On a plain server Shiver slows only creatures your own game simulates. Salve healing runs only on MeadWorks games.
- Each game activates at most eight seated wisps for mist clearing; farther ones stay off until you move closer.
- No mist field, worn or seated, grows past 40 m after bonuses.

## Presets

The Compendium Presets tab shows each known item with its preset multipliers and original → adjusted values. The effective preset is highlighted. When the detail pane is narrow, each preset gets its own block. Attack overrides lists named file factors for known items. File fields replace preset fields. Summons compares the preset values, including lifetime and shield durations. Advanced sliders add to those values. Damage and shields are fixed at birth, and changing settings affects future summons.

### Bow

| Stat | Vanilla | Balanced | Hardcore |
| --- | --- | --- | --- |
| Damage | ×1 | ×1 | ×0.9 |
| Velocity | ×1 | ×1.15 | ×0.9 |
| Accuracy | ×1 | ×0.85 | ×1.25 |
| Draw time | ×1 | ×0.9 | ×1.15 |
| Draw stamina | ×1 | ×0.85 | ×1.25 |
| Blast | ×1 | ×1 | ×1 |

### Crossbow

| Stat | Vanilla | Balanced | Hardcore |
| --- | --- | --- | --- |
| Damage | ×1 | ×1 | ×0.9 |
| Stamina | ×1 | ×0.85 | ×1.2 |
| Velocity | ×1 | ×1.1 | ×0.9 |
| Accuracy | ×1 | ×0.85 | ×1.25 |
| Reload time | ×1 | ×0.85 | ×1.25 |
| Blast | ×1 | ×1 | ×1 |

### Bomb

| Stat | Vanilla | Balanced | Hardcore |
| --- | --- | --- | --- |
| Damage | ×1 | ×1 | ×1 |
| Stamina | ×1 | ×0.85 | ×1.25 |
| Velocity | ×1 | ×1.1 | ×0.9 |
| Accuracy | ×1 | ×0.85 | ×1.25 |
| Blast | ×1 | ×1.15 | ×0.85 |

### Summons

| Stat | Vanilla | Balanced | Hardcore |
| --- | --- | --- | --- |
| Stars added | 0 | 1 | -1 |
| Lifetime factor | ×1 | ×1.5 | ×0.5 |
| Lifetime ceiling | none | none | 5 min |
| Limit factor | ×1 | ×1.5 | ×0.67 |
| Damage bonus at skill 100 | 0% | 25% | 0% |
| Shield share of max health | 0% | 25% | 0% |
| Shield duration | 0 s | 20 s | 0 s |

A summon's shield shows as a small cyan marker above it for every player nearby, and it goes when the shield is used up or runs out. Shields and damage bonuses are fixed when the creature is summoned, and they stay with it if it changes owner or you reload. A world cap counts the creatures that are loaded. Weapon quality limits use the staff's quality before the scaling.

## New items

### New weapons
Twenty-three weapons join the game. Each has the secondary move of its family, and most sit between two vanilla weapons of that family. MeadWorks recipes, on the Core page, turns the recipes off.

| Weapon | Type | Station | Recipe | Damage profile |
| --- | --- | --- | --- | --- |
| Hearthflint Dirk | Knife | Workbench 2 | Flint 4, Wood 2, Leather Scraps 2 | Flint knife and copper knife |
| Frostglass Stiletto | Knife | Forge 3 | Silver 10, Crystal 2, Freeze Gland 3 | Silver knife and black metal knife, with spirit damage |
| Gale Saber | Sword | Forge 1 | Bronze 8, Fine Wood 2, Resin 2 | Bronze sword and iron sword |
| Hoarwind Longsword | Sword | Forge 3 | Silver 40, Wolf Pelt 2, Crystal 3 | 90 slash and 15 spirit, +11 total per quality level, 12 stamina and 40 force |
| Splitbark Hatchet | Axe | Workbench 1 | Flint 6, Wood 4 | Flint axe and bronze axe |
| Marshreaver Axe | Axe | Forge 2 | Iron 20, Elder Bark 4, Leather Scraps 2 | Iron axe and black metal axe |
| Stoneward Cudgel | Mace | Forge 1 | Bronze 8, Stone 4, Leather Scraps 3 | Bronze mace and iron mace |
| Cragbreaker Mace | Mace | Forge 3 | Silver 30, Obsidian 10, Wolf Fang 5 | 58.6 blunt, 27.6 frost and 13.8 spirit, +6 frost per quality level, 12 stamina |
| Briar Lance | Spear | Workbench 1 | Flint 10, Fine Wood 5, Thistle 2 | Flint spear and bronze spear |
| Wolfsong Pike | Spear | Workbench 2 | Wolf Fang 2, Fine Wood 10, Wolf Pelt 4 | 71 pierce, +6 per quality level, 13 stamina, 20 force, 75 base durability and 1.5 weight |
| Stubble Spear | Spear | Forge 3 | Black Metal 10, Fine Wood 10, Linen Thread 3 | 95 pierce and a recoverable throw |
| Ridgeline Glaive | Atgeir | Forge 1 | Bronze 8, Fine Wood 10, Leather Scraps 2 | Bronze atgeir and iron atgeir |
| Gravewind Halberd | Atgeir | Forge 2 | Iron 30, Elder Bark 10, Chain 2 | Iron atgeir and black metal atgeir |
| Gloamfang Battleaxe | Battleaxe | Forge 2 | Iron 35, Elder Bark 30, Chain 4 | Battleaxe and black metal battleaxe |
| Boulderfall Maul | Sledge | Workbench 2 | Iron 30, Yggdrasil Wood 10, Stone 4 | 52.5 blunt, +6 per quality level, 20 stamina, 175 force and 100 base durability |
| Thornsong Shortbow | Bow | Workbench 1 | Wood 10, Leather Scraps 8 | Bow and fine wood bow |
| Duskreed Longbow | Bow | Forge 1 | Fine Wood 10, Iron 20, Feathers 10, Deer Hide 2 | Huntsman bow and Draugr fang bow |
| Rivetspitter Crossbow | Crossbow | Black forge 1 | Wood 6, Iron 4, Root 2 | 190 pierce, +2.85 per quality level, 133 chop, 200 force and 100 base durability |
| Needlefall Arbalest | Crossbow | Black forge 1 | Wood 10, Iron 8, Root 4 | Arbalest and Ripper |
| Deepvein Pick | Pickaxe | Forge 2 | Iron 20, Elder Bark 3 | Iron pickaxe and black metal pickaxe |
| Thornfell Claymore | Greatsword | Workbench 1 | Iron 30, Elder Bark 20, Troll Hide 5 | 75.5 slash and +3.5 per quality level |
| Longbarrow Greatsword | Greatsword | Black forge 3 | Black Metal 30, Lox Pelt 5, Needle 3 | Slayer and Krom |
| Rimeclaw Gauntlets | Fist weapon | Workbench 2 | Silver 2, Wolf Pelt 2, Leather Scraps 4 | 24 slash, +3.8 per quality level, 19 force, 285 base durability and 6 stamina |

### Cape and tower shield
Rainbark Mantle is a Black Forest cape, crafted at a workbench (level 3) from Troll Hide 8 and Bone Fragments 4. While you are Wet and exposed to rain on land, it restores half of the stamina regeneration Wet removes. It does not apply under a roof, inside a shield, or while swimming or wading.

Husk Gate is a Mistlands tower shield with 122 base block armor and 6 more per quality level, crafted at a Black Forge from Carapace 15, Scale Hide 8 and Yggdrasil Wood 10. Husk Gate slows movement by 10% and cannot parry.

### Ward shields
Seven craftable wards span Meadows through Ashlands: Hearthwood Ward, Barkwarden Heater, Mirewall Kite, Rimeguard Aegis, Stormwall Bulwark, Mistveil Ward and Cinderlock Rampart. Hearthwood has no resistance. The others reduce poison, lightning, frost, pierce, spirit and fire damage, in that order, by 10% while equipped.

### Offhand foci
Four foci are held like shields: Hollowglass (Black Forest), Mirelight (Swamp), Rimeheart (Mountain) and Veilglow (Mistlands). Each blocks at 40% of the matching vanilla shield, and gives eitr regeneration +10, 15, 20 and 25% and Elemental Magic +3, 5, 8 and 10. The bonuses stay while the focus is sheathed on your back and end when it is unequipped, leaves your inventory or you die. Hollowglass costs Fine Wood 10, Surtling Core 4 and Leather Scraps 4.

### Augur robes
Four sets, each with a hood, a robe and trousers: Meadow Augur (earth and ochre), Barkweaver (leaf green), Hoarfrost Augur (frost blue) and Duskfield Augur (dusk purple). Base armor per piece is 8.8, 10.4, 14.4 and 16, respectively, with +2 per quality level. Eitr regeneration is 55%, 65%, 80% and 90% of the matching mage gear. Three matching pieces give Elemental Magic +3, 5, 8 and 10. Mixed sets give no set bonus.

### Wands
Five one-handed wands pair with a focus or shield: Kindling (Black Forest, forge 1), Rootwhisper (Swamp, forge 2), Rimeshard (Mountain, forge 3), Stormreed (Plains, forge 5) and Cinder (Ashlands, Galdr table 2). Kindling, Rootwhisper and Rimeshard cast their donor staff's attack at 0.6 of the damage, 0.65 of the eitr and 0.7 of the cast time. Stormreed and Cinder use their own eitr costs. Cinder casts a fire bolt at 1.5 times Kindling's damage. Hold the attack to charge for up to one second: damage rises to 1.8 times and eitr to 1.5 times. Eitr is paid once, when the projectile leaves. A wand with Breathspell pays missing eitr in stamina at that release. A cast that still cannot be paid does not fire. The game's own draw indicator shows the charge.

### Spellbook and scrolls
The Spellbook, Ember Bolt and Frost Orb scrolls are crafted at forge level 1. The book costs Leather Scraps 4, Fine Wood 4, Bronze 2 and Coal 2; each early scroll costs Leather Scraps 1, Feathers 1 and Resin 2 (Ember Bolt) or Greydwarf Eye 2 (Frost Orb). The other six scrolls stay at the Galdr table. Reading a scroll teaches its spell and confirms learning without food effects. The book, or the Compendium SPELLBOOK tab, lists every spell with its eitr cost, effect, cooldown and the Elemental Magic level it needs, and selects the one a wand casts. An optional **Next spell** key, unbound by default, steps through the known spells and back to the wand's own attack. While a spell is cooling down the hotbar counts the seconds.

| Spell | Eitr | Effect | Cooldown | Elemental Magic |
| --- | --- | --- | --- | --- |
| Ember Bolt | 22.75 | Fire | none | 0 |
| Frost Orb | 22.75 | Frost | none | 10 |
| Briar Snare | 27.3 | Pierce | 8 s | 15 |
| Cluster Spark | 34.13 | Fire | 6 s | 25 |
| Stormlash | 27.3 | Lightning | 2 s | 20 |
| Warding Veil | 34.13 | Shield, 0.6 of the shield staff | 15 s | 20 |
| Mending Light | 34.13 | Heal, 240 in eight ticks over 3.5 s | 15 s | 25 |
| Ash Burst | 45.5 | Fire, 6 m blast | 20 s | 40 |

Costs are the same on every wand. Cooldowns are kept for the session and start again after a relog.

### Utility belts

All four belts are worn in utility slots and can roll rarity, take Ring inscriptions and use the Utility gem column. With Inventory's Utility slots at 2, two utility items can grant their effects at once. The first utility slot supplies the visible belt.

| Belt | Biome | Effect | Station | Recipe |
| --- | --- | --- | --- | --- |
| Chartmaker's Belt | Meadows | Marks loaded dungeon entrances, camps and tar pits with ordinary map pins. Skips places within 10 m of a saved pin. | Workbench 2 | Deer Hide 4, Leather Scraps 6, Feathers 6, Coal 4 |
| Cragfoot Harness | Mountain | Keeps your footing on slopes up to 46°. If you also have Ridgecloak, the greater grip applies. | Workbench 2 | Wolf Pelt 4, Wolf Fang 6, Silver 4 |
| Fieldsmith's Belt | Plains | When you gain Rested, restores up to 25% of maximum durability to gear you wear or hold. Crafting's Repair costs materials setting prices the durability restored. It draws from your bag first, then eligible nearby chests, and skips gear you cannot afford to repair. | Forge 2 | Black Metal 6, Lox Pelt 2, Linen Thread 8 |
| Driftline Girdle | Ocean | Prevents drowning damage when you run out of stamina in the water. | Workbench 2 | Chitin 8, Serpent Scale 4, Leather Scraps 8 |

Without MeadWorks Crafting, or with Repair costs materials off, the repair is free like any repair.

### Packs
Three packs are worn in MeadWorks Inventory's PACK cell, independent of Dedicated slots and beside up to two utility items. Each is made where the cape of its hide is made: at the Workbench, with MeadWorks recipes (Core page) and Backpacks (Inventory page) on.

| Pack | Rows | Carry weight | Recipe |
| --- | --- | --- |
| Hide pack | 1 | 25 | Deer Hide 6, Leather Scraps 8, Resin 4 |
| Troll-hide pack | 2 | 50 | Troll Hide 8, Leather Scraps 10, Bronze 2 |
| Lox-hide pack | 3 | 75 | Lox Pelt 4, Linen Thread 10, Silver 2 |

Wearing a pack and its rows need Inventory. Without Inventory, or while Backpacks is off, a pack is an unworn item in the bag or a chest, gives no carry weight, and is neither crafted nor found in chests. A pack has one quality, no durability and no sale value. Only one pack is worn at a time. A pack from an earlier version works again: put it on.

### Eitr foods
Five cauldron foods give half of their total as eitr and a quarter each as health and stamina. Their totals, duration and regeneration follow Queens Jam for Honeyed Capcake, Carrot Soup for Glowcap Stew, Turnip Stew for Marsh Eitr Pudding, Eyescream for Rimeberry Wrap and Blood Pudding for Duskbread Platter. Misted Magecap Roll gives 28 health, 14 stamina and 85 eitr, with Mushroom Omelette's duration and regeneration.

### Special arrows
Arrows are crafted 20 at a time. The base stack size is 100. Inventory's default Stack multiplier of 2 raises it to 200, and per-item stack settings can set a different cap. The multiplier also scales custom arrow weight once.

Overlapping patches deal one pulse per second of each kind to a creature inside. Ember and Bramble can both affect the same creature.

| Arrow | Station | Effect | Recipe |
| --- | --- | --- | --- |
| Ember | Forge 1 | Bronze Arrow pierce with fire. Leaves a 3 m burning patch for 5 s. It deals 25% of the shot's fire damage per second to creatures in the patch. On a creature hit, fire also spreads to one nearby enemy within 3 m. | Fire Arrow 20, Wood 8, Feathers 2, Resin 4, Surtling Core 1 |
| Bramble | Forge 2 | Iron Arrow pierce. Roots the target for 3 s and leaves a 4 m thorn patch for 5 s. Enemies inside move at half speed and bleed 3 pierce damage per second. | Ironhead Arrow 20, Ancient Bark 4, Feathers 2, Thistle 2, Guck 1 |
| Thunder | Forge 3 | Obsidian Arrow damage as lightning. Jumps to up to 3 more enemies within 8 m, each jump at 70% of the one before. Wet targets take 50% more total damage before armor, including the game's Wet lightning bonus. | Obsidian Arrow 20, Fine Wood 8, Feathers 2, Obsidian 2, Crystal 1 |
| Whistling | Forge 4 | Needle Arrow pierce and eight times the stagger. Draws untamed creatures within 25 m and 4 m vertically that have line of sight to the impact to investigate for 6 s; bosses are ignored. Marks the target for 8 s, increasing all damage it takes by 15%. | Needle Arrow 20, Fine Wood 8, Feathers 2, Bone Fragments 2, Linen Thread 1 |
| Longline | Workbench 2 | Hauls a kill’s drops to the shooter from up to 40 m. Spent arrows can be picked up from ground and structures. | Flinthead Arrow 20, Leather Scraps 4, Resin 2 |
| Bloodtrail | Workbench 2 | Ground marks show recent movement. The map pin lasts 60 s and appears within 60 m of the creature. | Flinthead Arrow 20, Raspberry 4, Coal 2 |
| Flare | Workbench 2 | Sticks where it lands and lights 15 m for 90 s, up to three per shooter. | Fire Arrow 20, Resin 4, Greydwarf Eye 2 |
| Thumper | Forge 1 | Converts the shot’s physical damage to blunt and doubles pushback. Elemental damage keeps its type. | Bronzehead Arrow 20, Stone 8, Leather Scraps 2 |
| Poultice | Workbench 3 | Heals another player or tame for 12% of maximum health over 10 s. Each target can receive one treatment every 30 s. | Wood Arrow 20, Honey 2, Bloodbag 2 |
| Fowler | Forge 3 | Grounds flying creatures for 6 s, except bosses. | Obsidian Arrow 20, Chain 1, Leather Scraps 4 |
| Floe | Workbench 4 | Forms a 4 m ice platform on water for 25 s, up to two per shooter. | Frost Arrow 20, Freeze Gland 2 |
| Threader | Workbench 4 | Passes through two more enemies for 70% and 50% of the shot’s damage. | Needle Arrow 20, Needle 4, Tar 2 |
| Stifle | Workbench 4 | Blocks spells, ranged attacks and summons for 6 s, except on bosses. | Needle Arrow 20, Guck 2, Entrails 4 |
| Mistbreak | Black Forge 1 | Clears mist within 12 m for 45 s, one active per shooter. | Carapace Arrow 20, Wisp 2, Sap 2 |
| Sapper | Black Forge 2 | Deals triple damage as blunt against world-built structures and spawners. Player-built pieces take the regular shot. | Charred Arrow 20, Sulfur 2, Proustite Powder 1 |
| Gouge | Black Forge 3 | Lowers blunt, slash and pierce resistance one step for 10 s for every attacker, except against bosses. | Bloodgold Arrow 20, Frostcore 1, Obsidian 4 |

### Special bolts
Flare, Thumper, Longline, Poultice, Fowler, Bloodtrail, Floe, Threader, Stifle, Mistbreak, Sapper, Gouge, Ember, Bramble, Thunder and Whistling each have a crossbow bolt with the same effect as the arrow above.

At Black Forge 1, use 20 native bolts and the other ingredients from the matching arrow recipe to craft 20 special bolts. Mistbreak uses Carapace Bolts, Sapper uses Charred Bolts, Gouge uses Bloodgold Bolts, and the other thirteen use Bone Bolts. Thumper converts physical damage to blunt, Thunder uses lightning, and Ember converts part of its pierce to fire. Poultice heals eligible targets and deals no damage.

### Trinkets
Eight crafted trinkets, worn in a slot of their own, one quality each. With Inventory two different trinkets can be worn at once. All eight can carry Ring inscriptions.

| Trinket | Effect | Recipe |
| --- | --- | --- |
| Hearth ring | Rested lasts 10% longer. | Bronze 2, Resin 5, Raspberry 5 |
| Ember ring | Frost resistant at the game's Resistant level. A stronger resistance you already have is kept. | Bronze 2, Surtling Core 1, Coal 5 |
| Seafarer band | Swim speed +15%, swim stamina use -10%. | Bronze 2, Chitin 3, Serpent Scale 2 |
| Wolfsbane ring | All attack damage +10% at night. | Silver 2, Wolf Fang 3, Crystal 1 |
| Miner charm | Pickaxe damage +20%. | Iron 2, Copper 4, Stone 10 |
| Forager charm | 25% chance that picking a pickable gives one extra item. | Fine Wood 4, Blueberries 10, Thistle 5 |
| Traveler knot | Run stamina drain -10%. | Leather Scraps 6, Deer Hide 2, Feathers 4 |
| Wardstone pendant | Block power of the item you hold +10%. | Iron 3, Draugr Trophy 1, Bronze 1 |

### Gems
Sockets sit in weapons, bows, shields, armor, capes, packs, trinkets, utility gear and tools (scythes and shovels included), including MeadWorks gear. Common starts with no sockets, Uncommon with one, Rare with two, Legendary with three, Mythic with four, and Ascendant with five. Gear gains any missing tier sockets on load and keeps its gems. Gems are socketed and returned intact on the Enchant tab. Taking a gem out needs a free bag cell.

Eligible normal creatures have a 1% gem chance, doubled or tripled by stars. Elites use their own 8% chance and bosses use 20%. World chests roll independently for one of the 21 gem kinds on first open after each fill. Fresh gem rolls give each kind a 1-in-21 share. Chest refills avoid gem kinds already awarded there until all available kinds have appeared. Normal creatures, elites and chests roll 50% Uncommon, 35% Rare and 15% Legendary. Bosses roll 35% Rare and 65% Legendary before Fader has been defeated in the world. Once Fader is defeated, boss gems roll 30% Rare, 50% Legendary and 20% Mythic. Each end-game boss that drops Ascendant gear also drops one random Ascendant gem, including only the final phase of the Frozen King. Ascendant gems are drop-only and can be traded and socketed by anyone. Splintering copies, raised Headsman fighters and the earlier Frozen King phases grant no gems.

Uncommon, Rare, Legendary, Mythic, and Ascendant gems give 60%, 100%, 160%, 220%, and 300% of the effect amounts below. Each effect adds into one total with every other MeadWorks source and stops at the cap listed under Caps. Timed effects last 60%, 100% and 160% of the times shown at Uncommon, Rare and Legendary; Mythic and Ascendant keep the Legendary length. Ranges are the same at every tier. A gem's tooltip shows its effects by item type, the Compendium lists all five tiers, and Enchant shows the chosen gem's effect on the selected gear.

| Gem | In a weapon | In armor | In a shield |
| --- | --- | --- | --- |
| Garnet | +8% damage | +30 max health | +25% block power |
| Sunstone | +6 fire damage | +15% fire resistance | Attackers burn 2 a second for 3 s |
| Citrine | +5% attack speed, including bow draws, crossbow and Dundr reloads, and wand charging | +20 max stamina | Block stamina cost -10% |
| Peridot | +4 poison a second for 5 s when the target's owner can verify the socket | +10% poison resistance | A parry skips one poison tick for each Rare Peridot, and at least one. The rest still apply. |
| Malachite | Heals 1% of max health on hit | +0.5 health regeneration a second | A parry heals 5 |
| Aquamarine | +6 frost damage | +15% frost resistance | Blocked attackers are slowed 15% for 2 s, including attackers controlled by another player |
| Sapphire | +2 stamina on hit | +1 stamina regeneration a second | +10% parry window |
| Amethyst | +15% sneak attack damage | +20 max eitr | Allies within 4 m get +3% block |
| Onyx | +10% damage to elites | +4 armor | +10% armor while blocking |
| Moonstone | +6 lightning damage | +15% lightning resistance | A parry sparks 8 damage to enemies within 4 m |
| Rose Quartz | 2% of damage dealt returned as health | Food healing +10% | Heals allies within 4 m, 1 a second |
| Opal | +2 damage of each element | +5% all resistances | +5% block power and +5% armor |
| Hematite | +10% stagger dealt | Hits stagger you 8% less | Blocks push attackers back 20% farther |
| Lapis | +2 eitr on hit | +4% eitr regeneration | A parry restores 5 eitr |
| Spinel | -6% attack stamina, including bow draws and reloads. Staffs and wands cost 6% less eitr. | Stamina regeneration starts 8% sooner | A parry gives +6% attack speed for 4 s |
| Moss Agate | -10% weapon durability use | +10 carry weight | -15% shield durability use |
| Labradorite | +6 spirit damage | Enemies must come 4% closer to see you | Blocked attackers deal 6% less damage for 3 s |
| Smoky Quartz | +12% damage below half health | +6% healing from meads | +15% adrenaline from blocks and parries |
| Carnelian | 12.5% less material for repair | 10% more Crafting and Cooking XP | 12.5% less material for repair |
| Tiger's Eye | 12.5% more axe damage to trees and logs | 5% less stamina for chopping, mining and harvesting | Tamed animals within 10 m take 10% less damage |
| Turquoise | 6.17% more damage aboard a ship or mounted | Mount spends 6.17% less stamina | 5% less damage aboard a ship |

Tools (Hammer, Hoe, Cultivator, Fishing rod, Scythe, Shovel and pickaxes), trinkets and capes have their own effects. Axes count as weapons; packs and other armor use the armor column. The trinket column is for the game's own trinkets, whose gems fire with the trinket's adrenaline effect. The eight MeadWorks trinkets have no such effect, so gems in them use the utility effects below.

| Gem | In a tool | In a trinket | In a cape |
| --- | --- | --- | --- |
| Garnet | +10% damage to trees, rocks and ore | +10% adrenaline gained | +10 max health |
| Sunstone | 5% chance of one extra drop | Trinket effect lasts 15% longer | Cold and Freezing are 15% weaker |
| Citrine | -15% stamina per use | +15% adrenaline from dodges | -10% run stamina |
| Peridot | -12% durability wear | Adrenaline fades 25% slower | Wet wears off 15% sooner |
| Malachite | +0.5 health regeneration a second while held | Heals 10 when the trinket triggers | +1 health regeneration a second out of combat |
| Aquamarine | +5% move speed while held | +10% move speed for 5 s when it triggers | -15% swim stamina |
| Sapphire | +1 stamina regeneration a second while held | Restores 20 stamina when it triggers | -15% jump stamina |
| Amethyst | +15% skill gain for the tool's skill | Restores 15 eitr when it triggers | -15% noise while sneaking |
| Onyx | +20% max durability | +10 armor for 5 s when it triggers | -12% fall damage |
| Moonstone | Hits on rock and ore splash 15% to rock within 2 m | The trigger sparks 10 lightning damage within 4 m | +5% move speed in rain and storms |
| Rose Quartz | +20 carry weight while held | The trigger heals allies within 4 m for 10 | Rested lasts 10% longer |
| Opal | +4% resource damage, -5% stamina per use, -8% wear | +5% adrenaline gained, effect lasts 5% longer | -5% run, swim and jump stamina |
| Hematite | -15% knockback while held | The trigger deals 30 stagger to enemies within 4 m | Staggers on you end 10% sooner |
| Lapis | +8% tool reach | +8% eitr regeneration for 5 s on trigger | +8 max eitr |
| Spinel | Tools swing 8% faster | +6% attack speed for 5 s on trigger | +4% run speed |
| Moss Agate | Food drains 6% slower while held | Keeps 8% of adrenaline after the trigger | +8 max stamina |
| Labradorite | Tool work is 12% quieter | +15% adrenaline from sneak attacks | +8% sneak speed |
| Smoky Quartz | -12% fall damage while held | 5% less damage taken for 5 s on trigger | +3 armor |
| Carnelian | 12.5% less material for repair | Restores 2.5% held-item durability on trigger | Smelter loads you add run 5% faster |
| Tiger's Eye | Restores 3.83 stamina when you finish a rock, crop or fish | 18.33% less tool stamina for 10 s on trigger | Animals within 10 m tame 6.17% sooner |
| Turquoise | Hooked fish stop struggling 10% sooner | Restores 12.5% mount stamina on trigger | Adds 3.67% sail force to the ship you steer |

Gems in the four utility belts, Megingjord, Wishbone, Wisplight, other worn utility items and the MeadWorks trinkets use the effects below. Both utility slots count. Packs use the armor effects. Gems already in a utility item keep their rarity and switch to its utility effect.

| Gem | In a utility item at Rare | Total cap |
| --- | --- | --- |
| Garnet | 20% less movement penalty from gear | 90% |
| Sunstone | 5% chance to keep a mead or food you use | 50% |
| Citrine | Recovery meads ready 10% sooner | 50% |
| Peridot | Food lasts 5% longer | 50% from gems, 80% in all |
| Malachite | +5% healing received | 50% |
| Aquamarine | +15% map reveal radius | 100% from gems, 250% in all |
| Sapphire | 10% less dodge stamina | 50% |
| Amethyst | 15% less skill loss on death | 75% |
| Onyx | 15% less knockback | 75% |
| Moonstone | 15% less sneak stamina | 75% |
| Rose Quartz | +20% pickup range | 100% |
| Opal | 2% longer food, 4% sooner meads, +6% pickup range | Same caps as Peridot, Citrine and Rose Quartz |
| Hematite | +15 carry weight | 120 from gems, 270 in all |
| Lapis | +4% skill gain | 90% from gems, 120% in all |
| Spinel | A kill restores 6 stamina | 36 stamina on kill |
| Moss Agate | 4% chance of one extra berry, mushroom or other pickable | 30% extra drop |
| Labradorite | +4% move speed at night and in dungeons | 30% from gems, 55% in all |
| Smoky Quartz | Cold and Freezing are 10% weaker | 90% less |
| Carnelian | 3.83% chance to keep one crafting material | 23% chance |
| Tiger's Eye | 10% chance of one extra honey per harvest | 30% chance |
| Turquoise | 10% more Fishing, Sailing and Riding XP | 60% more |

Carnelian's repair discounts round down and keep at least one unit of every charged material. The card shows when the repair discount is inactive. The crafting save applies to a stackable material charged from the bag in an ordinary recipe. Crafting must still meet the normal material requirement. Station speed applies to ore or other inputs manually added through a smelter's native input, one queued unit at a time. Bulk and automatic loading use their usual speed. A station whose owner changes clears old speed marks when a MeadWorks owner next handles it.

Tiger's Eye needs an axe for the weapon effect and a pickaxe, scythe or fishing rod for the finishing effect. The axe stamina saving comes back after a valid chop. Turquoise shortens the fish's struggle bursts and increases sail force with the sail raised. Sailing experience requires MeadWorks Skills. Mount, hive, taming and station effects run on the object owner. A plain owner leaves those effects at the game's normal values.

Where two numbers are given, inscriptions add to the same total above what gems can reach.

Citrine and Opal shorten the wait after a health, stamina or eitr mead only when its recovery finishes before the timer. The timer cannot cut its recovery short. Resistance meads keep their full duration.

### Caps
Every MeadWorks source of one effect adds into one total: gems in every item type, inscriptions and trinkets, and passive powers from Skills. The total stops at one cap. The game's own gear, food, meads and surroundings are outside it. A worn item's card says At cap for each capped total it adds to, and each gem's Compendium page lists its caps. Stats → Gear effects keeps the worn gear's own values and marks rows where the combined total is at cap. Totals are worked out from what is worn, so gear made before 1.2.2 follows the caps without any change to it.

| Effect | Cap |
| --- | --- |
| Block, attack, run, swim, jump, sneak, dodge, build and fishing stamina | 75% less, and never below 10% of the game's cost |
| Tool wear, fall damage, knockback, skill loss on death | 75% less |
| Fire, frost, lightning and poison damage taken | 90% less |
| Cold, Wet, sneak noise, gear movement penalty | 90% less |
| Stagger duration, stagger buildup, slow on attackers | 60% |
| Enemy sight range, eitr regeneration, mead healing | 50% |
| Attack speed | +30% |
| Movement speed from passive powers, gems and inscriptions | +55%, or +60% while a movement gem trigger runs |

Gem bonuses for one player stop at what six Rare gems of that kind give, whatever the rarity and number of sockets: +180 max health, +120 max stamina, +120 max eitr, +24 armor, +3 health and +6 stamina regeneration a second, and +30% move speed (+60% while a trinket trigger runs). Stamina regeneration from gems waits while the game's own regeneration delay runs. Inscriptions keep their own caps, and the two add.

The six-Rare ceilings for Spinel’s eitr saving and stamina recovery delay, Labradorite’s tool noise and Smoky Quartz’s trigger protection are 36%, 48%, 72% and 30% respectively.

Fimbulplate, Wispheart, Wyrmtooth Band and Bloodoath Ring count once: several worn items with the same one give what a single slot gives. Timed effects sit inside the same caps: Longmarch, a rally, Skirmish Cadence and Cleavestride return gear movement penalty up to the 90% total, and Sprayweave and Ashward Grip cut knockback by 75%.

### Enchant
The Enchant tab has five actions: Socket, Cut socket, Fuse gems, Reroll and Ascend. Every action works at any crafting station you can use, within that station's own reach, so a wider Station reach in Crafting counts. A ward does not stop it, as with the game's own stations. Paid changes show the outcome, cost and odds. With Crafting installed and its Use nearby chests setting on, Cut socket, Fuse gems, Reroll and Ascend count and pay their materials, gems and steering trophies from your bag first and then from nearby crafting chests. The gems offered for a socket include those in the same chests, and the gem you choose is taken from your bag or its chest as the socket is filled. The row button runs Socket, Cut socket, Reroll and Ascend. By default that press asks for another press. In Crafting settings, turn off Confirm enchanting for one press on the row, or Confirm upgrades for one-press Ascend. Fuse gems uses its button the same way. These actions stay off while a craft is running, and on an item a queued upgrade still points at. The item and compare tooltips and the Enchant action detail show the name and actual scaled effect of each inscription. Socket lines show each gem’s effect at its own rarity. Reroll and Ascend use only vanilla materials. Number the rarity tiers Common 0 through Ascendant 5 for the costs below. Torches and other expendable items cannot gain rarity or be enchanted. Recycle an already-enchanted item to recover its socketed gems.

| Action | Result and cost |
| --- | --- |
| Socket | Put a chosen gem in an empty socket or take it out with its rarity preserved. No material fee. Taking out needs a free bag cell. |
| Cut socket | Inside Socket, add one empty socket above the item's rarity allowance, once per item. Costs 8 Crystal at Common, plus 4 per tier, up to 28 at Ascendant. Ascend keeps the extra socket. |
| Fuse gems | Three matching gems become one of the next rarity, with 100% success and no material fee. Uncommon fuses to Rare, Rare to Legendary, and Legendary to Mythic once the world unlocks Mythic gear by defeating the earlier bosses and Fader. |
| Fuse all | Preview every set of three matching gems, then confirm to fuse from the lowest rarity up, including gems made by earlier sets. Uses the same world limits as Fuse gems. Locked slots and socketed gems are left alone. Needs room for each result and is unavailable with No cost on. |
| Reroll | Replace one known bonus with a different eligible bonus, excluding bonuses already on the item. The Enchant tab shows each candidate's odds before confirmation. Costs 3 + 2 x (tier + 1) Crystal (7 on Uncommon up to 15 on Ascendant), plus 2 Silver on Rare gear or 2 Black metal on Legendary and better. Picking a Group (Offense, Defense or Utility) also costs 1 + tier trophies, never boss trophies. Other bonuses and gems stay unchanged. |
| Ascend | Raise rarity one step with 100% success, within the world's crafting cap. Costs 6 x destination tier Crystal: 6 to Uncommon, 12 and 8 Silver to Rare, 18 and 9 Black metal to Legendary, 24 and 12 Black metal to Mythic. New bonus slots roll automatically; existing bonuses and gems remain. Ascend stops at Mythic. |

Reroll and Ascend use the existing station gates: Workbench or Forge for Uncommon/Rare, Workbench level 3 or Forge for Legendary, and Forge for Mythic or Ascendant rerolls. At the world cap, Ascend is disabled and names the next missing boss pair, or Fader.

### Inscription pools in 1.1

- Each definition has a first eligible tier. An item can roll its tier and every lower band that fits its kind. The highest available band gets 60%, and the lower bands split 40% with twice the weight for every tier step up. A single available band gets 100%.
- Within each band, Offense starts at 40%, Defense at 35%, and Utility at 25%. Only available groups share the band, and entries in each group have equal odds. Reroll excludes bonuses the item already has from the candidate list. Other slots keep their bonuses. A steered Reroll also removes entries outside the selected group. An empty result costs nothing.
- Ascend unlocks the next band. When that band can fill an open slot, the first eligible draw uses it exclusively. If that band is empty, the draw uses the regular odds. On a full item, the new band becomes available for Reroll.
- Fresh Ascendant gear reserves its last slot when it has an eligible Ascendant-only inscription. Filled legacy standard slots stay standard. A signature rerolls to a different eligible signature. When the gear's list has no other one, its slot rerolls from the standard list, and a later reroll of that slot can bring the signature back; the signature stays until you pay. Standard slots roll through Mythic bands at Ascendant strength.
- Item tooltips and Enchant tint inscription names by rarity. Existing inscriptions keep their stored values. The Compendium lists each inscription by category and unlock tier.
- Cinderbank (Legendary Tool) reduces fire and heat damage while the tool is held near lava or an active fire. Raising ground stills lava footstep and landing splashes within 4 m for 3 s.
- Nectarwright (Mythic Cultivator) heals nearby tamed boars, wolves, lox, chickens and asksvin and speeds breeding while the cultivator is held near animals within 14 m of crops you planted.
- Meadbloom (Rare Cultivator) restores health and stamina and clears Wet when you harvest honey or planted berries and flowers while the cultivator is in your inventory.
- Scythes, shovels, lanterns and the butcher knife take enchantments from the Tool list. The butcher knife still counts as a weapon for attack bonuses. Axes, dual axes and pickaxes can also roll Workman's Ward, Bedrock Poise, Earthshelter and Roadwright; axes and battleaxes Timberguard; sledges Bane of Rot; armor and the serving tray Kettlecharm, which stops at 50% from all pieces together. Each list now offers only what its gear can use. An enchantment already on an item stays and keeps working.
- Clubs, maces and sledges. Marrowjar (Uncommon): stagger a foe to get back 10 to 17.4 stamina, 4 s cooldown. Rattlebone (Rare): a hit makes a foe deal 14.2% to 21.8% less damage for 4 s, once every 8 s for each foe, half as much on bosses. Skullknell (Legendary): 19.7% to 26.2% more blunt damage to a staggered foe, inside the weapon damage cap. Stillbell (Ascendant): a foe you stagger stays staggered about 2.5 s longer, 25 s cooldown, not bosses. Ringing Blow (Rare, clubs and maces): the last hit of a combo passes 42.5% to 65.4% of its stagger to other foes within 3 m, also when it kills. Groundswell (Mythic, sledges): a slam slows every foe it hits by 35% to 40% for 3 s, not bosses.
- Pickaxes. Quarryman (Uncommon): 23% to 40% more pickaxe damage to plain rock and stone, and those swings cost 11.5% to 20% less stamina. Motherlode (Legendary): breaking the last piece of an ore deposit of several pieces drops 1 more of its ore, 2 at Mythic and 3 at Ascendant.
- Axes. Seedfall (Rare): a tree you fell drops at least one seed of its kind, 20 s cooldown. Fine Grain (Legendary): the last blow on a log has a 22.5% to 30% chance to give one more of its best wood. Wide Kerf (Mythic, axes and dual axes, not battleaxes): a swing loses no damage for hitting several trees, logs or stumps at once.
- The enchantments below give a plain roll, from the first rarity that can hold them to Ascendant; the best roll reaches the top number the item shows. "Rings" means rings, charms, belts and trinkets.
- Crafting and enchanting. Thrifty Bench (Uncommon, rings and armor): a craft or upgrade at a station has a 12.5% to 21.8% chance to keep one of its most numerous material for each item made. It never keeps gear, and never the only one of a material. Smith's Luck (Legendary, rings): gear you craft is 37.5% to 50% more likely to come out with a rarity. Tinker's Touch (Uncommon, rings and armor): gear repairs that cost materials cost 23% to 40% less of each, at least 1 saved where a repair asks for 2 or more. Gemcutter's Loupe (Rare, rings): cutting a socket and rerolling a bonus cost 19.5% to 30% less Crystal, at least 1 saved.
- Kitchen. Spit Minder (Rare, rings and armor): food you put on a cooking rack or in an oven takes 65% to 100% longer to burn. Yeastwise (Legendary, rings and armor): a fermenter you fill finishes 22.5% to 30% sooner. Second Helping (Rare, serving tray): a feast you set down with the tray holds 2 more servings, 3 at Legendary and 4 from Mythic. As in the plain game, a feast that was eaten from cannot be picked up again.
- Smelters. Banked Coals (Uncommon, rings and armor): a piece of fuel you put in a smelter, a blast furnace or an Eitr refinery has a 12.5% to 21.8% chance not to be burnt. Bellows Breath (Rare, rings and armor): smelters, blast furnaces, kilns, windmills and spinning wheels work 19.5% to 30% faster on what you load. It adds to a cape gem that does the same.
- Bees and animals. Comb Scraper (Uncommon, rings and armor): taking honey from a beehive has a 17.5% to 30% chance to give one more, inside the 30% cap on extra drops. Deep Comb (Legendary, hammers): beehives you place or first stamp on repair hold 2 more honey, 3 at Mythic and 4 at Ascendant. Full Trough (Uncommon, rings and armor): tamed animals that eat within 20 m of you stay fed 25% to 43.5% longer. Saddlefast (Uncommon, capes and armor): your mount spends 17.5% to 30.5% less stamina while you ride it. Last Gallop (Rare, rings): when the mount you ride runs out of stamina it is set to 33.9% to 52.2% of its stamina at once, 60 s cooldown for each mount.
- Sailing. Light Tiller (Rare, capes and armor): while you are at the helm, the ship turns 22.6% to 34.8% faster. Close Hauled (Legendary, capes): while you are at the helm, the ship sails 13 to 17.4 degrees closer to the wind.
- Weapons and tools. Iron Gyre (Rare, atgeirs): the spin attack gives back 3.4 to 5.2 stamina for each foe it hits, up to five foes. Gravebond (Rare, blood magic that raises helpers: the Dead Raiser, the Trollstav and the spirit caller): skeletons, trolls and other helpers you raise with it last as if they had 17% to 26.2% more health. Broadwick (Uncommon, lanterns): the lantern's light reaches 30% to 52.2% farther, in your hand and put away on your belt. Long Swath (Rare, scythes): each sweep cuts 17% to 26.1% wider.
- Travel and groups. Safe Passage (Rare, capes): stepping out of a portal, you absorb up to 25.4 to 39.1 damage for 5 s, 30 s cooldown. Work Song (Rare, rings): other players within 12 m spend 9% to 13.9% less stamina on tool work, which is building, tilling, planting, fishing, and swings of axes, pickaxes and scythes. Campfire Tales (Legendary, capes and armor): other players who become Rested within 10 m of you get 2 more minutes of it, 3 at Mythic and 4 at Ascendant. For both, the best wearer nearby counts, not the sum, and your own never counts for you.
- Racks, ovens, fermenters, smelters, hives, animals, mounts and ships are run by one player's game at a time. That game works out these effects from the number your own game publishes, so it needs MeadWorks too. Where it has none, the piece behaves as in the plain game.

**Additional inscriptions by primary gear type**

- **Armor**. Uncommon — Brawler's Mail. Rare — Mirestitch, Warpath Mail. Legendary — Spellstitch, Spiked Mail, Stalker's Weave, Tarward Lining. Mythic — Basalt Lining, Battle Trance, Grimsteel, Hardened Plate. Ascendant — Einherjar Plate, Fimbulplate, Longmarch, Valkyrie's Draught.
- **Backpack**. Uncommon — Trapper's Sling. Rare — Raider's Rig. Legendary — Crypt Satchel, Quickdraw Sling, Salted Pack. Mythic — Drover's Pack, Field Apothecary, Portage Rig, Trophy Pack. Ascendant — Emberpack, Loadmaster, Warpack.
- **Bow**. Uncommon — Brushcover. Rare — Quiverguard, Wind Gauge, Windlass Lock, Wingclipper. Legendary — Drawstride, Fletcher's Screen, Hunter's Tally. Mythic — Gale Draw, Parting Shot, Siege Bolt, True Quiver. Ascendant — Heartseeker, Longshot, Trailmark, Watchtower Ward.
- **Cape**. Uncommon — Hunter's Hem, Saddlefast. Rare — Light Tiller, Safe Passage, Slipcloak, Sprayweave. Legendary — Campfire Tales, Close Hauled, Cragwing, Winterpelt. Mythic — Cinderdrape, Fogcloak, Ridgecloak, Shadehem, Wispweave. Ascendant — Galecloak, Ravenstrike.
- **Cultivator**. Uncommon — Fieldward, Furrow Guard. Rare — Meadbloom, Root Ward. Legendary — Emberbed, Orchardist, Pasture Ward, Sporekeeper. Mythic — Wintertiller. Ascendant — Leyline Furrow, Verdant Surge.
- **Fishing rod**. Uncommon — Saltguard, Shorewatch. Rare — Icebreaker Line, Sea Legs. Legendary — Cinderfloat, Hullward. Mythic — Galley Hook, Helmsman's Line, Lifeline. Ascendant — Njord's Calm, Shoalreader, Tidecaller's Cast.
- **Hammer**. Uncommon — Parapet Ward, Scaffold Guard, Timberwright. Rare — Pierfast, Siegebrace. Legendary — Deep Comb, Flamejoint, Ironjoint, Warmstone. Mythic — Bridgewright, Sanctuary Hearth, Wardmason, Yardreach. Ascendant — Hallwright, Masterplan, Rampart Seal.
- **Ring**. Uncommon — Banked Coals, Comb Scraper, Full Trough, Kettlecharm, Thrifty Bench, Tinker's Touch. Rare — Bellows Breath, Gemcutter's Loupe, Last Gallop, Raven's Hoard, Slayer's Mark, Spit Minder, Work Song. Legendary — Shepherd's Knot, Smith's Luck, Soul Ward, Wyrmtooth Band, Yeastwise. Mythic — Bloodoath Ring, Skald's Horn, Wispheart. Ascendant — Returner, Tyr's Seal, Wayfarer's Compass.
- **Wisplight**, besides the Ring list. Uncommon — Brightspark, Farglow. Rare — Lingerlight, Restless Wisp. Legendary — Kinlight, Soulspark. Mythic — Twinlight.
- **Shield**. Uncommon — Studded Rim. Rare — Glancing Rim, Shieldstride, Tower Anchor. Legendary — Catchbreath, Cryptwall, Iron Toll, Oaken Brace. Mythic — Cinderwall, Iron Retort, Shieldshock, Stormbrace, Towering Resolve. Ascendant — Beacon Rim, Norn's Stay, Shieldmate, Sunderwall.
- **Tool**. Uncommon — Broadwick, Causeway Foot, Fenward, Timberguard. Rare — Bermguard, Long Swath, Second Helping, Workman's Ward. Legendary — Bedrock Poise, Roadwright, Terrace Sight. Mythic — Earthshelter, Fargrade, Stonewaller, Trailblazer. Ascendant — Cairn's Brace, Waystone Stamp.
- **Weapon**. Uncommon — Bane of Rot, Hearthcutter, Marrowjar, Quarryman, Torchhand. Rare — Galdr Tap, Gravebond, Iron Gyre, Rattlebone, Rimebiter, Ringing Blow, Seamcleaver, Seedfall, Shaftguard, Skirmish Cadence, Twin Fang. Legendary — Anvil Swing, Ashward Grip, Battleflow, Carapace Breaker, Fencer's Step, Fine Grain, Motherlode, Skullknell. Mythic — Breathspell, Cleavestride, Fellswing, Groundswell, Spearcall, Sunderguard, Wardweaver, Wide Kerf. Ascendant — Iron Answer, Oathstride, Seamfinder, Seidr Storm, Stillbell, Unbowed.

- **Returner (Ascendant trinket).** After a lethal hit, respawn on safe ground near your grave, or outside a dungeon entrance after an interior death. If a safe landing cannot be found, normal respawn applies. Your items stay in the grave. Damage immunity lasts 10 seconds and ends when you attack. Cooldown is 20 minutes.

### Inscriptions
Inscription effects grow with the item's rarity, from x1 on Common to x2 on Ascendant, and new bonuses have a fixed value factor of 1. Existing per-slot values from older saves are preserved. An item has 0 slots when Common, 1 when Uncommon, 2 when Rare or Legendary and 3 when Mythic or Ascendant. Bonuses are rolled automatically, never hand-picked. Active inscriptions are spread over eleven classes of gear: each class rolls the bonuses made for it and the ones listed for it from other classes. Gear keeps a bonus it already holds even when its class no longer rolls it; a Reroll draws from the class's current pool. An inscription whose definition was removed stays in the item's saved data, with no effect or tooltip entry.

Each bonus has its own cap on what everything worn and held adds up to. One bonus alone is never cut. Chances stop at 50% and most reductions at 60%; attack stamina, block stamina and run stamina drain stop at 40% and dodge stamina at 50%. Stacked totals stop at, for example, +100 max health, +100 max stamina, +30 armor, +25% move speed, +40% ranged damage, +2 health a second and +30% skill gain.

**Cape**: Windwalker (+8% move speed, run stamina -10%), Emberhem (+15% fire resistance, burn time -40%), Hush (sneak noise -30%, detection range -15%), Stormward (wet and cold build-up -50%), Frostmantle (+20% frost resistance, frost damage taken -20%), Poisonweave (+20% poison resistance, poison ticks -25%), Lightningthread (+20% lightning resistance, no stagger from lightning), Stoneweave (+4 armor), Featherfall (fall damage -50%, jump +10%), Dashcloak (dodge stamina -20%), Duskshroud (at night detection -20%, sneak noise -15%), Wolfmantle (+12% damage below 40% health), Hearthbound (Rested lasts 4 minutes longer), Tidecloak (swim stamina -35%), Larder Cloak (food buffs last 10% longer), Bulwark Mantle (block stamina -12%), Ravenwing (glide up to 2 s for 10 stamina).

**Backpack** (the three packs and anything named pack or bag): Deep Pockets (+40 carry weight), Featherstitch (contents weigh 15% less), Packhorse (slowdown starts at 120% of carry weight), Cushioned Straps (equip and unequip 30% faster), Ironbound Frame (frost damage -15%), Quiver Sling (+3 armor), Counterweight (20% chance of an extra item when foraging), Camp Roll (ore and other items that cannot be teleported weigh 25% less), Storm Tarp (run stamina -8%), Oarsman's Harness (swim speed +15%), Healer's Pouch (mead and potion heals +15%), Surveyor's Pack (map reveal radius +50%), Steadfast Spine (stagger time -25%), Hornsman's Sling (sail speed +6% in any wind), Beastmaster's Satchel (tamed creatures within 20 m deal +12% damage), Trail Rations (eating restores 8 health at once, once per 10 s), Cart Harness (cart slowdown -50%).

**Ring** (the eight trinkets and anything classed as a ring or band): Bloodbond (heal 2% on a kill), Quickhand (attack stamina -8%), Fortune (raises the elite gear drop chance to at least 10% for the highest-damage contributor), Stoneheart (+20 max health), Windlung (+25 max stamina), Sharpshooter's Knot (ranged damage +8%), Ironknuckle (unarmed damage +30%), Mender's Band (health regeneration +0.4 a second), Steady Breath (stamina regeneration +12%), Staggerer (stagger power +15%), Counterflow (+20% damage for 3 s after a parry), Panic Band (+10% move speed for 4 s after a hit of 20 or more), Nightsight (night vision +25%), Wardstone (absorbs up to 25 damage from the first damaging hit every 30 s, after blocking and resistances), Studious Band (skill gain +10%), Vanguard's Band (party members within 15 m deal +4% damage), Magpie's Eye (10% chance to raise the rarity tier of gear from your kills or the world chest you open first. Normal creature and chest gear use the world cap through Rare. Elite drops can reach Mythic. A poison or burn kill counts when credited to one player).

**Hammer**: Steady Hand (nonrefundable build costs -10%, at least one saved on eligible costs above one unit), Long Reach (build range +4 m), Quick Raise (placement animation 30% shorter), Keystone (support +15%), Fine Rotation (rotation step 5 degrees), Strain Sight (stress colors out to 20 m), Weathered Oak (weather damage -25%), Patch Work (repair also heals pieces within 2 m), Swift Dismantle (removal time -40%), Slow Burn (fireplace fuel burn -15%), Cozy Hand (furniture comfort +25%), Line Layer (a piece every 0.3 s, up to 10 per hold), Mirror Plan (also places the mirrored twin, costs both), Ghost Grid (1 m grid overlay), Lantern Ghost (lights 6 m around the ghost at night), Height Dial (nudge the ghost up or down), Quiet Hammer (build noise -40%).

Keystone and Slow Burn save the hammer's bonus when you place the appropriate piece or successfully repair it while it lacks the bonus. Existing pieces use ordinary support or fuel consumption until stamped. Each piece keeps its first saved value through later repairs.

**Cultivator**: Green Thumb (crops grow 10% faster), Seedmaster (15% chance to keep one seed after successful planting), Bountiful Rows (15% chance a harvest gives +1 while the cultivator is in your inventory), Rain Drinker (+25% growth in rain), Hardy Seedbed (hail and frost never wilt crops), Tight Rows (spacing 0.5 m), Quick Sow (planting time -40%), Even Stand (a sweep ripens together), Wild Tender (wild pickables within 20 m respawn 30% faster), Gnawproof (creature damage to crops -50%), Ripe Marker (ripe crops glow gold out to 20 m), Seed Sense (hint on whether a seed grows here), Reaper's Sweep (harvests all ripe crops in 3 by 3 while the cultivator is in your inventory), Moongrower (+25% growth between dusk and dawn), Pollinator's Plot (beehives within 12 m produce 20% faster), Light Hoe (cultivating stamina -30%). Existing Lasting Tilth rolls stay on the tool as inactive bonuses and can be rerolled. Steady Hand and Seedmaster require Equipment on the world host.

**Fishing rod**: Patient Line (bite wait -25%), Lucky Lure (+15% rare catch, escape chance -10%), Strong Line (line break chance -40%), Quick Reel (reel speed +25%), Deep Cast (cast distance +50%), Bait Saver (20% chance bait is not used up), Heavy Catch (fish weigh 15% more), Easy Arms (fishing stamina -35%), Night Angler (bite rate +20% at night), Stormcaster Line (rare catch +30% in storms), Silent Cast (splash noise -40%), Quick Hook (hookset window +0.4 s), Bright Float (float visible at twice the distance), Steady Deck (no penalty while sailing), Glow Lure (bite radius +50%), Serpent-Wary (sea creatures notice you 25% less), Hearth Angler (no cold build-up within 6 m of a fire).

**Armor** (helmets, chest and leg pieces): Thick Padding (+15 max health), plus Emberhem, Frostmantle, Poisonweave, Lightningthread, Stoneweave, Featherfall, Steadfast Spine, Hush, Hearthbound, Windlung, Steady Breath, Nightsight, Magpie's Eye, Quickhand, Ironknuckle and Staggerer.

**Shield**: Braced Grip (block stamina -12%), Rooted Stance (stagger time -15%), Reinforced Rim (+3 armor), plus Quickhand, Windlung, Steady Breath, Staggerer and Counterflow.

**Tool** (the hoe and other mods' tools): Hush, Hearthbound, Windlung, Steady Breath and Nightsight.

**Bow** (bows and crossbows): Sharpshooter's Knot (ranged damage +8%) and every Weapon bonus except Riposte Fury and Fistwright.

Saved Skywatcher inscriptions still give an earlier storm warning. Saved Bowman's Patience inscriptions appear as Sharpshooter's Knot. If both rolls are on one item, only the stronger roll applies.

**Weapon** (melee weapons, staffs, fists and torches): Muffling Edge (20% chance to hush on hit), Silence (20% chance to silence on hit), Blind (20% chance to blind on hit), Keen Grip (attack stamina -6%), Bloodthirst (heal 1.5% on a kill), Rimbreaker (stagger power +18%), Reckless Edge (+10% damage below 40% health), Riposte Fury (+18% damage for 3 s after a parry), Second Wind (stamina regeneration +10%), Vigil (health regeneration +0.3 a second), Fistwright (unarmed damage +20%), Tempered Frame (+15 max health), Lungfire (+20 max stamina), Warband Standard (party members within 15 m deal +3% damage).

### Creature items
Abyssal Aegis drops from the Abyssal Tendriler and has 69 base block power with +6 per quality level. Existing Raw Tendril and Seared Tendril have the stats of raw and cooked serpent meat. The Tendriler now drops serpent meat. Both cooking stations turn raw into seared in the time serpent meat takes. Seven drop-only trophies come from the new creatures: Ossuary (shared by seven fighters), Ossuary Bolter, Crypt Headsman, Stonecaster, Coffer Lurker, Rimehide Jotun and Abyssal Tendriler. Rimehide uses the troll trophy in icy blue; Tendriler uses the serpent trophy in violet. None has a recipe. Creatures owns the drops.

Items from this mod that sit on your character stay whole in MeadWorks' part of the character file, and stay hidden without MeadWorks until it is installed again. The six eitr foods have drawn icons; the other new items have icons of their own, tinted to match their model.

## Compatibility

Needs Core at exactly the same suite version. MeadWorks clients can join servers without MeadWorks and use other mods. A MeadWorks server refuses only a missing, wrong-version or mismatched MeadWorks install. Solo players, hosts and admins retain control of every setting; settings at Everyone stay each player's own.

With ValheimPlus, its "no heavy snow damage" setting and MeadWorks' weather protection both apply.

## Install

Install with a mod manager, or put `meadworks.equipment.dll` in `BepInEx/plugins`. Install Core as well. Install on the server and every player.

## Removing Equipment

Structures that rely on Keystone support can collapse when the game recalculates structural support after Equipment is removed.

## License

MIT. Copyright (c) 2026 expDARE.
