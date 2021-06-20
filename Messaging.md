**[Home](https://github.com/maculateConception/aural-player/wiki)&nbsp;&nbsp;&gt;&nbsp;&nbsp;[Developer reference](https://github.com/maculateConception/aural-player/wiki/Developer-reference)&nbsp;&nbsp;&gt;&nbsp;&nbsp;Messaging**

The app uses a publish-subscribe messaging paradigm for app components and/or layers to communicate with each other in a loosely coupled manner.

### Messenger class

All the app's messaging centers around the **Messenger** class. **Messenger** is a thin wrapper around **NotificationCenter**, providing publish-subscribe type functions and reducing boilerplate code to extract payload objects from **Notification** objects.

#### Subscribe workflow

![Messaging subscribe workflow image](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Diagrams/Messaging-subscribe.png)

#### Publish workflow

![Messaging publish workflow image](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Diagrams/Messaging-publish.png)

### Notifications and commands

There are 2 types of notifications:

* **Notifications**, which express "something has happened", eg - TrackTransitionNotification (indicates that the currently playing track has changed).
* **Commands**, which express "do something", eg - TrackPlaybackCommandNotification (a command to begin track playback).