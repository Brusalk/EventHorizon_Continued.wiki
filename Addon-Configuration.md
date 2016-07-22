**EventHorizon does not include an in-game configuration UI. However, it really doesn't need one - Everything should "just work".**

* The window may be moved via the drag-handle on the upper right frame corner. It may be a little hard to see at first, but will light up as soon as you mouse over it.

* You can show/hide EventHorizon manually by using /eventhorizon or /ehz

However, should you want to customize EventHorizon to your liking, EventHorizon provides the ability to customize basically every facet of it's behavior through two main sources of config: Core Config and Class Config.

Note: I would highly recommend an advanced text editor such as Notepad++ if you wish to edit the configuration files. While this isn't required by any means, an editor with syntax highlighting makes changing the files MUCH easier.

----------

# Core Config
This section describes how to make changes that affect how EventHorizon behaves or appears as a whole. This allows you to change things like what textures EventHorizon uses, change color scheme, frame size, anchor points, and more! 

## Files

There are 2 files which you can edit to change the physical appearance of EventHorizon including colors, size, global functionality and other things.

### EventHorizon/config.lua:
This file contains the default configuration settings for EventHorizon. This file is heavily commented so as to be self-documenting. **ANY CHANGE MADE IN THIS FILE _WILL_ BE LOST WHEN UPDATING EVENTHORIZON**

### EventHorizon/myconfig.lua:
This file is your playground to make changes to the default configuration settings of EventHorizon. EventHorizon will _never_ overwrite this file when being updated, so you are safe to save your configuration settings inside this file. A good strategy is to copy config.lua and rename it to myconfig.lua, then change the values you want to change.

## Changing Values

In order to change settings of a setting you have to change the text after the equals sign on the line with the setting you want to change.

For example if you wanted to change the width of the addon you would change line 33 which normally reads (by default)

    config.width = 375                                -- Width of a single bar....

to

    config.width = 200                                -- Width of a single bar....

And now EventHorizon will have a width of 200 pixels rather than 375.

Other variables are well explained in the text which comes after the -- on the lines respective to their variables. When in doubt just experiment!

----------------------

# Class Config
This section describes how to make changes that affect how EventHorizon behaves for each individual class/spec in the game. Class Configs allow you to customize what cooldowns/buffs/debuffs are shown on bars, control the visibility of bars with certain requirements, and much more!

## Files

There are 2 files per class which you can edit to change what spells/cooldowns/debuffs/buffs are shown on the bars for your class/spec:

### EventHorizon_<CLASSNAME>/config.lua:
This file contains the default configuration settings for your class. **ANY CHANGE MADE IN THIS FILE _WILL_ BE LOST WHEN UPDATING EVENTHORIZON**

### EventHorizon_<CLASSNAME>/myconfig.lua:
This file is your playground to make changes to the default configuration settings of EventHorizon. EventHorizon will _never_ overwrite this file when being updated, so you are safe to save your configuration settings inside this file. A good strategy is to copy config.lua and rename it to myconfig.lua, then change the values you want to change.


## Configuration Options

The config file should define the function `EventHorizon:InitializeClass()`. This function should call `self:newSpell(options_table)` repeatedly to add new "SpellBars" to EventHorizon. 

A SpellBar is an individual "bar" in the visual output of EventHorizon, and can display a variety of important information to the player visually. A SpellBar can also be conditionally hidden or shown by making use of certain options. All of this configuration is passed to `self:newSpell()` via a table.

### Example SpellBar:
   	--Immolate
	self:newSpell({
		cast = 348,
		debuff = {348,3},
		recast = true,
		requiredTree = 3,
	})

In the above example, we create a new SpellBar that is used to represent the spell Immolate for Destruction Warlocks. The above spell is configured to have a cast timer shown via the `cast` option. The `debuff` option sets up the bar to display a bar with tick-markers when the debuff is applied to the target. Additionally, it is configured to _only_ display the bar if the currently active specialization (also known as a Tree) is Destruction.

### SpellBar Ordering:
SpellBars in EventHorizon are ordered based on the order that they are registered with EventHorizon through using `newSpell()`. Thus, bars which are defined further "up" in the config file will correspondingly be displayed further "up" in-game.

## Comprehensive list of SpellConfig Options:

### itemID:
Display the cooldown of the item with itemID provided. If more than one itemID is provided in a table, then EH will show the longest. 

Example(s):
    
    self:newSpell({
            itemID = 1543
    })
    
EH will show as a cooldown on this bar the cooldown of item with itemID 1543

    
    self:newSpell({
           itemID = { 1543, 1544, ... , 1243 },
    })
    
EH will show as a cooldown on this bar the longest cooldown of the items with itemIDs 1543, 1544, ... , 1243


### slotID:
Display the cooldown/internal cooldown/playerbuff of the item located in the slot of slotID provided

    slotIDs:
        ChestSlot = 5
	FeetSlot = 8
	Finger0Slot = 11
	Finger1Slot = 12
	HandsSlot = 10
	HeadSlot= 1
	LegsSlot = 7
	MainHandSlot = 16
	NeckSlot = 2
	SecondaryHandSlot = 17
	ShirtSlot = 4
	ShoulderSlot = 3
	abardSlot = 19
	Trinket0Slot = 13
	Trinket1Slot = 14
	WaistSlot = 6
	WristSlot = 9

Example(s):
    
    self:newSpell({
            slotID = 13,
    })
    
EventHorizon will show the playerbuff/internal cooldown/cooldown of the trinket located in the first trinket slot (slotID = 13)


### cast:
Display the casts of the spell(s) provided on this bar.

Example(s):
    
    self:newSpell({
            cast = 1543
    })
    
EH will show the casts of the spell with spellID 1543

    
    self:newSpell({
          cast = { 1543, 1544, ... , 1243 },
    })
    
EH will show the casts of the spells with spellIDs 1543, 1544, ... , 1243


### channel: (or channeled)
Display the cast of the channeled spell(s) provided on this bar.

Example(s):
    
    self:newSpell({
            channel = {1543,3},
    })
    
EH will show as a cast the channel with spellID 1543 that hits 3 times over it's full duration

    
    self:newSpell({
           channeled = { {1543,2}, {1544,4}, ... , {1254, 6} },
    })
    
EH will show as a cast the channel with spellID 1543 that hits 2 times, the channel with spellID 1544 that hits 4 times, ... , and the channel with spellID 1254 that hits 6 times over it's full duration.


### cooldown:
A spellID or a table of spellIDs. EH will show the longest cooldown of the provided spellID(s)

Example(s):
    
    self:newSpell({
            cooldown = 1543,
    })
    
EH will show the cooldown of spell with spellID 1543,

    
    self:newSpell({
            cooldown = {1543, 1642, ... , 1274},
    })
EH will show the longest cooldown of the spells with spellIDs 1543, 1642, ... , 1274


### debuff:
A spellID or a table of a spellID and it's unhasted time between ticks (if it's a DoT). Defaults to debuffs on the target.

Example(s):
    
    self:newSpell({
            debuff = {1543, 3},
    })
    
EH will show the debuff with spellID 1543 that has an unhasted time between ticks of 3 seconds.

    
    self:newSpell({
    		debuff = 1543,
    })
    EH will show the debuff with spellID 1543 that has no ticks. Just a simple debuff
    
    
### playerbuff: 
If there is no debuff defined for this bar, then EH will show the buff which appears on the player by default. Either a spellID or a table of a spellID and it's unhasted time between ticks
    
    Example(s):
    [code]
    self:newSpell({
            playerbuff = {1543, 3},
    })
    
EH will show a buff on the player of the buff with spellID 1543 and unhasted time between ticks of 3 seconds. 
    
    self:newSpell({
    		playerbuff = 1543,
    })
    
EH will show a buff on the player with spellID 1543 that has no ticks.


### hasted: 
true or false/nil. If true then the debuff/playerbuff for this bar has hasted ticks. 

Example(s):
    
    self:newSpell({
            debuff = {1543, 3},
            hasted = true,
    })
    
EH will the debuff with spellID 1543 that has a unhasted tick time of 3 seconds that is affected by haste.


### recast:
true or false/nil. If true then a recast line will appear at the end of the debuff/playerbuff indicating that the player should aim to have the cast finish within this area.

Example(s):
    
    self:newSpell({
            debuff = {1543, 3},
            recast = true,
    })
    
EH will show a recast line for the debuff with spellID 1543 that has an unhasted time between ticks of 3 seconds.


### minstacks:
number or nil. If a number then the debuff/playerbuff defined for this bar must have greater than or equal to the number of stacks for it to show.

Example(s):
    
    self:newSpell({
            playerbuff = {1543, 3},
            minstacks = 2,
    })
    
EH will show a buff on the player of spellID 1543 that has an unhasted tick time of 3 seconds, but will only show if more than two stacks of the buff is on the player.


### internalcooldown:
number or true or false/nil. If a number than EH will display an internal cooldown of number seconds for the slotID provided. If true then EH will display the internal cooldown of the trinket in the provided slotID that is defined in trinkets.lua. If false or nil then will not show an internal cooldown

Example(s):
    
    self:newSpell({
        slotID = 14,
    	internalcooldown = 45,
    })
    
EH will show the internalcooldown of the trinket in slotID 14 as if it has an internal cooldown of 45 seconds.


### unique:
true or false/nil. If true then EH will show buffs/debuffs on the target (by default) that are casted by _anyone_ that match the provided debuff or buff ID. Normally debuffs are only shown if cast by the player

Example(s):
    
    self:newSpell({
            debuff = {1543, 3},
            unique = true,
    })
    
EH will show a recast line for the debuff with spellID 1543 that has an unhasted time between ticks of 3 seconds that is cast by anyone.


### keepIcon:
true or false/nil. If true then EH will not change the icon from the icon that's first shown on login regardless of what's cast.

Example(s):
    
    self:newSpell({
            debuff = {1543, 3},
            keepIcon = true,
    })
    
EH will keep the icon of debuff 1543 regardless of what else occurs on this spellbar.


### icon: 
number or string. If a number than EH will always show as the icon for this bar the icon of the spell of spellID number. If a string then EH will always show the icon provided by the string. The string must be a path to a string. Look up frame:SetTexture() on wowprogramming for more information.

Example(s):
    
    self:newSpell({
            debuff = {1543, 3},
            icon = 1544,
    })
    
EH will show the debuff 1543 with unhasted time between ticks of 3 seconds, but will always show the icon of the spell with spellID 1544.


### smallCooldown
true or false/nil. If true then the cooldown will use the height settings provided inside config.lua represented by smallCooldown rather than cooldown. Basically makes it so a cooldown is smaller than the normal height

Example(s):
    
    self:newSpell({
            cooldown = 1543,
            smallCooldown = true,
    })
    
EH will show a small cooldown of the spell with spellID 1543

## Options to restrict when bars are shown:

You may have noticed how not all bars are shown at the same time. That's because of these options! Wooo!

### requiredGlyph
spellID or false/nil. If not false/nil then in order for this bar to show the player must have the glyph with spellID provided.

Example(s):
    
    self:newSpell({
        cooldown = 1543,
        smallCooldown = true,
        requiredGlyph = 12456,
    })
    
EH will show a small cooldown of the spell with spellID 1543 [i]if[/i] they have the glyph with spellID 12456 active.


### requiredTree
A number, a table of numbers or false/nil. If a number between 0 and the number of possible specializations for the players class, then the player's active specialization must be the one represented by the number. 1 represents the first specialization (Disc for priests), 2 represents the second (Holy for priests), 3 represents the third (Shadow for priests) and 4 represents Resto if a druid. 0 represents no specialization.
Can also be a table of numbers in which case the player's active specialization must be one of the provided numbers in the table.

Example(s):
    
    self:newSpell({
        cooldown = 1543,
        smallCooldown = true,
    	requiredTree = 3,
    })
    
EH will show a small cooldown of the spell with spellID 1543 [i]if[/i] the player's active specialization is the third one for their class.
    
    self:newSpell({
        cooldown = 1543,
        smallCooldown = true,
    	requiredTree = {0,1,3},
    })
    
EH will show a small cooldown of the spell with spellID 1543 _if_ the player's active specialization is either none, the first, or the third for their class.


### requiredLevel:
A number between 1 and max level or nil/false. If a number than the player must be at the level or higher for the bar to show.
Example(s):
    
    self:newSpell({
        cooldown = 1543,
        smallCooldown = true,
    	requiredLevel = 84,
    })
    
EH will show a small cooldown of the spell with spellID 1543 [i]if[/i] the player is 84 or higher.

### stance
A number between 0 and the number of stances the player can use. The stances start at 0 for no stance, and then as you go right on the stance bar (default UI) the next stance is 1, then 2 and so on.
Can also be a table of numbers in which case the player must be in one of the stances for the bar to show.

Example(s):
    
    self:newSpell({
        cooldown = 1543,
        smallCooldown = true,
    	stance = 1,
    })
    
EH will show a small cooldown of the spell with spellID 1543 [i]if[/i] the player is in stance 1. 

    self:newspell({
    	cooldown = 1543,
    	smallCooldown = true,
    	stance = {0, 1, 4},
    })
    
EH will show a small cooldown of the spell with spellID 1543 [i]if[/i] the player is in either no stance, stance 1, or stance 4.
