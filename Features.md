**[Home](https://github.com/maculateConception/aural-player/wiki)&nbsp;&nbsp;&gt;&nbsp;&nbsp;[User reference](https://github.com/maculateConception/aural-player/wiki/User-reference)&nbsp;&nbsp;&gt;&nbsp;&nbsp;Features**

  * [Supported file types](#supported-file-types)
  * [Playback](#playback)
  * [Effects](#effects)
  * [Playlist](#playlist)
  * [Track information](#track-information)
  * [Track lists](#track-lists)
  * [Visualizer](#visualizer)
  * [UI](#ui)
  * [Usability](#usability)
  * [Customization](#customization)

## Supported file types

### Audio formats

| Format        | Support | File extensions | Container formats | Codec variants | Notes |
|------------------|-------------------|------------------|-------------------|------------------|-------------------|
| MP3           | native  | .mp3       | | | |
| MP4           | native  | .mp4       | | | Audio only. Only native audio formats supported - eg. AAC, AC-3, MP3, ALAC |
| M4V           | native  | .m4v       | | | Audio only |
| AAC           | native  | .aac, .m4a, .m4b, .m4r       | M4A, CAF | | |
| ALAC           | native  | .alac, .m4a, .m4b, .m4r       | M4A, CAF | | |
| AIFF/AIFC           | native  | .aif, .aiff, .aifc       | CAF | | |
| AC3           | native  | .ac3       | | | |
| WAV           | native  | .wav       | | | |
| AMR           | native  | .amr       | | | |
| FLAC           | ffmpeg  | .flac       | | | |
| Monkey's Audio | ffmpeg  | .ape       | | | |
| Vorbis         | ffmpeg  | .ogg, .oga       | OGG | | |
| Opus           | ffmpeg  | .opus, .ogg, .oga       | OGG | | |
| Musepack       | ffmpeg  | .mpc       | | SV7<br>SV8 | |
| WavPack        | ffmpeg  | .wv       | | | |
| True Audio     | ffmpeg  | .tta       | | | |
| Direct Stream Digital (DSD)     | ffmpeg  | .dsf, .dsd, .dff       | | | |
| Real Audio     | ffmpeg  | .ra, .rm       | RM | RealAudio 1 (14.4)<br>RealAudio 2 (28.8)<br>RealAudio 4/5 (Sipro ACELP-NET)<br>RealAudio 6 (Cook / G2)<br>RealAudio 10 (RALF Lossless) | |
| Windows Media Audio (WMA)     | ffmpeg  | .wma       | | WMA V1<br>WMA V2<br>WMA Lossless<br>WMA Pro<br>WMA Voice | |
| Tom's lossless Audio Kompressor (TAK)     | ffmpeg  | .tak       | | | |

  * Supported natively - MP3, AAC, ALAC, AIFF/AIFC, AC3, WAV, and other Core Audio formats. See [entire list](https://developer.apple.com/library/archive/documentation/MusicAudio/Conceptual/CoreAudioOverview/SupportedAudioFormatsMacOSX/SupportedAudioFormatsMacOSX.html).
  * Supported via ffmpeg<sup>1</sup> - FLAC, Vorbis, Opus, Monkey's Audio (APE), True Audio (TTA), Direct Stream Digital (DSD), Tom's lossless Audio Kompressor (TAK)<sup>2</sup>, Real Audio, Windows Media Audio (WMA), WavPack (WV), and Musepack (MPC).
   
<sup>1</sup> <sub>Aural Player uses ffmpeg to decode audio and read metadata from tracks of non-native formats. The user experience in terms of playback and metadata is identical to that for natively supported tracks.</sub>

<sup>2</sup> <sub>Not all codec variants of TAK are supported (limited by FFmpeg's TAK support).</sub>

### Container formats
M4A, OGG, Matroska Audio (MKA), Apple Core Audio Format (CAF)

#### NOTE (File extensions)

Your audio files must have one of the file extensions in the table of audio formats above (case does not matter). Otherwise, they will be rejected by the app.

### Playlist files
M3U / M3U8

NOTE - Only references to the local filesystem will be read. References to online streams will be ignored.

## Playback

  * Sequencing - repeat track, repeat all (playlist / group), shuffle
  * Track segment looping - define two loop points and loop between them indefinitely
  * Bookmarking - mark a single position or a segment loop
  * Specify 2 different custom seek lengths (fine-grained and coarse-grained seeking)
  * Option to remember last playback position ... either per track or for all tracks
  * "Jump to time" function - quickly skip to a specific track position
  * Configurable autoplay (on app startup and/or when tracks are added)
  * Ability to resume playback of last played track

## Effects

   * Graphic equalizer - 10-band and 15-band
   * Pitch shift - Range: -2 octaves to +2 octaves
   * Time stretch (playback rate) - Range: 0.25x to 4x
   * Reverb - space preset and amount
   * Delay - time, amount, feedback, and low pass cutoff
   * Filter (up to 31 bands: Band stop / Band pass / Low pass / High pass)
   * Hosts Audio Unit (AU) plug-ins, providing unlimited possibilities for advanced sound tweaking and monitoring / analysis
   * Dynamic control coloring to indicate unit state
   * Option to remember sound settings ... either per track or for all tracks
   * Save effects settings as presets ... per effects unit or all effects as a whole
   * Recording of clips in AAC/ALAC/AIFF formats - captures applied effects

<sup>1</sup> <sub>The AU plug-in must be an effect / analysis unit that processes audio in real-time, and must provide a custom user interface. Generators (such as synthesizers and instruments) and mixers are not supported.</sub>

## Track information

   * ID3, iTunes, Vorbis Comment, ApeV2, WMA, and other metadata (when available). Option to export textual metadata as HTML/JSON.
   * Cover art (when available). When the file does not contain cover art, the MusicBrainz online database will be queried for cover art (if artist and album/title metadata are available). Option to export cover art as JPEG/PNG.
   * Lyrics (when available)
   * File system information and technical audio data

## Playlist

   * Save to / load from standard M3U playlist files
   * Grouping of tracks by artist/album/genre for convenient browsing
   * Searching and sorting by multiple criteria (e.g. artist/title/album/disc#/track#)
   * Type selection: Type the name of a track to try to find it
   * Functions to conveniently crop/invert track selection, reorder tracks, and scroll through the playlist

## Chapters support

   * Playback - play, replay, previous, next, loop
   * Chapters list window for convenient access to all chapter-related functions
   * Metadata - title, start time, and duration displayed.
   * Current chapter marker in chapters list, player displays current chapter title
   * Type selection and search for chapters by title
   
## Track lists

   * *Favorites* list 
   * Chronologically ordered *recently added* and *recently played* lists for added convenience.

## Visualizer

3 different visualizations that dance to the music, and whose colors can be customized.

  * Spectrogram (2D, responds to the entire audible spectrum)
  * Supernova (2D, responds to the beat) 
  * Disco ball (3D, responds to the beat)

## UI
   * Winamp-like modular interface. Re-arrange app windows (or modules) per your needs or preference.
   * 3 different app modes (Windowed, menu bar, and control bar) for different modes of user interaction.
   * Fully customizable font scheme (font face and size) for text and headings. Use built-in schemes or create and save your own.
   * Fully customizable color scheme with gradients for some UI elements. Use built-in schemes or create and save your own.
   * Several built-in window layouts. Save your customized layouts for reuse.
   * Window snapping with configurable spacing.
   * Hide individual UI components, such as album art or toolbars, per your preference, to get the UI looking more like you want it.
   * Menu Bar mode to run the app in the macOS menu bar. Less resource-intensive (uses less CPU / memory) than the regular Windowed mode.
   * Control bar mode to run the app as a floating widget with essential player controls.

## Usability
   * Media keys support with configurable key behavior
   * Gesture recognition for essential player/playlist controls (trackpads / mice). Examples:
      * Two finger vertical scroll for volume control
   	  * Two finger horizontal scroll for seeking 
   	  * Three finger horizontal swipe to change tracks
   	  * Three finger vertical swipe to scroll to top/bottom of playlist
   * Remote Control with configurable playback controls, to allow playback control from:
      * macOS Control Center (Big Sur only)
      * keyboard media keys
      * any other device with media keys (eg. headphones, remotes, etc) 
      * 3rd party playback control apps

   * Keyboard shortcuts and menu items for quick and convenient access to functionality. Examples:
      * < / > keys to quickly adjust playback rate (i.e. Time stretch effects unit)
   	  * \+ / - keys to quickly adjust pitch (i.e. Pitch shift effects unit)
   	  * Shift/Alt+1 to increase/decrease Equalizer bass

## Customization
      
  * Configure two independent seek lengths to your liking, used by two independent sets of seek controls … either as a constant value or a percentage of track duration. For instance, set one to a short interval and set the other to a longer interval to quickly skip through large audiobooks while also being able to perform more fine-grained seeking to get to exactly where you want within the track.
  * Click on the track time labels around the seek bar to change the display format to either hh:mm:ss or number of seconds or percentage of track duration
  * Configure how you want the app to look/behave on startup: Autoplay, volume and effects settings on startup, window layout on startup, remembered or default playlist on startup, etc.
  * Configure the increment/decrement for volume/pan and effects unit adjustments
  * Configure window snapping behavior, mouse sensitivity for gestures, and more …
  * Editors to manage all your saved custom app state, such as effects presets, bookmarks, favorites, window layouts, etc, so you can edit your saved data and delete unwanted or old data to prevent clutter.