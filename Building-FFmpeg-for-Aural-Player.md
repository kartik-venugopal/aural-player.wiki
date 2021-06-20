**[Home](https://github.com/maculateConception/aural-player/wiki)&nbsp;&nbsp;&gt;&nbsp;&nbsp;[Developer reference](https://github.com/maculateConception/aural-player/wiki/Developer-reference)&nbsp;&nbsp;&gt;&nbsp;&nbsp;Building FFmpeg for Aural Player**

Aural Player makes use of the popular FFmpeg project's libraries to decode audio formats that macOS' CoreAudio is not able to natively decode, eg - FLAC, Vorbis, True Audio, Monkey's Audio.

Specifically, the following 4 libraries are used:

* **libavformat** - To "demux" audio files / containers and read stream information.
* **libavcodec** - To decode audio into PCM samples usable by CoreAudio.
* **libavutil** - A support library with utilities.
* **libswresample** - To convert audio samples into the required canonical sample format required by CoreAudio for playback.

![FFmpeg flow image](https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Diagrams/FFmpeg-flow.png)

### Audio only, decoding only

Note that, since Aural Player does not deal with video, no video codecs are required. Also, since it does not perform any encoding or transcoding, no encoders are required. So, the FFmpeg build required for Aural Player consists of a small subset of specific FFmpeg components:

* Demuxers for supported non-native audio file formats
* Decoders for the supported non-native audio formats
* Parsers for supported non-native audio formats or image formats (to be able to parse cover art)

### Build script, source code, and instructions

Build script: [**build-ffmpeg.sh**](https://github.com/maculateConception/aural-player/blob/master/Resources/ffmpeg/build-ffmpeg.sh)<br>
Source code: [**ffmpeg-4.4.tar.bz2**](https://github.com/maculateConception/aural-player/blob/master/Resources/ffmpeg/ffmpeg-4.4.tar.bz2)<br>
Instructions: [**README.txt**](https://github.com/maculateConception/aural-player/blob/master/Resources/ffmpeg/README.txt)

The build script, source code, and detailed instructions are available in [**/Resources/ffmpeg**](https://github.com/maculateConception/aural-player/tree/master/Resources/ffmpeg). Please read the instructions in README.txt to learn about the required pre-requisites for a successful FFmpeg build.

The script will build one set of the 4 libraries for the x86_64 (Intel) architecture, then build another set of libraries for the arm64 (M1) architecture, and finally combine the two sets of libraries into "fat" or universal binaries that are executable on both architectures.

### Modifying the build

If you'd like to modify the build, please modify the arguments passed to FFmpeg's **configure** tool in the script. You may modify which components are built: which demuxers, decoders, parsers, etc.

```
# Configure FFmpeg
    ./configure \
    --cc=/usr/bin/clang \
    ...
    --enable-demuxer=ape,asf,asf_o,dsf,flac,iff,matroska,mpc,mpc8,ogg,rm,tak,tta,wv \
    --enable-decoder=ape,cook,dsd_lsbf,dsd_lsbf_planar,dsd_msbf,dsd_msbf_planar ...
    ...
```

### Dynamic libraries

The FFmpeg libraries are built as dynamic (shared) libraries having the extension .dylib. The Aural Player project refers to them under the [**Frameworks**](https://github.com/maculateConception/aural-player/tree/master/Frameworks) source group and embeds them in the **Frameworks** sub-directory when it builds an app bundle.
