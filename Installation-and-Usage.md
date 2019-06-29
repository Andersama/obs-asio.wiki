* Check the Releases section [here](https://github.com/pkviet/obs-asio/releases).
* Download and install the latest installer.
* The binaries were built using the portaudio library along with our open source openasio sdk, which implements the asio sdk in compliance with GPL v2+.
* The version of the plugin based on bassasio is better but can not be released; you'll have to compile it yourself. Check the [Build Instructions](https://github.com/pkviet/obs-asio/wiki/Compilation-instructions) in this wiki.

# Screenshots and How to use #
* Add an **Asio Input** source in OBS Studio Source Panel. 
![source](https://i.imgur.com/2axIWwM.png)
* In the Source Properties window, select the input channels of your asio device (Rearoute in the next screenshot).
![Properties and driver panel](https://i.imgur.com/63zP2ME.png)
  * OBS Channel 1 is the first audio output channel, etc. For stereo there are obviously two output channels. For surround sound output, there will be more: ex for 7.1 surround there will be 8 entries from OBS channel 1 to OBS Channel 8.
  * The drop downs for OBS Channels 1-8 allow routing from input channels of the asio device to output channels of obs-studio.
* If you click on `Asio Device Control Panel`, the asio driver panel is fired so that you can review your device settings (sample rate, buffer size). (In the screenshot above, it's the `ReaRoute Configuration` window).
* If you click on `Asio Device Settings`, you can choose the obs settings for your device. They might differ from those set by your driver. This window can also be found in the Asio menu in the top menu bar.
**Important:** make sure the settings selected are those of your device as set in the `Asio Device Control Panel`.  
![settings](https://i.imgur.com/wVgCy47.png)
  * Select sample rate (ex: 48 kHz), audio sample bitdepth (ex: 32 bit float), buffer (ex: 512).
  * Set your device as active. (The plugin allows for setting up several asio devices; but due to asio sdk limitations, only one asio device can be active at any time. The active device is selected by checking `Active Device`.) 
  * The settings set in OBS (obs-studio > settings > audio) MUST reflect those or the plugin won't work.   
    