* Check the Releases section [here](https://github.com/pkviet/obs-asio/releases): two versions are released. Regular obs-asio (based on juce library) and obs-asiobass (relying on bassasio library).
* Download and install the latest installer.    
* This version of the plugin requires the bassasio dll to be installed by the user. We can not ship it due to license issues.    
    * Download bassasio from https://www.un4seen.com/bassasio.html
    * Unzip and copy bassasio.dll from bassasio/x64/bassasio.dll in C:/Program Files/obs-studio/obs-plugins/64bit
    * Be careful, there are two bassasio.dll files in the zip; one is 32 bit, the other 64 bit. You need the 64 bit version which is in the x64 folder.
![bassasio](https://i.imgur.com/Eq5h9Aq.png)

* License issues: we are able to release the plugin now because we are bypassing the asio sdk and the bassasio header, which would be incompatible with GPL and obs-studio. We use neither and just dynamically load bassasio lib at runtime.

* **WARNING**: it is a common misconception that this plugin should allow capture of an asio device outputs. It only allows capture of INPUTS which is as it should be. One can capture a mike, but not what goes to the speakers (the 'What U Hear' capture of SoundBlaster devices is NOT possible as a rule, though some asio devices may have that capability). The asio sdk does not allow it. So the mix prepared in a DAW will NOT be able to be captured by this plugin in general. There are workarounds though. Check the Wiki section [Capturing Mixes](https://github.com/pkviet/obs-asio/wiki/Capturing-mixes)

# Screenshots and How to use #
* Add an **Asio** source in OBS Studio Source Panel. 
![source](https://i.imgur.com/xXDfDfG.png)
* In the Source Properties window, select the input channels of your asio device, set the sample rate (48 kHz preferred) as well as the bitdepth (32 bit float preferred) and the buffer
![Properties and driver panel](https://i.imgur.com/YhwU1dz.png)
  * OBS Channel 1 is the first audio output channel, etc. For stereo there are obviously two output channels. For surround sound output, there will be more: ex for 7.1 surround there will be 8 entries from OBS channel 1 to OBS Channel 8.
  * The drop downs for OBS Channels 1-8 allow routing from input channels of the asio device to output channels of obs-studio.
* If you click on `ASIO driver Control Panel`, the asio driver panel is fired so that you can review your device settings (sample rate, buffer size).
  
  