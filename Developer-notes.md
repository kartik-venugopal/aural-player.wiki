## Overview

This page lists a few design / implementation notes and pointers into the source code and project structure of Aural Player. Developers interested in developing Aural Player can use this information as a starting point.

## Architecture

Aural Player loosely implements the MVVM architectural pattern, although it can more accurately be described as implementing an n-tier architecture, consisting of 3 distinct tiers each with its own set of responsibilities.

![App layers image](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Diagrams/AppLayers.png)

### UI layer

The UI layer consists of:

* The physical views (expressed as XIB files)
* View controllers, view delegates / data sources, window controllers, and menu controllers
* Custom view classes

The UI layer receives user commands such as playing a certain track or decreasing the player volume, and passes them on to the Delegate layer, described next.

### Delegate layer

The Delegate layer is the middleman between the UI and the back end. It is the "brains" or logic tier of the application, responsible for such duties as: 

* Translating high-level user commands to low-level back end commands (eg. "Next chapter" to "Seek to position 2:34:55")
* Conversion of user-friendly data values to formats required by the back end (eg. converts "25% Left" to a stereo pan value of "-0.25")
* Initializing back end components upon app startup, based on user preferences and persisted app state (eg. populating the playlist with the same tracks from the previous app launch)

The Delegate layer consists of several classes simply named XXXDelegate, implementing protocols named XXXDelegateProtocol.

### Back End

The core back end components are:

* Audio Graph (wrapper around AVAudioEngine) - responsible for audio playback and sound manipulation (effects).
* Player / Scheduler - responsible for track scheduling and initiation / manipulation of track playback (eg. seeking / segment looping).
* Playlist - a data structure for maintaining the state of, and performing all functions pertaining to, the app's playlist.

## Messaging

The app uses a publish-subscribe messaging paradigm for app components and/or layers to communicate with each other in a loosely coupled manner.

### Messenger class

All the app's messaging centers around the **Messenger** class. **Messenger** is a thin wrapper around **NotificationCenter**, providing publish-subscribe type functions and reducing boilerplate code to extract payload objects from **Notification** objects.

### Notifications and commands

There are 2 types of notifications:

* Notifications, which express "something has happened", eg - TrackTransitionNotification (indicates that the currently playing track has changed).
* Commands, which express "do something", eg - TrackPlaybackCommandNotification (a command to begin track playback).