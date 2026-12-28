(0001) 
this is the changelog version number. increase it to add notification to main menu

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

# BCU PC 0-5-7-2
28.05.2026
## Changes
- Blasts now linger for 15f on each and every stage
- Z-Order animation parts can now be set to negative values
- Adjusted corpse x position offset
- Adjusted summon proc behavior in enemy/unit tables
## Bug fix
- Fixed corpse animations not playing at expected speed if 60fps mode is on
- Fixed `revive` attacks not triggering with 1f pre-attack time

**This update increases core version to `0.7.18.1` - Please back up folder accordingly**

# BCU PC 0-5-7-1
27.05.2026
## Changes
- Updated how snow background effect is rendered
- Counter Surge is now an available custom talent.
  - Currently, BCU connects custom immunity talents to their resist counterpart. However, Immunity to Blast currently does not have a Resist to Blast talent counterpart, which is why it's unavailable at the moment for customs
- Minor UI quality of life changes

# BCU PC 0-5-7-0
26.05.2026
## Changes
- 15.4 contents
- Available entities when importing stats once again includes those from non-parent packs
  - BCU will now automatically check if units or enemies have summons that are incompatible with destination pack
- Importing stats now includes kb/boss bounce toggle, and all special attacks
- Resurrection attacks now trigger upon self-destruct (Must have 0f or 1f pre-attack time)
- Readjusted boss spawn point formula
## Bug fix
- Fixed backups going over the specified maximum amount
- Fixed certain cases where parenting, or using packs with parents, led to a crash
- Fixed crash when conjuring a unit that had conjure as well
- Fixed crash when managing orbs in lineup page from main menu

# BCU PC 0-5-6-9
24.04.2026
## Changes
- RandomEnemy now has custom icons
  - Currently you can use an icon of an enemy in the list, or import an icon yourself
- Importing stats now excludes non-parents of packs
## Bug fix
- Fixed summon form resetting to 1 for enemies
- Fixed enemy table height not being determined correctly

# BCU PC 0-5-6-8
19.04.2026
## Bug fix
- Fixed not being able to add dojo score bonuses
- Fixed animation bugs (hopefully)

# BCU PC 0-5-6-7
19.04.2026
## Changes
- Talent Orb dojo scoring implemented
  - Custom stages can currently add a limited set of talent scores in the advanced editing page. More will (likely) be added when quirks of this are figured out, if any
- Custom stages can be given a minimum score requirement
- Dojos now play proper dojo completion SFX (or defeat if minimum score requirement isn't met)
- Added pack search bar 
- **Community Contributions by Domimmo314**: Adjusted boss spawn point formula for bases. Additional credits for finding the dojo score calculation
## Bug fix
- Fixed delay not being applied to infinitely spawning enemies
- Fixed edge cases when sorting combos
- Fixed stack overflow when modifying an animation part's parent equal to or above itself
- Fixed custom audio sometimes not playing the first instance that it should
This version increases core to **0.7.17.2** due to talent orb dojo scoring system.

# BCU PC 0-5-6-6
12.04.2026
## Changes
- Basic Dojo scoring now works
  - Added a column `+Score` that represents the amount of bonus score an enemy gives depending on the time they were killed during a dojo
  - Talent orb dojo scoring is currently not included
- You can now find stages with a specific background or castle in their respective viewers
- The way background effects for custom backgrounds are stored have changed, ideally preventing reoccurring index shifting (Worst case, it happens once more this update)
## Bug fix
- Fixed adrenaline and haste effect anims
- Fixed spirit summons being unable to reach non-boss entity bases
This version increases core to **0.7.17.1**. Once again, back up accordingly

# BCU PC 0-5-6-5
11.04.2026
## Changes
- You can now view spirits/summons after clicking on the proc (currently does not work on atk-specific summon)
## Bug fix
- Fixed a crash after saving and reopening

# BCU PC 0-5-6-4
11.04.2026
## Changes
- Talent orb dojos now allow money drop
- Stages now have a separate drop flag that determines whether enemies drop money (should be preset upon update if a stage is a dojo or has max money colosseum modifier)
## Bug fix
- Fixed crash related to speed override mode not being present
- Fixed delay type 2 not being calculated properly
This version increases core to **0.7.17.0**. Back up accordingly

# BCU PC 0-5-6-3
09.04.2026
## Bug fix
- Fixed cat cooldown editing rounding error
- Fixed occasional crash with traits that have trait targeting
- Fixed wave block not playing wave sfx
- Summon ability now properly displays mult property to summoning cats

# BCU PC 0-5-6-2
08.04.2026
## Changes
- Delay ability can now be given to Cat units
  - Naturally-spawned enemies struck by Delay will have their respawn timer affected
  - Appropriately, enemies can now be immune to Delay
- Implemented Delay VFX
- "Advance" now uses the same SFX as Delay, instead of using the aku shield sfx
- Combos should now be correctly applied to cats in unit information page
## Bug Fix
- Fixed delay calculations, including when raised to max
- Fixed alignment for stage table editing

# BCU PC 0-5-6-1
08.04.2026
## Changes
- Added Surge Immune combo
## Bug fixes
- Fixed delay not accumulating on the same cat
- Fixed delay going past max cooldown time
- Fixed crash when delay procs on a summoned cat
- Fixed orb crash when trying to start a battle
- Fixed negative TBA not being checked for enemies
- Fixed lethargy status effect visual, and corrected calculation on entities with 0 TBA.

# BCU PC 0-5-6-0
07.04.2026
## Changes
- 15.3 contents
  - Added **Delay** ability (negative counterpart **Advance**)
- Summon now has a TBA field, where the summoned entity will enter the fight while on attack cooldown.
- Custom stages can now ban specified orb types.
- Fixed orb order when viewing lineups. Orbs are now highlighted red if they're either restricted by stage or limited by slot parameters
- Main music page now allows for searching all stages that contain the selected music
- **Community Contribution by Ramen Cat**: New ability/status effect **Lethargy** - Units/enemies afflicted by this will have affected TBA after their attacks
## Bug Fixes
- Fixed crash when Iron Wall takes damage
- Fixed numerous Proc editing weirdness
- Fixed incorrect speed override value with multiply
- Fixed being able to add a period at the end of a folder name
This version increases core version to **0.7.16.0**. Please back up accordingly.

# BCU PC 0-5-5-2
05.04.2026
## Changes
- Custom units may now be given orb slots
  - You can specify the minimum form or minimum level required for each Orb Slot to activate
- Custom units are now able to have a 4th form
- Added ultra form display & deploy render icons
  - Currently, these do not have glow enabled, since I find having it on causes the background to be more muted than ideal
- Editing custom stages now includes a selection menu for choosing whether an enemy is a boss or causes a boss shockwave
## Bug Fixes
- Fixed backup page `read list` not rechecking for backups
- Fixed cooldown orb not being applied to odd-numbered units rather than even-number

# BCU PC 0-5-5-1
04.04.2026
## Changes
- Supervillain subtrait can be applied to custom enemies
- Supervillain Slayer can be applied to custom cats
  - **Community Contribution by Rafy**: Supervillain Slayer icon
- Subtraits, such as Behemoth and Colossus, are now represented using official icons
## Bug Fixes
- Fixed -1 layer not working with summon ability during a resurrection attack
- Fixed filtering with custom traits that use anti traited property
- Fixed custom trait targeting error with enemy bases without a trait

# BCU PC 0-5-5-0
03.04.2026
## Changes
- Added contents up to 15.2
  - Added every new ability orb since previous release
  - Implemented colosseum speed multiply mode
  - Implemented supervillain combos 
- You can now preview what orbs are on a cat during lineup editing
- The "price" button has been removed during lineup editing
- Combo edit page now allows you to edit directly through the table itself, and custom combos can include or exclude cat groupings that it applies to
- Some tips that previously didn't show up now show up in the main page
## Bug Fixes
- Fixed an issue where having talents caused custom cats to lose any custom traits in base stats
- Fixed one row lineup not having proper visual effects with orbs and price reductions
- Fixed legend quest crash
- Fixed instances of custom stages being unable to spawn units
- Fixed immunity to surge talent import crash
**This version increases core version, and uses a different build tool from Maven to Gradle. It is especially important that you back up your folder before installation, or have preexisting backups to go back to in case of an error.**

# BCU PC 0-5-4-1
20.07.2025
## Bug fix
- Fixed JP and ES lang crash

# BCU PC 0-5-4-0
20.07.2025
## Notes
- Everything up to 14.5 should be added, including blast attack, new orbs, and colosseum
- Orbs are now checked and limited prior to battle regardless of real leveling
- Asset exporting now uses file name given, and will auto-set prefix is none is provided
## Community Contributions
- **Contributions from ken-82**: Add rich/sniper restriction; Raise plus level restriction cap; Fix talents; Warp resist now considers Sage Slayer; Fix surge attack behavior; Fix summon layering;
- **Contributions from Ramen Cat**: Implement custom adrenaline and regeneration abilities; Add random leveling to wave & volcano;
## Bug fixes
- Fixed iron wall decoration bug
- Fixed cannon weakness bug
- Fixed cannons crashing game during time freeze
## Known issues / To-do
- **Custom Trait advanced targeting bug**: I want to rewrite/restructure trait code entirely, so this will be for a future release
- **Surge/minisurge doesn't display every parameter**: I have begun work on restructuring talents to support more, including the ability to add bcu abilities/traits for talents. This will take some time to finish, though, so this will be for a future release
- **Colosseum restrictions not displayed in stage info**: This will be fixed in the next release, 0-5-4-1

# BCU PC Update (0-5-3-2)
09.08.2024
## Update Notes
- **13.6 contents**
- Added russian translations (Thanks to Babuin Riga!)
- Added inverted waves (Thanks to Gootzi!)
- Fixed enemy sorting types when stage editing and summon editing
- Colosseum restrictions are now tied to stages rather than map
- Adjusted visual values during animation editing, particularly for modifier 8
## Bug Fix
- Fixed custom surge talents, including importing surge talents
- Fixed burrow freeze check (Thanks to Domimmo314!)
- Fixed deleting forms or units that existed in combos (It now prevents deleting forms that exist in combos)
- Fixed behavior of sprite resize text when sprite editing
- Fixed occasional crash when checking for music if updating old music is turned off
- (Hopefully) Fixed strange crash when making new custom units
## Notes
- This version increases core version to **0.7.8.2**. Back up your BCU folder before installation!
- With this version, does RandomEnemy *still* get neglected from summon editing and stage editing for some reason? It works fine on my end, if you still have issues then please let me know in the forums
- BCU Android unfortunately still hasn't been updated yet. I hope to get a working release as soon as possible, though I'm going to be busy very soon, so don't expect it anytime soon, I apologize for the inconvenience

# BCU PC Update (0-5-3-1)
19.07.2024
## Update Notes
- Adjusted certain UI colors when using dark mode
- Added a `Pinpoint` button in stage filtering by enemy, revealing where a stage is in the stage map
## Bug Fix
- Fixed base, decoration, and foundation calculations (Thanks to Domimmo314!)
- Fixed enemies becoming immune to trait-based damaging abilities, like massive damage, when cursed
- Fixed enemy money drop checks being desynced from custom or ponos stages when using certain map restrictions
- Fixed RandomEnemy not showing up anywhere (again... sorry about that)
- Fixed boss guard not activating when a boss spawns in simultaneously with a base set as an enemy
- Fixed boss guard not activating when a boss is marked to shake the screen
- Fixed resetting status effects when the aku shield is regenerated and attacked
- Fixed crash when counter surge activates with boss shockwave ability
- Fixed stage table extending out of window bounds during stage editing
- Fixed crash when dragging cats into trash row during battle prep
- Fixed lineup not registering right click behavior during battle prep
- Fixed suicide units not suiciding when attack animation is interrupted
- Fixed burrow-type summons (Thanks to Domimmo314!)
- Fixed multi-burrow zombies not burrowing again (Thanks to Domimmo314!)
- Fixed a case where if a spirit summoner dies while sealed, they become unable to be spawned again
- Fixed a case where if a summoned spirit can't detect an enemy, it won't trigger the attack

# BCU PC Update (0-5-3-0)
17.07.2024
## Bug Fix
- Fixed copy and pasting stages

Upped versioning to 0-5-3-0 since it should have been for 0-5-2-25...

# BCU PC Update (0-5-2-26)
17.07.2024
## Bug Fix
- Fixed calculation crash with custom cats

# BCU PC Update (0-5-2-25)
17.07.2024
## Update Notes
- 13.5 contents
- Added green barrier
- Added colosseum restrictions (Total bank, Cat respawn, and Combo banning)
- Adjusted animation modification 8 to match BC calculations
 - Added animation modification 53 for old scale formula. Old packs and animations *should* automatically change any mod 8 lines to mod 53... Please let us know if it still breaks!
 - Added conversion buttons in advanced animation mode for changing every anim 8 to 53, and vice versa
- Various battle accuracy improvements and calculation fixes (Thanks to Domimmo314!)
- UI adjustments for stage info and stage editing
 - Click on the star magnification in stage info to preview adjusted magnifications
 - Added multi-selection for map collections and maps
 - The copy button now works when multiple maps or stages are selected
 - Added an info button for stages that drop materials
- Added preview for enemy lineup and combo/base effects during battle setup
- After this update, update notes will contain every update log for each future jar
- Cat cooldown bar is now bordered (Thanks to Gootzi!)
- Dynamic search tolerance (Thanks to Domimmo314!)

## Bug Fix
### BCU PC
- Fixed random enemy not showing up where they should (such as setting in summon)
- Fixed crash when attempting to sort by minimum position of cats and enemies in stat viewing

## Additional Notes
- Core version has been increased to **0.7.8.0**. Please backup your folder before installing!
- JOGL version has been increased to **2.5.0**. This is especially to fix Mac users who have experienced crashes as of late. If any rendering issues start to occur (like last time when we tried 2.4.0), let us know.
- **Android Users**: Since MandarinSmell isn't maintaining BCU Android anymore, I'm looking to take over soon, though it may take some time to get used to. Once I get the hang of things, updates should be synced again when needed.

# BCU PC Update (0-5-2-24)
17.04.2024
## Bug Fix
- *Should* fix a library issue when running

# BCU PC Update (0-5-2-23)
17.04.2024
## Update Notes
- Temporarily revert animation scale 8 changes
## Bug Fix
- Fixed missing unit in charagroup

# BCU PC Update (0-5-2-22)
16.04.2024
## Bug Fix
- Entity has incorrect kb/hb animation

# BCU Update (0-5-2-21)
16.04.2024
## Update Notes
- **13.3 additional contents**
### BCU PC
- Updated bunch of third party libraries to solve vulnerabilities
## Note to users
Since libraries were updated to the latest version, BCU will have around 19MB of file size

# BCU Update (0-5-2-20 / 0.18.13)
30.03.2024
## Update Notes
- **13.3 contents**
  - Metal Killer ability can be given to custom entities, both enemy and unit
  - For enemy with metal killer, it will work when unit has metal ability
## Bug Fix
- Sage's resist passive overwrites entity's immunities/resists
### BCU PC
- Stage search feature doesn't update UI even when `Search` button is clicked

# BCU PC Update (0-5-2-19)
19.02.2024
## Update Notes
- Updated the layout of various places, such as talent editing
- Manage custom music within BCU itself
- Animation editing changes
 - Updated layouts for sprite editing and model editing
 - When sprite editing, right clicking and dragging will add a new sprite cut when outside of any existing sprite cuts
 - When model editing, you can click to move parts. Holding Ctrl (or Cmd on mac) moves based on pivot. Right clicking will rotate the part
  - Dragging to rotate is based on the middle of the model viewer, not the pivot point
- New config settings
 - Search On Type: Every key press will run a search
 - Typo Tolerance: Set how much lenience you want over typos in search
- Lineup page
 - Effects from cannon base and decoration is now displayed
 - See both cost and level at once. You can swap which one to emphasize

## Bug fix 
- Fixed missing cat forms in summon ability and spirit summon
- Fixed checks for unit deploy and display icons

# BCU Update (0-5-2-18 / 0.18.11)
04.01.2024
## Bug fix
- Fixed broken kb immunity due to desynced resist unit

# BCU Update (0-5-2-17 / 0.18.10)
03.01.2024
## Bug fix
- Fixed broken curse due to implementation of super sage resist

# BCU Update (0-5-2-16 / 0.18.9)
03.01.2024
## Update Notes
- **13.1 contents**
  - Super sage/Super sage slayer ability can be given to custom entities
  - Spirit summon can be used for custom **units** as well

### Misc Note

Spirit summon can be given only to units because summoning depends on users' input. Also following BC mechanisms, summoning units always picks first form, so I didn't add form field (Most of all, I'm not developing BCU for custom contents, just for data)

# BCU Update (0-5-2-15 / 0.18.8)
13.12.2023
## Update Notes
- **13.0 contents**
  - Ultra form is handled as well along with evolve cost info

# BCU Update (0.18.7)
27.09.2023
## Bug Fixes
- Unit level curve calculation code uses incorrect start value
- Incorrect enemy base health percentage calculation leading to incorrect enemy spawn in the battle


# BCU Update (0-5-2-14 / 0.18.5)
07.09.2023
## Update Notes
- Loosened pack validation strictness
  - Now validation checks few amount of maanim type
### BCU PC
- Added pack validation feature
  - Use validate button in pack managing page. Select pack, and if you click validate button, it will tell whether this pack uses all valid animations or not. If some of animations turned out to be invalid, it will lead you to invalid animation list page. This will tell which unit/enemy/soul is using corrupted animation, and which file is missing
## Bug Fixes
- Unit and enemy gets updated twice when being spawned
### BCU PC
- Animation time slider sets incorrect time to animation in 30 FPS mode

# BCU PC Update 0-5-2-13
07.09.2023
## Bug Fixes
- BCU validates editable packs too

# BCU PC 0-5-2-12
06.09.2023

- More battle accuracy
  - Now sniper uses proper foreswing, 10f instead of 8f
  - If enemy base is entity, every enemy will be **firstly** out 2f later, if enemy spawn relies on base health
  - Breakerblast and Iron Wall cannon will have minimum distance of 800
  - Cannon charge time combo will decrease charge time percentage, not fixed frame value
  - Dojo stage will always consider start value because base health value is used as `How much you've damaged to dojo base`

- Added pack animation validating code
  - If unit animation doesn't have deploy icon data, pack will be flagged as corrupted
  - If any type of animations don't have sprite, imguct, mamodel, maanim data, pack will be flagged as corrupted

## Bug fix

- Large screen mode in battle and animation viewer doesn't work
- Tables can't detect data updated (added/removed/changed), and doesn't update itself
- GIF/MP4 recorder doesn't consider fps properly
- Some of screen shows blankness
- Animation viewer background's color picker doesn't update properly
- Background viewer in custom stage editor returns zero dimension due to too fast UI update
- Treasure table in lineup page doesn't update
- BG editor crashes if BG uses referencing effect
- Compare page doesn't update ability table
- Ability table in stat editing page doesn't update

- Fixed core code problem
  - Cannon behavior is incorrect in 60fps mode
  - Warp description crash for other languages
  - Negative start frame is ignored
  - Surge Decoration calculation gets applied multiple times to surges 
  - Weaken Decoration gets applied incorrectly

# BCU PC 0-5-2-11
27.08.2023

- **12.6 contents**
- Added 60fps mode
- Rework on loading process
- Increased downloading chunk size for faster download
- Added 60fps mode
- Mini surge is now editable
- Warp distance now supports a random distance between an inner and outer point

Battle accuracy :

- Fixed rounding error in money generation, and now acts when money is maxed and a cat is spawned
- Fixed breakerblast to consider fruit for increased knockback
- Fixed breakerblast and iron wall to detect corpses and souls
- Fixed strengthen and weaken calculation
- Fixed sniper angle and timing to account for its 10f foreswing and 300f waiting time that properly counts down during its attack
- Fixed spawning cats and enemies to act on the frame that it spawns
- Fixed wave and surge decorations applying its effects to enemies instead of cats
- Fixed toxic decoration applying its effects to both enemies and cats
- Fixed initial wave position

Bug fix:

- Fixed visibility of ability field when changing attacks
- Fixed trait bitmask calculation for a talent that includes multiple traits

# BCU PC 0-5-2-10
12.07.2023

- **Fix flickering on certain pages**

This is a temporary fix as JOGL libraries have been reverted back. We hope that eventually a better fix will come around, but for now this will have to do

# BCU PC 0-5-2-9
11.07.2023

- **12.5 contents**
- **Tried to fix JOGL crash when using too new JDK [Unstable, need testing]**

# BCU PC 0-5-2-8
06.06.2023

- **12.4 contents**
- Added a way to import a unit deploy icon through the sprite editing page

Bug fix :
- Unit with metal ability can be invincible with cannon foundation
- BCU crashes if users remove animation in sprite editor, and go to animation editor
- Fixed incorrect animation ID when adding a part while one of the non-linear parts (50, 52) was selected on the list
- Fixed manually inputting an ID for the second background of a stage

# BCU PC 0-5-2-7

0-5-2-7

- Read reward data more properly

Due to reward name data reading code got changed, previous versions will cause crash while reading new reward name. So users must update BCU to this version

# BCU PC 0-5-2-6
16.04.2023
Bug fix :

- Unit stat crashes if it has new type of talents added in 12.3

# BCU PC 0-5-2-5
15.04.2023

**- 12.3 contents**
- Added foundation/decoration setting
- Added mini-surge ability in battle (Custom not supported... *yet*)

Bug fix :

- Fixed BCU crashing when copying unit stat with talents
- Fixed realistic leveling not handling some units such as a.baha
- Fixed realistic leveling not setting unit to first form if level is lower than 10

# BCU PC 0-5-2-4
15.03.2023

Bug fix :

Fixed 12.2 background effects not displaying in battle
Fixed 12.2 labyrinth stage reading problem

# BCU 0-5-2-3
15.03.2023

12.2 contents

# BCU PC 0-5-2-2
01.03.2023

**- 12.1 contents**
- Support realistic leveling (__Turned off__ as default)
- Separated normal level and plus level
- Added cat sniper's `aiming` feature
- Try to get jar file to solve relative path problem (Especially for Mac users)

Bug fix :

- `uni_c` icon frame doesn't apply glow effect properly in icon generator

# BCU PC 0-5-2-1
23.12.2022

- Added feature to check music file change. This can be opted out in config, meaning BCU will only check for new music files, ignoring replaced ones

Bug fix :

- Animation mode isn't displayed if language is set as JP or KR (even crash)
- Cats spawn while in back row in One Row Mode
- Strengthen isn't applied due to new damage calculation structure change

Pinging role because some bug was critical for JP and KR users

# BCU PC 0-5-2-0
22.12.2022

__This update increases core version from 0.6.9.0 to 0.7.0.0. Please backup in case anything happens__

- Custom souls have been added. Create a Soul animation and add it to a pack to use for your enemies and cats, with support for custom audio
- Added 12.0 contents
- Changed Labyrinth map code from 32000 to 33000
- Redesigned configuration page
- Added HB/Boss Wave bounce ignoring flag for custom unit/enemy
- Added ESC key shortcut for back buttons
- Applied new water blast damage calculation for non-metal enemies

Bug fix :

- Fixed packs not reporting missing parent packs
- Fixed advanced trait targeting not working for enemies
- Fixed incorrect max levels for certain cannons
- Fixed replay name overwriting unintentionally when changing name
- Fixed replay autospawn problem when one row mode is on
- Fixed replays attached to stage not loading properly when reopening BCU twice
- Fixed weaken/strengthen for waves or surges getting applied twice


