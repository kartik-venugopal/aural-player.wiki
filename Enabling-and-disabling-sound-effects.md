**[Home](https://github.com/maculateConception/aural-player/wiki)&nbsp;&nbsp;&gt;&nbsp;&nbsp;[How To's](https://github.com/maculateConception/aural-player/wiki/How-To's)&nbsp;&nbsp;&gt;&nbsp;&nbsp;Effects&nbsp;&nbsp;&gt;&nbsp;&nbsp;Enabling and disabling sound effects**

## Description

You can enable / disable sound effects by toggling switches on the different _effects units_ in the Effects window.

## Demo

![Enabling and disabling sound effects demo GIF](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Demos/UsingFXUnit.gif)

## Steps

### 1 - Navigate to the effects unit

Open the tab representing the effects unit you want to enable or disable, by clicking the appropriate tab button at the top of the Effects window.

### 2 - Toggle the switch

Click the control button near the top left corner of the effects unit to enable / disable the unit.

### NOTE:  Unit states

An effects unit can be in one of 3 states, as indicated by its color:

#### Bypassed  ![Bypassed state button image](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Demos/BypassedUnit.png)

This state indicates that the effects unit has been bypassed, i.e. it is inactive, and will not alter the sound of the player.

#### Active  ![Active state button image](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Demos/ActiveUnit.png)

This state indicates that the effects unit is active and will alter the sound of the player according to its sound settings.

#### Suppressed  ![Suppressed state button image](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Demos/SuppressedUnit.png)

This state indicates that the effects unit is active but has been suppressed by the Master unit, i.e. the Master unit has been bypassed, rendering all effects units inactive / bypassed. 

The net effect is that this effects unit will behave as if it has been bypassed and will not alter the sound of the player.

### NOTE:  Dynamic control coloring

Note that the sliders and other controls of an effects unit will dynamically change their coloring to indicate the unit's current state. For example, the controls of an active unit will be colored green.

### Disabling all effects

Because the Master effects unit functions as a "master switch" for all effects, you can quickly and easily disable all effects by simply bypassing the Master unit, i.e. toggling its switch to the Bypassed state.