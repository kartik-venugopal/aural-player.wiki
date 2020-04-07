[Home](https://github.com/maculateConception/aural-player/wiki)&nbsp;&nbsp;&gt;&nbsp;&nbsp;[How To's](https://github.com/maculateConception/aural-player/wiki/How-To's)&nbsp;&nbsp;&gt;&nbsp;&nbsp;Playback&nbsp;&nbsp;&gt;&nbsp;&nbsp;Inserting silent gaps around tracks

*** Page Under Construction ***

## Description

You can introduce timed gaps of silence before / after the playback of tracks. This can be done on a per-track basis or globally (for all tracks).

You can either choose a preset gap duration or specify your own (up to 24 hours).

You can decide how long a silent gap persists within the playlist. Options include:
  * **Till app exits:** The gap will persist as long as the app is open. Once it exits, it will not be remembered the next time you launch the app.
  * **One time only:** The gap will be activated only once, and will automatically be removed from the playlist after that.
  * **Persistent across app launches (default option):** The gap will persist till you remove it.

You can also [edit](#editing-gaps-per-track) or [remove](#removing-gaps-per-track) gaps once they are set.

### Use cases

  * You like periods of quiet time between tracks
  * You're listening to an audiobook, and need time to absorb information between chapters
  * You need time to perform some preparation between tracks

### There are 3 ways to do this

  * [Per track: Choosing a preset time interval](#per-track-choosing-a-preset-time-interval)
  * [Per track: Specifying a custom time interval](#per-track-specifying-a-custom-time-interval)
  * [Global: Setting a user preference](#global-setting-a-user-preference)

## Per track: Choosing a preset time interval

### Demo

![Silent gaps with preset interval demo GIF](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Demos/SilentGaps-Preset.gif)

### Steps

Right-click on the desired track in the playlist, and from the context menu that pops up, hover over **"Insert silent gaps around track"**.

In the sub-menu that pops up, choose a preset time interval. 

The playlist window will indicate the gaps as horizontal bars around the track, along with their durations.

## Per track: Specifying a custom time interval

### Demo

![Silent gaps with custom interval demo GIF](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Demos/SilentGaps-Custom.gif)

### Steps

**1 - Bring up the Playback Gaps dialog.**

Right-click on the desired track in the playlist, and from the context menu that pops up, hover over **"Insert silent gaps around track"**.

In the sub-menu that pops up, click on **Custom**. This will bring up a dialog.

**2 - Set gaps as desired.**

Within the dialog, you can set a gap before and/or after playback of the selected track by selecting the relevant checkboxes.

Set the duration and persistence options for the gaps, as desired, and click **"Ok"**

## Global: Setting a user preference

### Demo

![Global silent gaps demo GIF](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Demos/SilentGaps-Global.gif)

### Steps

**1 - Bring up the Preferences dialog.**

From the main menu bar, go to **Aural > Preferences**. This will bring up the **Preferences** dialog.

**2 - Switch to the "Playback" tab.**

**3 - Select the checkbox titled "Insert a silent gap between tracks", and set a desired gap duration.

NOTE - These global playback gaps will not be indicated in the playlist as they do when gaps are inserted for individual tracks.

## Editing gaps (per track)

### Demo

![Editing silent gaps demo GIF](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Demos/SilentGaps-Editing.gif)

### Steps

**1 - Bring up the Playback Gaps dialog.**

Right-click on the desired track in the playlist, and from the context menu that pops up, hover over **"Edit silent gaps around track"**. This will bring up a dialog.

**2 - Within the dialog, edit your gap settings and click "Ok"**

## Removing gaps (per track)

### Demo

![Removing silent gaps demo GIF](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Demos/SilentGaps-Removing.gif)

### Steps

Right-click on the desired track in the playlist, and from the context menu that pops up, hover over **"Remove silent gaps around track"**. This will remove the previously added gaps.