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
- <b>Ring of Vigour:</b> returns 10% adrenaline after an ultimate. Special attacks return 10% of the original adrenaline cost
  - None: Does not save adrenaline
  - Both / Warped Gem: saves adrenaline after using ultimates and special attacks
  - Specials: only saves adrenaline after using special attacks
  - Ultimates: only saves adrenaline after ultimates
- <b>Next Ability highlight:</b> highlights the next cell you can use after casting an ability

## Damage<br>
- <b>Reprisal:</b> Reprisal damage (capping at 10,000)
- <b>Shatter:</b> Shatter damage
- <b>Damage preset:</b> Sheety uses pre-stored damage to avoid losing resources to damage calculations. Some presets exist by default, but you can import your own damage settings (this is further explained in the features section). Default presets:
  - None: no aura
  - Mahjrarrat aura
  - Inspiration: successful attacks fill an extra 0.5% adrenaline
  - Berserker: applies damage bonus for all zerk auras
  - Berserker + Smoke Cloud: same as the previous preset but with Smoke Cloud enabled
  - Supreme Invigorate: 10% adrenaline will be maintained after using an Ultimate (stacks with Ring of Vigour and Conservation of Energy)

## Invention perks
- <b>Energising (Ranks 0-4):</b> diminishes the ability damage of Slice, Piercing Shot, and Wrack (and Wrack and Ruin) in return for increased adrenaline production
- <b>Invigorating (Ranks 0-4):</b> provides increased adrenaline gain with auto-attacks
- <b>Caroming (Ranks 0-4):</b> causes the Chain, Ricochet, Greater Chain, and Greater Ricochet abilities to hit 1 additional target per rank
- <b>Planted Feet:</b> increases the duration of the Sunshine and Death's Swiftness by 25%

## Archaeology relics
- <b>Extra relic:</b> this setting only affects the Monolith Energy for relic planning purposes. Available options:
  - Font of Life, Berserker's Fury, Shadow's Grace, Blessing of Het, Death Ward, Luck of the Dwarves, Persistent Rage
- <b>Fury of the Small:</b> all basic abilities give an extra 1%
- <b>Heightened Senses:</b> your max adrenaline goes from 100% → 110%
- <b>Conservation of Energy:</b> regain 10% adrenaline after using an ultimate ability. This stacks with other effects

## Other<br>
- <b>Igneous Capes:</b> enables the respective effects for Overpower/Omnipower/Deadshot
- <b>Leng Set bonus:</b> Hurricane and Destroy no longer share cooldown
- <b>Kerapac's wrist wraps:</b> using Dragon Breath before Combust will give it 25% more damage and hit in one tick. Works with walked damage
- <b>Masterwork Spear:</b> melee damage over time abilities (bleeds) have their duration extended. Does not affect Greater Barge damage over time
- <b>Jaws of the Abyss:</b> gives the player 2% additional adrenaline for each damaging basic melee ability per bleed damage over time on the target
- <b>SGB: NPC size:</b> damage for SGB depends on the NPC size. Damage is stored for 3x3, 4x4, 5x5 and 5x5 blocking SGB
- <b>Herald of Chaos:</b> set effect for the Vestments of havoc armour
  - 2 pieces: using an ultimate ability (melee or defensive) returns 15% adrenaline over 18 seconds. If the effect is already active you get 20% instantly
  - 3 pieces: the duration of Berserk is extended by six seconds (10t)
  - 4 pieces: the player's maximum adrenaline is increased by 20%. This stacks with other relics and effects
- <b>Greater Sunshine:</b> unlocks the Planted Feet effect without needing the perk (does not stack)
- <b>Greater Death's Swiftness:</b> unlocks the Planted Feet effect without needing the perk (does not stack)

## Export destination / Import location<br>
    These options are related to exporting rotations to another spreadsheet.
    This can be used to showcase rotations on the same page.
- <b>Spreadsheet Link:</b> this is the destination spreadsheet, where the rotation is going to be exported
- <b>Sheet name:</b> select the 'sheet name' (tab) within the selected spreadsheet
- <b>Copy to cell:</b> the rotation is going to be exported to this cell. It's recommended to start the first export on A1
  - The export cell is automatically updated with the next recommended cell after a successful export