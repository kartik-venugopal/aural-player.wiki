**[Home](https://github.com/maculateConception/aural-player/wiki)&nbsp;&nbsp;&gt;&nbsp;&nbsp;[Troubleshooting](https://github.com/maculateConception/aural-player/wiki/Troubleshooting)&nbsp;&nbsp;&gt;&nbsp;&nbsp;Poor audio quality when using Bluetooth headsets**

## Description

When you connect Bluetooth headsets that have a microphone, you will likely notice poor audio quality from Aural Player (and other media apps). This is because, by default, macOS will generally switch to using your headset's microphone as the system's default input device. When this occurs, the audio codec used for Bluetooth audio transmission will be a low-quality codec as the system assumes you are going to be doing something like voice conferencing for which the low quality codec will generally suffice.

## Solution 1 - Select built-in input device

<img width="550" alt="(Switching input device demo GIF)" src="https://raw.githubusercontent.com/maculateConception/aural-player/master/Documentation/Demos/SwitchingInputDevice.gif"/><br>

1. Open **System Preferences**, open the **Sound** preferences, then switch to the **Input** tab of the window.
2. In the list of displayed input devices, you will likely see that your Bluetooth device has been selected as the input device.
3. Click to select the **"Built-in"** input device, and wait a few seconds.
4. The audio quality should have improved as the system should have selected a high quality codec (such as **AptX**) for Bluetooth audio.