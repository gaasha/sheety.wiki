[discord]: https://discord.gg/8WG7bR58QE
[sheety]: https://docs.google.com/spreadsheets/d/1f3tpnrtyE1gXRR_ooMdkIKAf-ZCXF3Dd_GNnpafZ24k
	
<p align="center">
  
  <p align="center">
    <img src="https://i.imgur.com/Dlaubpx.png" alt="Logo" width="450" height="187.5">
  <br>
      <sub align="center">By gaasha</sub>
  </p>

## Sheety link
- [Latest version][sheety]
- <b>File</b> → <b>Make a Copy</b>
- Do not request edit permissions!

![copy](https://imgur.com/eh4A61J.png)

## Join our Discord
[![Discord](https://user-images.githubusercontent.com/5113962/116616080-e2a0ee80-a944-11eb-8c1f-b838233b29d5.png)][discord]

## Change log
List of notable changes for each version of Sheety: [CHANGELOG](https://github.com/gaasha/sheety/blob/main/CHANGELOG.md).
<br>

## Outdated wiki
Please note that this hasn't been update for at least 10 versions. Make sure to read the wiki still, though the column numbers mentioned below might not match.

## Making your first rotation
There are many ways to make a rotation. You can combine abilities and check if the adrenaline works out or try something specific and fix it until it works.<br>
If you are new to making rotations, enable the `Next Ability Highlight` setting to see when to cancel channeled abilities.<br>
To make your first rotation you may try to map already existing rotations from PvME.<br><br>
<img src="https://imgur.com/LkraBzl.png"><br>
Up to 5 abilities can be used every tick, and they have to be separated with ` + `:
- `vuln + assault + escape` 

## The Builder
Each column has a different use and a checkmark  <img src="https://imgur.com/xi0u2IE.png" height="20" width="20">  that works as a toggle for its feature.<br>
You may disable these checkboxes to improve the performance and loading times of the sheet.<br>

### Performance tips
For better performance disable all chekboxes shown in the following images.<br>
You can work on your rotation with only the adrenaline enabled and then once you are done you may re-enable damage, colours and images.<br>
Google Sheets performance depends on a lot of factors, for example:
- Your PC specs
- How much traffic the sheet is receiving
- The complexity of your rotation
![image](https://imgur.com/bZhXJCv.png) 
![image](https://imgur.com/GjtUp38.png) 

### First Column: Ticks
This column will display time. It can be Ticks (if the checkbox is enabled) or Seconds (if it is disabled).

### Second Column: References
References can be changed in the `Reference Editor` tab of the sheet.<br>
They can show useful information such as a mechanic starting (for example: Vorago's Reflect) or notes needed for that tick.<br>
The Editor also changes the first tick of that reference, damage reductions and allows you to add notes to every tick. 

When ticks are red it means that damage is nulled on that tick. This can be due to a specific mechanic or a phase transition.
![image](https://user-images.githubusercontent.com/66143569/176777833-5993e2fb-0816-4a96-887a-2a3b8747d009.png) 
<br>

### Third and Fourth Columns: Rotation and Images
This is where you input your rotation. Colour references will appear to the left, showing when certain abilities are active.These abilities are:<br>
![image](https://user-images.githubusercontent.com/66143569/176779287-71c810a9-ba62-4b0c-94bd-9f0ed18e31fc.png)<br>
In this image `Zerk` is highlighted and an orange highlight appeared on the left side, showing the duration of Zerk.<br>
This also happens the `Renewal` and `GBarge` timers.<br>
Images will appear next to the rotation (right side) to show each ability. There are 5 columns of images for abilities, and a 6th column that displays stacks (Wen arrows, Exsanguinate and Incite Fear stacks).<br><br>
![image](https://user-images.githubusercontent.com/66143569/176779804-91e48f55-9874-4eb4-aacb-5a2eb81bb699.png)<br>

### Fifth and Sixth Columns: Adrenaline and Damage calculations
Adrenaline is based on a priority system, where the adrenaline is calculated for every new input on that tick to prevent adrenaline overflow.<br>
Damage calculations come from [Ability Damage Maths](https://docs.google.com/spreadsheets/d/1dqGWf8SAQZs-Iagg8Qn27r0OoqzWSytLgWxYTv9vud4) in the form of pre-stored calculations to save resources in both sheets.

### Seventh Columns: Swaps
This column will allow you to equip/unequip gear, weapons, ammo and spells for a certain period of time and then removing them when needed.<br>
Select the item you want to swap and it will remain active until you unequip it or equip something else in that same slot.
- If you have a spell auto-casted and use ammo they will not cancel each other
- If you have a head piece equipped and then use a weapon swap they will not cancel each other, and so on
![image](https://imgur.com/WTYesfT.png)<br>

### Eighth Column: Errors
Errors will be shown for diverse reasons such as: needing to use Limitless, wrong ability name, insufficient adrenaline, casting abilities under their required adrenaline, GCD errors, cooldowns and so on.

### Ninth Column: Cooldown Tracker
Displays when an ability comes off cooldown so it can be used again.<br><br>
![image](https://user-images.githubusercontent.com/66143569/176781441-9a944bbc-7e13-477a-8642-4d27b8cbfe24.png)