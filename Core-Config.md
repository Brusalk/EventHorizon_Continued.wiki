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
