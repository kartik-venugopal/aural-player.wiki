**[Home](https://github.com/maculateConception/aural-player/wiki)&nbsp;&nbsp;&gt;&nbsp;&nbsp;[Troubleshooting](https://github.com/maculateConception/aural-player/wiki/Troubleshooting)&nbsp;&nbsp;&gt;&nbsp;&nbsp;My media keys don't work with Aural Player**

## Description

You can control Aural Player's playback with the standard macOS media keys. If you find that your media keys don't work, please try the following troubleshooting steps:

1. **Enable support** - If you haven't set up media keys support yet, please follow the instructions on [this page](https://github.com/maculateConception/aural-player/wiki/Enabling-media-keys-support) to set up **Accessibility** permissions.

2. **Check preferences** - Open up Aural Player's preferences by clicking the menu item **Aural > Preferences** and switching to its **Controls** tab, then switching to the **Media Keys** sub-tab. There, make sure that the **"Respond to media keys"** option is enabled (checked). It should be enabled by default, but you may have disabled it.<br><br>![Media keys preferences image](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Screenshots/MediaKeysPreferences.png)

3. **Quit other media apps** - If the above steps don't work, it is possible that you have other media apps running on your system, which may be "stealing" (intercepting) the media key keyboard events before they reach Aural Player. In other words, macOS may have selected one of those other apps as the "Now Playing" app and may be redirecting your media key events to that app instead of Aural Player. <br><br>Examples of other media apps include browsers such as Chrome or Safari running a YouTube video, VLC media player, Apple's iTunes or Music app, VOX player, or Spotify. Quit all these apps, leaving Aural Player running, and try your media keys again.