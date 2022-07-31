## Template
- <b>Rotation Name:</b> if you save a rotation it will use the sheet name
- <b>Combat style:</b> changes some damage calculations (for example SGB)
- <b>Template:</b> can be stored by using the Reference Editor. These define text references, starting tick, boss and damage reductions. Some useful templates available are:
  - Default: starting tick -23, damage is nulled until tick 0
  - Blank: starting tick defined by the user, text references can be written on the side
  - Vorago templates (all phase 3, phase 5, Bring Him Down and Hard Mode)
  - Raksha Phase 1 and 4
  - Solak Core
- <b>Cumulative Damage:</b> can be enabled to check damage at certain points during a rotation

## Builder
- <b>Initial Tick:</b> this setting will define the first tick of your current rotation when the "Blank" template is selected
- <b>Initial Adrenaline:</b> defines the starting adrenaline
- <img src="https://runescape.wiki/images/Ring_of_vigour.png?7aa51" width="19.74" height="15"> <b>Ring of Vigour:</b> returns 10% adrenaline after an ultimate. Special attacks return 10% of the original adrenaline cost
  - None: Does not save adrenaline
  - Both / Warped Gem: saves adrenaline after using ultimates and special attacks
  - Specials: only saves adrenaline after using special attacks
  - Ultimates: only saves adrenaline after ultimates
- <b>Next Ability highlight:</b> highlights the next cell you can use after casting an ability

## Damage<br>
- <img src="https://cdn.discordapp.com/emojis/707318843743404102.png?v=1" width="20" height="20"> <b>Reprisal:</b> Reprisal damage (capping at 10,000)
- <img src="https://cdn.discordapp.com/emojis/707318844359966865.png?v=1" width="20" height="20"> <b>Shatter:</b> Shatter damage
- <img src="https://runescape.wiki/images/Aura_slot.png?d0e45" width="20" height="20"> <b>Damage preset:</b> Sheety uses pre-stored damage to avoid losing resources to damage calculations. Some presets exist by default, but you can import your own damage settings (this is further explained in the features section). Default presets:
  - <img src="https://runescape.wiki/images/Aura_slot.png?d0e45" width="20" height="20"> None: no aura
  - <img src="https://runescape.wiki/images/Mahjarrat_aura.png?7a63c" width="20" height="20"> Mahjrarrat aura
  - <img src="https://runescape.wiki/images/Inspiration_aura.png?df265" width="20" height="20"> Inspiration: successful attacks fill an extra 0.5% adrenaline
  - <img src="https://runescape.wiki/images/Berserker_aura.png?e658d" width="20" height="20"> Berserker: applies damage bonus for all zerk auras
  - <img src="https://runescape.wiki/images/Berserker_aura.png?e658d" width="20" height="20"> Berserker + Smoke Cloud: same as the previous preset but with Smoke Cloud enabled
  - <img src="https://runescape.wiki/images/Berserker_aura.png?e658d" width="20" height="20"> Supreme Invigorate: 10% adrenaline will be maintained after using an ultimate (stacks with Vigour and CoE)

## Invention perks
    These perks go from Rank 0 to 4 except for Planted Feet.
- <img src="https://runescape.wiki/images/thumb/Energising.png/25px-Energising.png?c1d4c" width="20" height="20"> <b>Energising:</b> reduces the damage of Slice, Piercing Shot, and Wrack in return for increased adrenaline production
- <img src="https://runescape.wiki/images/thumb/Invigorating.png/25px-Invigorating.png?a7f1c" width="20" height="20"> <b>Invigorating:</b> provides increased adrenaline gain with auto-attacks
- <img src="https://runescape.wiki/images/thumb/Caroming.png/25px-Caroming.png?3cbe9" width="20" height="20"> <b>Caroming:</b> causes the Chain and Ricochet (and their Greater ability variants) to hit 1 additional target per rank
- <img src="https://runescape.wiki/images/Planted_Feet.png?09708" width="20" height="20"> <b>Planted Feet:</b> increases the duration of the Sunshine and Death's Swiftness by 25%

## Archaeology relics
- <img src="https://runescape.wiki/images/thumb/Archaeology-icon.png/21px-Archaeology-icon.png?48b2f" width="20" height="20"> <b>Extra relic:</b> this setting only affects the Monolith Energy for relic planning purposes. Available options:
  - Font of Life, Berserker's Fury, Shadow's Grace, Blessing of Het, Death Ward, Luck of the Dwarves, Persistent Rage
- <img src="https://runescape.wiki/images/thumb/Fury_of_the_Small.png/40px-Fury_of_the_Small.png?c5827" width="20" height="20"> <b>Fury of the Small:</b> all basic abilities give an extra 1%
- <img src="https://runescape.wiki/images/thumb/Heightened_Senses.png/40px-Heightened_Senses.png?426d6" width="20" height="20"> <b>Heightened Senses:</b> your max adrenaline goes from 100% → 110%
- <img src="https://runescape.wiki/images/thumb/Conservation_of_Energy.png/40px-Conservation_of_Energy.png?0854b" width="20" height="20"> <b>Conservation of Energy:</b> regain 10% adrenaline after using an ultimate ability. This stacks with other effects

## Other<br>
- <img src="https://runescape.wiki/images/Igneous_Kal-Zuk.png?4eec1" width="20" height="20"> <b>Igneous Capes:</b> enables the respective effects for Overpower/Omnipower/Deadshot
- <img src="https://runescape.wiki/images/Dark_Shard_of_Leng.png?c05f2" width="20" height="20"> <b>Leng Set bonus:</b> Hurricane and Destroy no longer share cooldown
- <img src="https://runescape.wiki/images/Kerapac%27s_wrist_wraps.png?382df" width="20" height="20"> <b>Kerapac's wrist wraps:</b>
  - Increases damage of next attack by an additional +6% (10 -> 16) and bleed damage by an additional +5% (20 -> 25)
- <img src="https://runescape.wiki/images/Gloves_of_passage.png?120df" width="20" height="20"> <b>Enchantment of agony (GOP):</b>
  - Not active: the effect will not be enabled
  - No enchantment: using `Dragon Breath` before `Combust` will give it 25% more damage and hit in one tick
  - Enchantment of flames: same effect but it's boosted by 40% instead
- <img src="https://runescape.wiki/images/Masterwork_Spear_of_Annihilation.png?48a1a" width="20" height="20"> <b>Masterwork Spear:</b> melee bleed abilities have their durations extended. Does not affect GBarge damage over time
- <img src="https://runescape.wiki/images/Jaws_of_the_Abyss.png?9f17a" width="20" height="20"> <b>Jaws of the Abyss:</b> gives 2% additional adrenaline on each damaging basic melee ability per bleed active on the target
- <img src="https://cdn.discordapp.com/emojis/636409607564296204.png?v1" width="20" height="20"> <b>SGB: NPC size:</b> damage for SGB depends on the NPC size. Damage is stored for 3x3, 4x4, 5x5 and 5x5 blocking SGB
- <img src="https://runescape.wiki/images/Vestments_of_havoc_hood.png?b399a" width="20" height="20"> <b>Vestments of havoc:</b> set effect for the Vestments of havoc armour
  - 2 pieces: using an ultimate ability returns 15% adrenaline over 18s. If the effect is already active you get 20% instantly
  - 3 pieces: the duration of Berserk is extended by six seconds (10t)
  - 4 pieces: the player's maximum adrenaline is increased by 20%. This stacks with other relics and effects
- <img src="https://runescape.wiki/images/Greater_Sunshine.png?ac8be" width="20" height="20"> <b>Greater Sunshine:</b> unlocks the Planted Feet effect without needing the perk (does not stack)
- <img src="https://runescape.wiki/images/Greater_Death%27s_Swiftness.png?87c14" width="20" height="20"> <b>Greater Death's Swiftness:</b> unlocks the Planted Feet effect without needing the perk (does not stack)

## Export/Import<br>
    These options are related to exporting rotations to another spreadsheet.
    This can be used to showcase rotations on the same page.

- <b>Spreadsheet Link:</b> this is used to Import Data (rotations, references) from a previous version of Sheety
  - Once the link is provided you may use the `Import Data` button to begin the process
  - Selecting a sheet name or cell destination is not required
- <b>Sheet name:</b> is the tab destination tab for your Exports
  - All rotations will be exported within your copy of Sheety, in a new tab which you must create and name
  - Create a new tab and then click on `Generate Data`, then select the new sheet
- <b>Copy to cell:</b> the rotation is going to be exported to this cell. It's recommended to start the first export on A1
  - The export cell is automatically updated with the next recommended cell after a successful export