NB: feel free to add your device; the wiki can be edited by anybody.

The plugin has been tested with the following devices:

* Focusrite Saffire
* Focusrite Scarlett 2i2 v2
* M-Audio Fast Track Ultra
* M-Audio Fast Track Pro
* ESI ESP1010e
* ESI ESU1808
* ESI U22 XT
* Lexicon Omega
* Behringer UMC204HD
* Behringer XR18 
* Behringer X32
* Behringer Xenyx UFX1604
* Behringer Xenys Q502USB
* Behringer Xenys Q802USB
* Behringer Xenys Q1002USB
* Behringer Xenys Q1202USB
* Swissonic UA-2x2
* Yamaha AG03
* TC-Helicon GoXLR/GoXLR Mini
* Zoom H6
* PreSonus AudioBox 1818VSL
* UAD Apollo x6
* TASCAM US - 4x4
* Allen & Heath SQ-6
* [Allen & Heath QU-32 / QU Series](https://github.com/Andersama/obs-asio/wiki/A&H-QU-32---QU-Series-to-OBS)

The following virtual drivers are also working:

* rearoute (from Reaper DAW)
* asio4all
* jackrouter
* voicemeeter

Not working:
* Tascam US-366
* Line 6 Toneport & POD Studio GX
  * works only on 32-bit OBS -- crappy drivers, Line 6 driver dev team is unreachable.
* Line 6 Pod Studio UX2 
   * Tested with 64-bit OBS, does not work reliably the device driver fails intermittently and OBS becomes unresponsive.
* UAD Apollo Twin SUB
* UAD Apollo 8 TB
* For the UAD devices, use the bassasio version of the plugin (which can not be released so you'll have to compile it, [see here](https://github.com/pkviet/obs-asio/wiki/Compilation-instructions)).