Check the Releases section [here](https://github.com/pkviet/obs-asio/releases).
Download and install the lastest installer.
The binaries were built using the portaudio library along with our open source openasio sdk, which implements the asio sdk in compliance with GPL v2+.
The version of the plugin based on bassasio is better but can not be released; you'll have to compile it your self. Check the Build instructions in this wiki.

# Screenshots and How to use #
* Add an **Asio Input** source in OBS Studio Source Panel.    
* Select your device input channels which will be captured by OBS.    
* Select sample rate, audio sample bitdepth, buffer.    
**Important:** make sure the settings selected are those of your device as set in the Device Asio Control Panel (from its maker).    
The settings set in OBS MUST reflect those or the plugin won't work.    

Main window of OBS Studio with an 8 channel ASIO source (bassasio, portaudio v1 , rtaudio plugins)    
![Main window of OBS-Studio with an 8 channel ASIO source.](https://github.com/pkviet/obs-asio/tree/master/images/asio1.jpg) 

ASIO Config Panel    
![ASIO config panel](/images/asio2medium.jpg)

Channel Routing: the channels can be swapped in any order.        
![Channel routing](/images/asio3medium.jpg) 

Sample Rate selection    
![Sample Rate selection](/images/asio4medium.jpg)

Portaudio plugin v2 has a device selector in Tools menu:     
![Device selection plugin v2](/images/port1.jpg)

![Device selection gui v2](/images/obs64_2018-09-21_05-09-35.png)

Portaudio plugin v2 source setup:    
![Device settings plugin v2](/images/port2.png)