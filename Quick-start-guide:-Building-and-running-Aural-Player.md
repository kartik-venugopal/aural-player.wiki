## Description

This page will get you started developing Aural Player on your Mac.

## Pre-requisites

* **Xcode 12.2** or later versions - Remember that Aural Player needs to run on both Intel and Apple M1 Macs, so we need to be able to build for the arm64 architecture. [Get Xcode](https://developer.apple.com/download/more/).

* **The source code** - It is recommended that you obtain the source code archive from the [latest release](https://github.com/maculateConception/aural-player/releases/latest), since that code is likely more stable than the latest code currently in the master branch.

## Running the project

Since the source code archive contains everything (source code / XIBs, libraries (ffmpeg), image and font assets) required to run Aural Player, and the Xcode project is properly configured and does not have any remote dependencies, this process should be very straightforward, barring any local issues with your development environment, such as Xcode bugs.

1 - Extract the source code from the archive you obtained.
2 - Open **Aural.xcodeproj** in Xcode.
3 - Build (⌘B) and run (⌘R) the project. It should compile successfully and launch the app without any issues, 

Note that you do ***not*** need to build FFmpeg to run Aural Player. You can simply use the pre-built .dylib libraries from the source code archive (present under **/Frameworks**).

Re-b.uilding FFmpeg is only required if you wish to add new features (such as supporting a new audio format).