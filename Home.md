Welcome to the obs-asio wiki!

**Authors:** **Andersama** (lead) and **pkv**

## Donations
We invested a lot of our time in making this plugin, which we release free of charge.
If you find this plugin useful, consider donating. Even one buck is that much going to buy ourselves a burger !

<a href="https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=NXB942R9EXY5E&source=url" target="_blank"><img src="https://www.paypalobjects.com/en_US/i/btn/btn_donate_SM.gif" 
alt="IDonateE"/></a>


The released plugin comes in two versions:
* versions 2 and later: based on Juce library; they are more stable than earlier versions. They have multi-device capability, which means that in obs-studio, you'll be able to use several asio devices at the same time.
* versions before 2.0.0 : they are based on portaudio library. These versions are deprecated; use them only if you have some bug with version 2 or later.

The plugin was compiled using our [openAsio sdk](https://github.com/Andersama/portaudio/tree/openasio/openasio_sdk) which expands on [SAR asio sdk](https://github.com/eiz/SynchronousAudioRouter/blob/master/SarAsio/tinyasio.cpp) and is fully GPL compliant.

To download the plugin, check the [Release section](https://github.com/Andersama/obs-asio/releases).
For further instructions, check this wiki.

**Note**: it is a common complaint that this plugin should capture asio device outputs. Since asio devices don't copy over output buffers between applications what you'd expect to be the output channels are normally inaccessible to the asio api, with the rare exception of hardware implemented loopback channels. There are work arounds though if you absolutely need them, check the Wiki section for an example with reaper [Capturing Mixes](https://github.com/Andersama/obs-asio/wiki/Capturing-mixes). The short version is you'll likely need a virtual asio device, these software implemented devices will usually allow you to route your own audio as though it were an input channel, effectively making a mock loopback channel.