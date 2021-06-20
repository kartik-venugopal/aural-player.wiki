**[Home](https://github.com/maculateConception/aural-player/wiki)&nbsp;&nbsp;&gt;&nbsp;&nbsp;[Developer reference](https://github.com/maculateConception/aural-player/wiki/Developer-reference)&nbsp;&nbsp;&gt;&nbsp;&nbsp;Building FFmpeg for Aural Player**

Aural Player makes use of the popular FFmpeg project's libraries to decode audio formats that macOS' CoreAudio is not able to natively decode, eg - FLAC, Vorbis, True Audio, Monkey's Audio.

Specifically, the following 4 libraries are used:

* **libavformat** - To "demux" audio files / containers and read stream information.
* **libavcodec** - To decode audio into PCM samples usable by CoreAudio.
* **libavutil** - A support library with utilities.
* **libswresample** - To convert audio samples into the required canonical sample format required by CoreAudio for playback.

