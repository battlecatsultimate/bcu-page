# TEST MESSAGE
THIS IS A BIG OL TEST MESSAGE
## TEST
### TEEEST
*EEE*
**EEE**
***EEE***

[test image embed](https://cdn.discordapp.com/emojis/850103367265943612.webp?size=48&name=funnycat&lossless=true)


# BCU-5-8-13
27.12.2026
## Bug fixes
 - Interference ability can now properly be removed
 
 
# BCU-0-5-8-12
27.12.2026
## Additions
 - BC 16.0 and 16.1 data
lang data not included yet.
This includes the new ability "interference", and custom entity support.
No custom support for the new cat combo talent.
 - Customizable Keybinds
You can now customize keybinds from the config menu.

## Changes
 - 010.ogg should now play correctly during a battle. (technically, not a bug)
 - Camera movement ability no longer requires a parent
## Bug Fixes
 - proc absorber now works.
 - Haste/Lethargy resists should now work with more advanced parameters
 - Fixed some effects being drawn twice

# BCU-0-5-8-11
19.12.2026
## Additions
 - Shift Animation Button by Ramen Cat
In the advanced section in the animation editor, you can now shift the selected parts by X amount of frames
 - Added Export buttons to view BG, Castle and Music pages.
You can now more conveniently export these specific assets if you need them
 - Summon now has a max summon variable
Entities with summon will now be blocked from summoning if it has X amount of summons already on the field.
 - Custom hit sound effect
You can now more easily set which sound plays when a unit hits an enemy.
 - Dire 2, 3 and 4
Dire 2 hits both enemies and allies
Dire 3 hits only the attacker
Dire 4, plays sounds
 - Added Multi-Attack support for custom enemies
To have multi-attacks work, first add a new attack animation on the animation editor.
Afterwards, go to the stat edit screen of your entity, there should be a new dropdown menu to select which animation your editing attacks for.
Which attack can be selected can either be determined by random chance through weight, or by having attacks happen in sequence.
 - Added option for venom type 0 (burn) to scale with magnification
 - Added additional visual effects
Added "Can't deploy anymore! text and gave units that can't be deployed due to unit limit the red overlay
 - Added Text display ability
 - Added Camera Control ability

## Changes
 - Summoned units now inherit their summoners talents
 - Venom should now inherit zkill properties 
 - BCU now no longer force closes when you dont have an internet connection on startup
 - Custom Sounds can now be given names
 - Lethargy now has a toggle to apply the TBA change immediately instead of on the next attack

## Bug fixes
 - A unit with both Conjure and Talents will have its talents set to 0 in lineup edit screen.
 - Zombie Kill effect should now play correctly in (hopefully) all cases
 - Lethargy animation is now displayed correctly in effects viewer (thanks _goldenstone)
 - Short sound files should now play correctly

# BCU PC 0-5-8-10
09.12.2026
## Changes
 - 15.5, 15.6, 15.7 BC data
 - Decrease Cooldown ability
 - Rarity draft Colosseum
 - Fever Dojo
To access fever settings for custom stages, click on the top right on stage edit to shuffle between stage data, colo data and fever data.
 - QoL improvements to information lists
View Music now displays music names.
View Background and Castle now displays an optional preview image of the background.
 - Custom Background feature
You can now display a custom BCU background in the menu (Nimbus Exclusive).
 - Outline/Highlight Text feature
New config Option to outline or highlight most texts (Nimbus Exclusive).
 - Added Borderless window mode
You can now enable borderless window mode through the new view field in the top bar.
## Bug fixes
 - Fixed animations being deleted if animation failed to delete during renaming process
 - Smart drain immunity not working correctly
 - Starting TBA does not work in alot of cases
 - Base Destroyer talent does not work
 - Bounty talent does not work

# BCU PC 0-5-8-9
27.10.2026
**Bug Fix**
 - Fixed 406 error when downloading files from github

## This update likely has to be downloaded manually.

# BCU PC 0-5-8-8
07.06.2026
## Changes
- **Community Contribution by Babuin Rega**: Updated russian proc lang
## Bug fix
- Fixed crash with packs that have invalid units in unit restriction groups
- Fixed 10xx backgrounds sometimes resetting itself

# BCU PC 0-5-8-7
06.06.2026
## Changes
- Cats now use correct demon soul animation
## Bug fix
- Fixed sniper ban not being checked properly
- Fixed burrow animations not playing properly after entering either boss knockback or warp state
- Fixed talent traits not applying as expected

# BCU PC 0-5-8-6
04.06.2026
### Changes
- Added editable total cat spawn colosseum rule
- While on the stage editing page, switching to editing colosseum rules will widen colosseum window. Enemy list will shift downward to compensate.
## Bug fix
- Fixed crash when deleting stages that are part of another stage's continuation
## Notice
Upon updating and opening this patch, you should notice an announcement stating that BCU will soon start to use Java 21 instead of Java 8. This is to keep up with current times where Java 8 will soon no longer get community support. As a result, when **0-5-9-0** is out and is installed, you should uninstall Java 8 and reinstall Java 21.
- If you are on Mac/Linux, it should be safe to switch to Java 21 now.
- If you are on Windows and using JOGL, there is a bug that occurs if you are not on Java 8. Because of this, you should wait until 0-5-9-0 comes around before uninstalling Java 8 for 21.

# BCU PC 0-5-8-5
03.06.2026
## Bug fix
- Fixed proc formatting error

# BCU PC 0-5-8-4
03.06.2026
**Core version increased to `0.7.19.1`. Back up accordingly.**
## Changes
- Custom souls now have custom layering options, with `Original`, `Set`, and `Relative` settings
  - Summon ability also gets custom layering setting (it should be automatically applied to entity data with -1 set to both layers)
- Added `sacrifice` special attack that triggers on self-destruct
- Added soul animation viewer when viewing souls in packs
- Updating ranking dojo data to include check for Resistant ability
- Snowballs are now rendered larger
- Adjusted the way BCU handles most file streams
  - This should ideally allow deleting animations. If yes, cool. If not, oh well
## Bug fix
- Fixed self destruct & no-soul entities counting as soul targetable

# BCU PC 0-5-8-3
02.06.2026
## Bug fix
- Further fixed consistency of resurrection attacks (no longer activates on self-destruct, but should work on kill)

# BCU PC 0-5-8-2
02.06.2026
## Bug fix
- Fixed consistency of resurrection attacks (surely)

# BCU PC 0-5-8-1
02.06.2026
## Changes
- Added toggle for drag compensation when clicking units with mouse to spawn
## Bug fix
- Fixed <2f resurrection attacks not activating at all

# BCU 0-5-8-0
02.06.2026
**Core version increased to `0.7.19.0`. Back up accordingly.**
## Changes
- BC stages with preset lineups can now be used (Certain stages in Catclaw Championships)
  - Added a `preset` button when viewing stages to look at some lineup stats (Currently only states units in the lineup; Other information to be added in a future release)
  - Custom stages will be able to create lineup presets in a future release
- Dodge ability, including Behemoth Slayer dodge, now has an optional cooldown property after dodge time expires
- Using mouse to spawn cats should now be more reliable (Added a 5-pixel drag window)
- Self destruct resurrection now activates if the entity dies (A side effect of this due to ordering of battle updates per frame is that there is now a 2f window between death and summon... will aim to adjust this at some point)
- Replays are now sorted by name
- **Community Contribution by Ramen Cat**: Added new Regeneration icon, new Seal icon
## Bug fix
- Fixed rare crash when viewing stats of entities with multiple summon abilities
- Fixed child packs not being able to apply custom traits to parent packs
- Fixed spirits and iron wall counting towards rarity-specific cat limits
- Fixed not being able to click spirit when viewing units to check spirit stats