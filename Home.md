Welcome to the obs-asio wiki!

**Authors:** **Andersama** (lead) and **pkv**

## Donations
We invested a lot of our time in making this plugin, which we release free of charge.
If you find this plugin useful, consider donating. Even one buck is that much going to buy ourselves a burger !

<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=NXB942R9EXY5E&source=url" target="_blank"><img src="https://www.paypalobjects.com/en_US/i/btn/btn_donate_SM.gif" 
alt="IDonateE"/></a>


The released plugin comes in three versions:
* version 3 : based on Bassasio library; it is very stable. It has multi-device capability, which means that in obs-studio, you'll be able to use several asio devices at the same time.
* version 2 : based on Juce library; more stable than v1. It has multi-device capability.    
* version 1 : based on portaudio library. This version is deprecated; use it only if you have some bug with versions 2 or 3.

The plugin v1 and v2 was compiled using our [openAsio sdk](https://github.com/Andersama/portaudio/tree/openasio/openasio_sdk) which expands on [SAR asio sdk](https://github.com/eiz/SynchronousAudioRouter/blob/master/SarAsio/tinyasio.cpp) and is fully GPL compliant.
The version 3 does not use either asio sdk nor bassasio headers; it only loads the bassasio dll at runtime. It's fully GPL compliant which allows us to distribute it.

To download the plugin, check the [Release section](https://github.com/Andersama/obs-asio/releases).
For further instructions, check this wiki.

## Limitations
**Note**: it is a common complaint that this plugin should capture asio device outputs. Since asio devices don't copy over output buffers between applications what you'd expect to be the output channels are normally inaccessible to the asio api, with the rare exception of hardware implemented loopback channels. There are work arounds though if you absolutely need them, check the Wiki section for an example with reaper [Capturing Mixes](https://github.com/Andersama/obs-asio/wiki/4.-Capturing-mixes). The short version is you'll likely need a virtual asio device, these software implemented devices will usually allow you to route your own audio as though it were an input channel, effectively making a mock loopback channel.