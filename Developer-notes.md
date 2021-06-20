## Overview

This page lists a few design / implementation notes and pointers into the source code and project structure of Aural Player. Developers interested in developing Aural Player can use this information as a starting point.

## Architecture

Aural Player loosely implements the MVVM design pattern, although it can more accurately be described as implementing an n-tier architecture, consisting of 3 distinct tiers each responsible its own set of responsibilities.

### UI layer

The UI layer consists of:

* The physical views (expressed as XIB files)
* View controllers, window controllers, and menu controllers
* Custom view classes

The UI layer receives user commands such as playing a certain track or decreasing the player volume, and passes them on to the Delegate layer, described next.

### Delegate layer

The Delegate layer is the middleman between the UI and the back end. It is the "brains" of the application, responsible for such duties as: 

* Translating high-level user commands to low-level back end commands (eg. "Next chapter" to "Seek to position 2:34:55")
* Conversion of user-friendly data values to formats required by the back end (eg. converts "25% Left" to a stereo pan value of "-0.25")
